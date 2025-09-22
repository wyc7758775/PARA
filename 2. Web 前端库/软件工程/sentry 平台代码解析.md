---
state:
category:
  - slow-burn
smallClass:
  - 架构师
---



## 参考资料

1. https://zhuanlan.zhihu.com/p/112962974 转转团队的具体使用架构

## 项目架构

1. Monorepe结构
	a. 使用Lerna管理多个包
	b. 使用Yoran Workspaces进行依赖管理

Lerna类似的有Nx、Turborepo、Rush


## 项目核心原理
### 核心 API

https://zhuanlan.zhihu.com/p/75577689 实现原理

window.onerror劫持同步代码错误，监听unhandledrejection事件来获取Promise 的错误

### 为什么sentry的window.onerror事件不会被业务代码里面的window.onerror事件覆盖


这是一个非常好的技术问题，它触及了前端错误监控库设计的核心。Sentry 的 `window.onerror` **不会被业务代码覆盖**，原因在于它并非简单地重写 `onerror`，而是采用了一种更巧妙的 **“包装（Wrap）”和“链式调用（Chain）”** 的机制。

简单来说：Sentry 不是 **替换** 了你设置的 handler，而是把它 **包裹** 了起来，让自己的逻辑和你的逻辑都能执行。

---

#### 核心原理：函数包装（Function Wrapping）

Sentry SDK 在初始化时，会做这样几件事：

1.  **保存原始的 handler**：它首先会检查 `window.onerror` 是否为 null。如果是，它会将这个已有的函数引用保存到一个变量里（例如 `_originalOnerrorHandler`）。
2.  **设置自己的包装函数**：然后，它将自己的一個新函数设置为 `window.onerror`。
3.  **在包装函数中依次调用**：当错误发生时，这个新的包装函数会：
    *   **首先**：执行 Sentry 自己的错误捕获逻辑（组装错误信息、上报等）。
    *   **然后**：调用之前保存的 `_originalOnerrorHandler`（也就是你的业务代码设置的 handler）。
    *   **最后**：可能会模拟原始 handler 的返回值，以保持浏览器默认行为的正确性。

#### 代码模拟

假设你的业务代码中有这样一行：
```javascript
window.onerror = function myBusinessErrorHandler(message, source, lineno, colno, error) {
  console.log('Business handler caught:', message);
  // 你的业务逻辑...
  return false; // 阻止浏览器默认错误提示
}
```

Sentry SDK 初始化时的伪代码逻辑如下：
```javascript
// 1. SDK 初始化开始
const _originalOnError = window.onerror; // 保存你设置的函数

// 2. SDK 定义自己的包装函数
function sentryWrappedOnerror(message, source, lineno, colno, error) {
  // 【Sentry 逻辑】核心：捕获错误并上报
  const eventId = captureException(error, { originalOnerrorArgs: arguments });
  
  // 【用户逻辑】如果之前存在自定义的 onerror  handler，则调用它
  let result;
  if (typeof _originalOnError === 'function') {
    // 调用你原来的业务 handler，并传入相同的参数
    result = _originalOnError.apply(this, arguments);
  }
  
  // 3. 决定是否要阻止浏览器的默认行为（例如显示红色报错）
  // 通常，如果任何 handler 返回了 true，就应该阻止浏览器默认行为。
  // Sentry 通常会返回 false 以确保浏览器行为不受影响，除非你的 handler 返回了 true。
  return result !== undefined ? result : false;
}

// 4. SDK 将自己的包装函数设置为新的 onerror
window.onerror = sentryWrappedOnerror;
// 初始化结束
```

**最终的执行顺序是：**
1.  错误发生
2.  `sentryWrappedOnerror` 被调用
3.  Sentry 在内部调用 `captureException` 完成上报
4.  `sentryWrappedOnerror` 调用 `_originalOnError`（即 `myBusinessErrorHandler`）
5.  你的业务逻辑 `console.log` 被执行
6.  根据返回值决定是否抑制浏览器默认行为

---

#### 为什么这种设计是优秀的？

1.  **非侵入性 (Non-invasive)**：Sentry 不会破坏你现有的代码。你的业务监控逻辑会一如既往地工作，你甚至察觉不到 Sentry 的存在。
2.  **可叠加性 (Stackable)**：理论上，多个库都可以采用这种模式，形成一个调用链（Chain of Responsibility），每个库都能处理错误。只要大家都遵守这个“包装”协议，就不会相互覆盖。
3.  **可靠性 (Reliability)**：确保了 Sentry 的监控逻辑无论如何都会被执行，不会被后续的业务代码意外覆盖，这是作为一个监控工具的生命线。

---

#### 不仅仅是 `onerror`

Sentry 的这种“包装”模式应用于几乎所有它需要集成的全局函数和原型方法，以确保持续、稳定地捕获各种类型的错误，包括：

*   `window.onunhandledrejection`：用于捕获未处理的 Promise 拒绝。
*   `History API` (`pushState`, `replaceState`)：用于路由切换的自动追踪。
*   `EventTarget.addEventListener`：包装以便更好地捕获事件处理函数中的错误。
*   `console.log` 等：用于捕获日志作为面包屑（Breadcrumbs）。

## 如何处理各种情况

### 如何解决“狼来了”问题

工具长期的使用之后大家的积极性极大的降低。舔着自己大脸去督促是没有什么用的，别人的 KPI 不见得和你的是一样的。

所以问题的本质，就是它的很多告警不直接影响项目的运行，和业务影响是直接脱钩。所以我只有把 sentry 平台和业务影响紧密的联系在一起，他们会主动的要求接入的。

1. "狼来了"还面临另外一个问题，那就是狼太多了，并发量太高，会挤爆服务器。所以我们第一件要做的事情就是把这些不需要解决的告警给过滤掉，不进行上报。
	1. ignoreErrors 配置，它是一个数组，可以写正则， 取消浏览器按键、第三方脚本，被取消的请求`/canceled/i`。
	2. deyUrls 配置，数组，可以写正则，可以过滤 UI 框架，第三方 CND ，静态服务器引入的脚本
	3. 启动缓存，这一块需要结合运维配置，频繁请求的话接口会失活，错误的告警会报错到 indexDB 中，接口联通了再上传的。
	4. 业务手动进行标记，只有业务端知道什么地方如果引起问题会造成多大的影响的，同一的一个问题在个性信息界面，只是头像没展示出来，也就 p2 级的BUG，但是如果在用户支付的时候，那就是 p000 级。
	5. 对错误进行分级。p0 和 p1 会通过 TT/Im 直接发送到对应子项目的负责人上面，不会频繁的发送了，其他级别的告警结合业务的发版时间，双周的第二周同一发送
	6. 结合部门的运行流程，在月度例会上面对数据进行晾晒，解决得好的团队给予奖励，加入月度优秀员工的权重当中。
