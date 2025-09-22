# vue3 面试题

## 1. ref和reactive的区别

基本用法：

| **维度**         | **ref**                              | **reactive**                          |
|-------------------|--------------------------------------|---------------------------------------|
| **目标类型**       | 基本类型（Number/String/Boolean等）、单值对象（如`{ count: 1 }`） | 复杂对象/数组（如`{ user: { name: '张三' } }`） |
| **响应式包装**     | 将值包装为**含有`value`属性的对象**   | 直接代理**原始对象**（不额外包装）     |
| **访问方式**       | 需通过`.value`访问/修改原始值         | 直接访问/修改对象属性（无额外语法）   |
| **重新赋值**       | 支持（`refVal.value = newVal`）       | 不支持（直接替换对象会失去响应式）     |
| **自动解包**       | 在`reactive`/模板中自动解包（无需`.value`） | 无自动解包（始终操作对象本身）         |
| **嵌套响应式**     | 若包装对象，内部会递归转为`reactive`  | 自动递归代理所有嵌套对象/数组          |

`ref`的核心是 包装基本类型为“可追踪的对象（因为基本类型不是对象，无法直接用 Proxy 代理）。  
- 关键逻辑：
  - 用`RefImpl`包装原始值，通过`.value`属性暴露；
  - 访问`.value`时，`get`拦截器收集依赖（`trackRefValue`）；
  - 修改`.value`时，`set`拦截器触发更新（`triggerRefValue`）；
  - 若原始值是对象/数组，内部会调用`reactive`转为深层响应式。

`reactive`的核心是**直接代理原始对象**（利用 Proxy 拦截对象的`get`/`set`操作），适用于复杂对象。  
* `reactive`代理的对象**不能直接替换**，否则会失去响应式

## 2. Vue 3 中的 `v-model` 有哪些变化？
```js
<template>
  <ChildComponent v-model:title="title" v-model:content="content" />
</template>
```

## 3. getCurrentInstance可以获取当前组件实例，vue2 的 this 一致。

## 4. vue3 带来什么变化

1. 响应式
	1. vue2基于 `Object.defineProperty` 无法监听数组的原生方法 push/pop。vue3 基于`proxy`可以。
2. 写法
	1. options -> composition(2.7)
	2. vue2.7 是模拟，有一些兼容问题，vue3 不需要 return
3. 性能优化
	1. 静态提升：把模板中的静态内容（比如 `<div>静态文本</div>`）提前编译为常量，避免每次渲染都重新创建；
	2. Patch Flag：标记模板中的**动态内容**（比如 `{{ count }}`），渲染时只更新这些动态部分，不用遍历整个 DOM 树；
	3. Tree Shaking：Vue3 的 API 是 “按需引入” 的（比如 `import { ref } from 'vue'`），未使用的 API 不会打包进最终代码，体积更小（比 Vue2 小约 30%）。
4. TS支持，本身就使用 TS 重写了

## 6. v-if和v-show的差别是什么

- v-if
直接控制节点的注销和创建
```ts
// 编译后的 render 函数（源码示例）[6,8](@ref)
render() {
  return visible ? _createBlock('div') : _createCommentVNode('v-if');
}

```
- v-show
	- css 的display: none


## 7. 组件之间的通信
- props
- emit
- 依赖注入(provide/inject)
	- 组件开发中，面对不知道组件，比如select中的options。option是用户自己的通过插槽放进去的，我们在开发这个组件的时候就拿不到，所以只能使用依赖注入的方式给这个插槽中传递信息。
- vuex/pina
- 父调用子级ref
	- 需要子级defineExpose
- 事件总线

## 8. Vue中如何解决跨域

1. 后台处理：core设置为'*'就可以了。
2. vite的配置proxy属性
3. 一个的道理，前端自己配置 ng,路由转发就好了，本质还是绕过浏览器同源策略的请求，浏览器访问浏览器器就不会有这样的问题了。

## 9. router 如何动态的加载路由

```ts
 routes.forEach(route => {
	router.addRoute({
	  path: route.path,
	  component: () => import(`@/views/${route.component}.vue`), // 动态路径[3,5](@ref)
	  meta: route.meta
	});
  });
  router.addRoute({ path: '/:pathMatch(.*)*', redirect: '/404' }); // 添加404路由[3](@ref)
```

## 10. watch和watchEffect的区别
|​**场景**|​**推荐工具**|​**原因**|
|---|---|---|
|需要精确控制依赖|`watch`|避免因自动追踪导致的意外触发（如监听深层对象属性）|
|快速原型开发|`watchEffect`|减少样板代码，依赖关系自动绑定|
|异步操作（如 API 调用）|`watchEffect`|通过 `onInvalidate` 实现竞态控制|
|多个数据源联动|`watch`|支持数组形式监听多源，回调参数明确|


## 11. props和useAttrs的区别

两者互补，useAttrs在我们开发业务组件库的时候经常使用。props没有的，可以通过useAttrs拿到。

```vue
// parent.vue
<children title="This is title" :isShow="false" class="d-f" />

// children.vue
const props = defineProps({
	title: {
		type: String,
		default: ''
	}
})
const attrs = useAttrs()
console.log(attrs) //  { isShow: false, class: 'd-f' }
```

```
el-button会自己接受disabled的属性。
这样开发组件的时候有时候非常的不安全的，所以有禁止属性透传的属性：
```ts
defineOptions({
	inheritAttrs: false
})
```

### 如果想和合并props的传递怎么写？
```ts
const mergeAttrs = computed(() => {...attrs, ...props})
```

## 13. v-if和v-for为什么不建议一起一起使用

这个和vue的设计理念有关了，或者说是 MVVM、MVC 相关，[[关注点分离]]，数据层负责处理数据，过滤数据，渲染层只负责高效的把界面给渲染出来。把两者结合起来，不过是 VM 或者 C，都是框架内部做的事情。

也是基于这个理念，不管是vue3还是vue2都有各自对应的实现。

vue3中，v-if的优先级比v-for高，意味着一个v-for的时候会存在空作用域的情况，浪费性能，vue3直接就给告警了。vue2的话，v-for的优先级高于v-if，已经渲染出来的元素要重复的隐藏，影响渲染的性能。

所以说他们说，他们不建议一起使用。

## 14. v-mono使用场景

|指令|特性|适用场景|
|---|---|---|
|`v-once`|永久静态化内容，无响应式更新|纯静态文本/图标|
|`v-show`|通过 CSS 切换显示，不销毁组件|频繁显隐切换的简单组件|
|`v-memo`|动态条件缓存，支持精准控制更新|高频更新但局部变化的复杂内容|


`v-mode=[] === v-once`

## 15. 为什么不建议使用 index做key，为什么不建议使用随机数做key呢？

这个问题本质还是要讨论 Diff 算法的一个机制。Diff算法核心母的是为了高效的复用 DOM 节点，所以它在判断一个 DOM 节点是不是应该需要刷新的时候，首先会判断这个节点的类型和节点上面 key是否改变了。类型的话，从 div改为h1标签，整个类型都修改了，肯定就是要重现渲染这个 DOM 了，另外一个就是我们现在讨论的 key。key改变了，DOM 就会重新注销渲染，所以为了性能，我们就需要保证 key的稳定性。

而索引值和随机数就明显存在打破这个稳定性的可能。

索引值在数组的排序或者增删的情况下，index挂载在的 DOM 的位置就可能存在变化。

随机数每次渲染的时候都在变化，那 Diff算法就认为你这个节点一致都是新。

终上所述，索引值和随机值不建议作为key。

  
Vue 的 diff 算法会**按顺序对比「旧节点列表」和「新节点列表」的`key`**，规则是：

- **如果新列表中有旧列表的`key`**：复用旧节点，更新内容；
- **如果新列表中没有旧列表的`key`**：销毁旧节点；
- **如果旧列表中没有新列表的`key`**：创建新节点。

## 16. nextTick的作用，实现原理

nextTick 本身就是一个 Promise，DOM 渲染也是微任务，所以 nextTick 会自动添加在微任务最后执行，而不会影响当前函数中其他的同步任务。

```ts
<template>
  <div>
    <button @click="toggleElement">切换显示</button>
    <div v-if="show" ref="content">我是动态元素</div>
  </div>
</template>

<script setup>
import { ref, nextTick } from 'vue';

const show = ref(true);
const content = ref(null);

const toggleElement = () => {
  show.value = !show.value;
  // 直接访问可能得到旧状态（如元素被移除时返回 null）
  console.log("直接访问：", content.value); // 若 show 变为 false，此处输出 null

  nextTick(() => {
    // DOM 已更新，正确获取元素状态
    console.log("nextTick 后访问：", content.value); // 若 show 为 true，此处输出元素；反之仍为 null
  });
};
</script>
```

它为什么能够在 DOM 渲染更新完成之后触发，是因为 DOM 渲染这个操作本身就是微任务调度的。所以添加一个 Promise 会自动添加到这个微任务，这样会保证 DOM 渲染更新完成之后，调用它的 ref可以得到最新的 DOM 节点数据。

## 17. MVVM的理解

### 🧠 核心：用“餐厅”比喻理解 MVVM

为了让你瞬间理解 MVVM 的三个核心部分如何协作，你可以想象一个​**​餐厅​**​的运作模式：

|角色|MVVM 组成部分|在餐厅中的比喻|核心职责|
|---|---|---|---|
|​**​Model​**​|模型|​**​厨房和仓库​**​|管理核心食材（数据）和烹饪方法（业务逻辑）|
|​**​View​**​|视图|​**​餐厅的用餐区、菜单和装潢​**​|呈现菜品（数据展示）和接收顾客的点单指令（用户交互）|
|​**​ViewModel​**​|视图模型|​**​沟通厨房和顾客的服务员​**​|接收点单、通知厨房、将做好的菜品端给顾客|

- ∙
    
    ​**​View (视图) / 用餐区​**​：用户看到的界面。它不处理数据，只负责展示和接收交互，就像用餐区不生产食物，只提供就餐环境。
    
- ∙
    
    ​**​Model (模型) / 厨房​**​：数据和业务逻辑所在。它不知道也不关心数据如何展示，就像厨房只负责加工食材，不关心菜品如何摆盘端给谁。
    
- ∙
    
    ​**​ViewModel (视图模型) / 服务员​**​：这是 MVVM 的​**​精髓​**​。它作为桥梁，接管了原本在 MVC 中由 Controller 处理的很多琐事。
    
    - ∙
        
        当 View（顾客）有需求（点击、输入），服务员（ViewModel）会处理这个指令（比如验证订单是否合理），然后告诉厨房（Model）要做什么菜（执行业务逻辑）。
        
    - ∙
        
        当厨房（Model）做好菜（数据更新了），服务员（ViewModel）会自动端到顾客（View）面前（自动更新视图）。
        
    

​**​这个模式的核心优势在于​**​：服务员（ViewModel）通过​**​双向数据绑定​**​这个“传菜系统”，让厨房和用餐区的沟通变得​**​自动化​**​。你不再需要手动叫服务员来端菜（操作 DOM），菜好了自然会送来。