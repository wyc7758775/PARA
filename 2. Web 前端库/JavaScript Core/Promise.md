参考资料：
1. https://zhuanlan.zhihu.com/p/183801144 -> promise 如何实现
2. https://juejin.cn/post/6844904077537574919  -> 45 道题目，都能够做完，那么 promise 的使用基本就没有任何问题了
3. https://zhuanlan.zhihu.com/p/42377418  Promise 实现原理

# Promise和事件循环

Promise是现在开发必不可少的API，所以它要求我们对于它的API的特性非常的熟悉，同时也成为了面试中的必考题。同样的还有Promise的执行顺序，它和浏览器的[[事件循环机制]]紧密相关。

所以不管是为了平时的开发和调试，还是为了面试，这两方面的知识点都是必须要掌握的。

> all (allFulfill 所有成功才继续) 
> any (firstFulfill 第一个成功就继续) 
> allSettled (allSettled 所有完成才继续) 
> race (firstSettled 第一个完成就继续) 

## Promise.all 和 Promise.allSettled

## Primise.any 和 Promise.race

## Promise和[[事件循环机制]]

### Promise 执行规则

下面是 MDN 的图片，很直接的揭幕了 Promise 内置执行的流程，它的执行规则也是基于这个图的。

![image.png](https://yoran-images-1256970527.cos.ap-guangzhou.myqcloud.com/20250826100239584.png)


## Promise实现原理

JS引擎中的[Promise](https://zhida.zhihu.com/search?content_id=466030038&content_type=Answer&match_order=1&q=Promise&zhida_source=entity)实现当然跟setTimeout没有啥关系。

我们假设题主问的是「手写Promise」，那自然需要依赖某种异步API。如果按照规范，那么最合适的是[queueMicrotask()](https://link.zhihu.com/?target=https%3A//developer.mozilla.org/en-US/docs/Web/API/queueMicrotask) 。不过这个API是很新的（所以可以看到mdn上其polyfill本身反过来是用Promise实现的），而手写Promise通常是为了能在前ES6时代的环境下使用，多数情况下用的是在早年就已经有的API，而setTimeout是最古老的一种，故而被用于兜底。

写得比较考究的「手写Promise」一般还会优先尝试一些其他比setTimeout更接近microtask，调度优先级更高的API，例如我2014年时写的版本就按顺序尝试以下API：

1. ```text
    process.nextTick
    ```
    
    ，Node.js环境
2. ```text
    Object.observe
    ```
    
    ，令人遗憾的在2015年年底废弃了的JS提案，但当初Chrome曾已实现
3. ```text
    setImmediate
    ```
    
    ，已经废弃了的Web API，但IE10和Node.js环境下有
4. ```text
    postMessage
    ```
    
    ，比较接近现代Promise的API出现时（2009年左右）的同期浏览器都具有该API
5. ```text
    Image onerror
    ```
    
    ，更老的浏览器也具有的API
6. ```text
    setTimeout
    ```
    
    ，兜底，用于非浏览器环境的JS运行时（一般也有该API）

具体代码见：[https://http://github.com/hax/my-promise/blob/master/src/asap.js](https://link.zhihu.com/?target=https%3A//github.com/hax/my-promise/blob/master/src/asap.js)。

今天改进的话，可以优先尝试

```text
queueMicrotask
```

，删除

```text
Object.observe
```

。

以上。