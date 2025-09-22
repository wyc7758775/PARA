## 1. nodejs事件循环
|性维度|浏览器 (Browser)|Node.js|
|---|---|---|
|​**​运行环境​**​|浏览器渲染引擎 (如 Blink, Gecko)|服务器端 JavaScript 运行时|
|​**​核心目标​**​|处理用户交互、渲染页面、执行 JS|处理文件 I/O、网络请求、数据库操作|
|​**​阶段划分​**​|相对简单，主要区分宏任务和微任务队列|​**​多阶段模型​**​ (Timers, Poll, Check, Close等)|
|​**​微任务执行时机​**​|在每个宏任务执行后、渲染前，清空整个微任务队列|在事件循环的​**​每个阶段结束后​**​，都会清空微任务队列|
|​**​微任务优先级​**​|`Promise.then`、`MutationObserver`同级|​**​`process.nextTick`> `Promise.then`​**​|
|​**​特有API​**​|`requestAnimationFrame`, `MutationObserver`|`setImmediate`, `process.nextTick`, 文件/网络 I/O|
|​**​渲染环节​**​|有，在微任务执行后可能进行UI渲染|无|

