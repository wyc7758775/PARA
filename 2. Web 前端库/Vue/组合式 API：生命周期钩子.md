---
category:
  - slow-burn
smallClass:
  - 架构师
createTime: 2025-08-06
是否完成: false
---

# 参考资料

[组合式 API：生命周期钩子](https://cn.vuejs.org/api/composition-api-lifecycle.html)

![[Pasted image 20250806230659.png]]

值得一提的是`onErrorCaptured` 这个钩子函数，它可以捕抓setup 、created、中的错误，捕抓到了之后，就不会导致父级组件的报错，也就意味着我们在写组件的时候，都添加上这个钩子函数的话，即便报错也不会连累到更大的范围了，不会连累这个业务操作不了了。
重点是：

`onErrorCaptured`的错误捕获范围存在明确边界，其核心设计是​**​仅捕获子孙组件的错误，而非当前组件自身的同步错误​**​。