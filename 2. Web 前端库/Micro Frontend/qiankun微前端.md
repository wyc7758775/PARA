## 参考资料
1. 微前端原理 ，手搓一个vue3版本的微前端：https://www.bilibili.com/video/BV1YS421X7Se/?spm_id_from=333.337.search-card.all.click&vd_source=8eab6b072d07c5fa01ee99a1c737e086
2. 手写 qiankun: https://www.bilibili.com/video/BV1H34y117fe/?spm_id_from=333.337.search-card.all.click&vd_source=8eab6b072d07c5fa01ee99a1c737e086
3. 微前端qiankun 中使用 vite 的坑点：https://mp.weixin.qq.com/s?__biz=MzA4ODUzNTE2Nw==&mid=2451061549&idx=1&sn=38e496dfa0ea4fb66989d1753eb579ff&chksm=863cc8da1fd18401f9900c4cf8092613efede06557e0096bc6e08905b7cf9a45c3a8e14fab1d#rd


## qiankun实现原理

它想要实现这样的效果，需要处理什么问题？都是如何处理的？

### Qiankun 的两种子应用加载实现原理

Qiankun 支持两种子应用加载方式：**配置式（主应用主导）** 和 **手动加载式（子应用主导）**。

#### 1. 配置式加载（主应用主导 | 推荐）

这是最常见的用法。主应用通过 `registerMicroApps()` 注册子应用配置，Qiankun 根据 `activeRule` 规则自动加载和挂载子应用。

**实现原理核心步骤：**

1.  **应用注册与监听**：
    *   主应用调用 `registerMicroApps(apps, lifeCycles)` 注册子应用列表。
    *   Qiankun 会监听 `hashchange` 或 `popstate` 事件（根据 `window.history` 模式决定）。

2.  **路由匹配与应用切换**：
    *   当路由变化时，Qiankun 将当前 URL 与每个子应用的 `activeRule` 进行匹配。
    *   匹配成功的应用进入 **“待挂载”** 状态，匹配失败的应用进入 **“待卸载”** 状态。

3.  **加载子应用（核心：HTML Entry）**：
    *   对于“待挂载”的应用，Qiankun 通过 `fetch` 请求其 `entry`（如 `http://localhost:7101/`），获取的不是 JS，而是**完整的 HTML 文档字符串**。
    *   **解析 HTML**：Qiankun 解析这份 HTML，从中提取：
        *   **脚本 (`<script>`)**：包括内联和外部脚本。
        *   **样式 (`<link rel="stylesheet">`)**: 外部样式表。
        *   **其他资源**：如图片、字体等。
    *   **预处理资源**：对所有资源的 URL 进行处理，将相对路径转换为绝对路径，确保资源能正确加载。

4.  **执行 JS（核心：JS Sandbox）**：
    *   将提取出的所有 `<script>` 标签（无论是内联还是外部的）包裹在一个**自执行函数**中。
    *   将这个包裹后的代码**放入之前创建的 JS 沙箱环境中执行**。这一步是关键，它实现了 JS 的隔离（下文详述）。

5.  **挂载与卸载**：
    *   **挂载 (Mount)**：执行子应用暴露出的 `mount` 生命周期函数，并将指定的 DOM 容器（如 `#container`）传递给它。子应用在这个容器内进行渲染。
    *   **卸载 (Unmount)**：执行子应用暴露出的 `unmount` 生命周期函数，清理其事件监听、定时器、DOM 结构等。

**流程图简化版：**
`路由变化 -> 匹配 activeRule -> 获取子应用HTML -> 解析HTML，提取JS/CSS -> 将JS放入沙箱执行 -> 执行子应用mount方法 -> 渲染`

#### 2. 手动加载式（子应用主导）

这种方式下，子应用自己控制何时加载和渲染，通常用于非路由耦合的场景，如一个弹窗里嵌入另一个应用。

**实现原理核心步骤：**

1.  **加载应用**：
    *   主应用调用 `loadMicroApp(appConfiguration)` 方法。
    *   该方法直接开始加载指定的子应用，**跳过了路由匹配逻辑**。

2.  **资源加载与执行**：
    *   后续步骤与“配置式”完全一样：**HTML Entry -> 解析 -> JS 沙箱执行**。

3.  **返回实例与控制**：
    *   `loadMicroApp()` 会返回一个应用实例，主应用可以持有这个实例。
    *   主应用可以在任何需要的时候，手动调用实例上的 `mount()` 和 `unmount()` 方法来挂载和卸载子应用，实现更精细的控制。

```
// 主应用中
import { loadMicroApp } from 'qiankun';

let app = null;

// 在某个事件（如按钮点击）中手动加载
button.addEventListener('click', () => {
  if (!app) {
    app = loadMicroApp({
      name: 'vue3-app',
      entry: '//localhost:7101',
      container: '#vue3-container',
    });
  }
});

// 在需要时卸载
otherButton.addEventListener('click', () => {
  if (app) {
    app.unmount();
    app = null;
  }
});
```

---
### 全局变量隔离的实现原理（JS Sandbox）

这是 Qiankun 最核心的技术之一。如果没有隔离，多个子应用对 `window` 的修改会相互污染，导致致命错误。Qiankun 主要提供了三种沙箱机制：

#### 1. Proxy 沙箱（推荐，默认用于单实例场景）

这是功能最完善的沙箱，为**每个子应用单独创建一个假的 `window` 对象**。

*   **原理**：
    1.  子应用启动时，Qiankun 会创建一个空的对象作为子应用的“fakeWindow”。
    2.  用 `Proxy` 代理这个 `fakeWindow` 和真实的 `window`。
    3.  当子应用代码读写全局变量时，拦截这些操作：
        *   **写操作 (set)**：将新增或修改的变量写入 `fakeWindow`，**完全不污染真实的 `window`**。
        *   **读操作 (get)**：首先从 `fakeWindow` 里查找，如果找不到，则** fallback 到真实的 `window`** 上查找。这使得子应用可以访问浏览器原生的 API（如 `document`, `location`）。
*   **优点**：隔离性最好，支持多个子应用同时运行（多实例）。
*   **缺点**：性能有轻微损耗（Proxy 代理的开销）。

---

### 总结与对比

**最终，Qiankun 的实现原理可以概括为：**
1.  **加载**：通过 **HTML Entry** 获取并解析子应用的资源。
2.  **执行**：通过 **JS Sandbox**（Proxy/Snapshot）隔离子应用的 JavaScript 执行环境。
3.  **样式隔离**：通过为子应用样式添加特殊选择器前缀（实验性）或严格 shadow DOM 来实现（需手动开启）。
4.  **生命周期**：通过 `single-spa` 调度子应用的挂载 (`mount`) 和卸载 (`unmount`)。

这种设计使得多个独立开发、独立部署的技术栈各异的前端应用，能够无缝、安全地集成到同一个页面中运行。

## qinakun 如何实现对于样式的隔离以及样式文件的卸载机制

默认的卸载机制如下：
- 工作原理：
    1. **挂载时插入**：当 qiankun 加载一个子应用时，它会获取该子应用的所有 CSS 样式文件，并将其内容以 `<style>` 标签的形式动态插入到主应用的 `document.head` 中。
    2. **卸载时移除**：当子应用被卸载时，qiankun 会**精确地找到并移除所有由该子应用插入的 `<style>` 标签**。这相当于从 DOM 中彻底删除了这些样式规则，从而避免了它对其他应用的污染。

同时需要加载多个子应用的场景：

如果两个子应用同时处于激活状态（如通过 `loadMicroApp` 同时加载），它们的样式都存在于 `document.head` 中，**可能会发生样式冲突**。此时默认机制无法隔离同时运行的子应用。

开启 css 沙箱隔离，Web Components的 Shadow DOM 。但是第三方 UI 组件库，比如弹窗必须要插入到基座的 body 下面，这时候沙盒模型就解决不了， 我们的只用通过给第三方库添加命名空间了。

## qiankun 卸载机制，是否会导致用户每次加载回来子应用需要重复加载呢？

不需要。qiankun 的卸载机制不是完全把之前子应用加载过的东西给删除了。首次加载之后会缓存下来，下一次再加载的时候直接从缓存中拿到对应的 js 或者样式挂载到子应用的容器上面。没有加载的过程。


## 了解过无界吗？和qiankun进行对比

1. 严重的侵入性和改造成本
    - **必须适配生命周期**：qiankun 要求子应用必须改造并导出 `bootstrap`, `mount`, `unmount` 三个生命周期函数。这对于一个已有的、庞大的老项目来说，改造成本很高，且可能引入风险。
    - **路由基座依赖**：主应用需要根据 `activeRule` 规则来决定何时加载哪个子应用，这导致**主应用和子应用的路由强耦合**。子应用的路由模式（hash/history）也需要与主应用协调，非常不灵活。
2. 样式隔离的天然缺陷
    - qiankun 默认的样式隔离（动态增删 `<style>` 标签）在**多个子应用同时运行时无效**。虽然提供了 `strictStyleIsolation` (Shadow DOM) 和 `experimentalStyleIsolation` (CSS Scope) 选项，但它们各有致命伤：
        - **Shadow DOM**：导致子应用的弹窗、抽屉等 Portal 组件样式丢失或布局错乱，因为这类组件通常默认会 append 到 `body` 上，脱离了 Shadow DOM 的作用域。修复这个问题非常麻烦。
3. JS 沙箱的性能损耗和局限性
    - qiankun 的 JS 沙箱（无论是快照沙箱还是代理沙箱）都需要通过劫持或代理 `window` 来模拟一个隔离环境。
    - 性能开销：大量的 Proxy 操作和 diff 比对会带来一定的性能损耗，虽然对大多数应用不明显，但在复杂场景下是可感知的。
    - 无法隔离的副作用：沙箱无法完美隔离所有的全局副作用，例如：
        - 对 `document.addEventListener` 添加的全局事件监听，卸载时可能无法自动清除干净，容易造成内存泄漏。
        - 一些第三方库的怪异行为可能 “逃逸” 出沙箱的控制。
4. 应用间通信的复杂度
    - qiankun 官方提供的 `initGlobalState` 通信方式相对简单，在复杂场景下需要自行设计通信规范，容易导致混乱，数据流不清晰。
5. 最大最大的问题，它已经 两 年没更新了。

无界使用 iframe + shandow DOM 来实现 全局变量的隔离和样式的隔离。iframe 天然沙箱，就不需要用 qiankun 弄一个中台来控制子应用来，它是没有性能损耗。

弹窗插入到body 下面导致样式冲突的情况，无界的子应用其实运行在一个 “无渲染的 iframe” 内，其 `document` 被代理到了 WebComponent 中，弹窗可以正常挂载到 body 且样式不丢失。

## qiankun 通信
|通信方式|实现机制|数据流向|适用场景|特点|
|---|---|---|---|---|
|​**​Actions 通信​**​|`initGlobalState`创建全局状态，通过发布订阅模式通知变更|双向|业务划分清晰，通信不频繁的场景（如用户 token、主题切换）|官方原生支持<br><br>，但需注意 qiankun 3.x 中可能被移除|
|​**​Props 传递​**​|主应用通过 `registerMicroApps`的 `props`字段传递数据或方法|主 → 子|主子应用共享组件、公共方法调用<br><br>；初始化时传递静态数据或回调函数|简单直接，通常需结合回调函数实现子向父通信|
|​**​Storage 通信​**​|利用 `localStorage`或 `sessionStorage`API|双向|需要持久化的数据（如登录信息、token）|简单通用，但需注意跨域名限制（同主应用域名）|
|​**​自定义事件​**​|浏览器原生 `CustomEvent`或 `window.dispatchEvent`/ `addEventListener`|双向|需要解耦的、事件驱动的通信场景|灵活，但需要自行管理事件命名和销毁|