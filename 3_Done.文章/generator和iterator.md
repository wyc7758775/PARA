

---
author:  橘子哥
createTime: 2022-01-30 01:00  
modificationDate: 星期日 30日 一月 2022 01:00:12
description: 迭代器
category: Web
smallClass: JavaScript
key: artitle

---

#todo 
- [x] 完成Generator和iterator的的文章

## 资料
* [(1 封私信 / 9 条消息) es6 generator到底有什么用？ - 知乎 (zhihu.com)](https://www.zhihu.com/question/55810122/answer/1988210728)
* [Rx.js 思想入门（讲义） - 知乎 (zhihu.com)](https://zhuanlan.zhihu.com/p/34481617)
	* generator是ES对迭代器的实现，迭代器源于设计模式。(这个事关generator怎么来的)，我们想知道generator有什么的本质其实是了解迭代器有什么作用。

# generator和iterator

![[截屏2022-01-30 02.22.26.png]]
这句感觉啥都没有说.  怎么写法就复杂了,怎么就枯燥了. 复杂体现在哪里?枯燥体现在哪里?如何手抖产生bug的.现在的人出教程都这么随意的么?

## 1.总结一下在此之前的7组遍历的方法
- forEach -> 普通的数组遍历
- map -> 映射, 每一次遍历,返回bool.来决定当前元素是否纳入新的数组
- filter -> 过滤, 每一次遍历,返回bool,来决定当前元素是否纳入新的数组
- reduce -> 归纳, 每一次遍历,将挡元素收归到容器中
- reduceRight -> reduce的反向操作
- every -> 判定是否所有元素都符合一个条件
- some -> 判定是否有某一个或多个符合一个条件

> async是Generator的语法糖，在Generator基础上封装的

## 2. 手写iterator
```js
const arr = ["姓名: 小野", "年龄: 28", "爱好: 我爱JavaScript"];
function getIterator(arr) {
  let i = 0;
  return {
    next() {
      return {
        value: arr[i++],
        done: i > arr.length,
      };
    },
  };
}

const iterator = getIterator(arr);
console.log(iterator.next()); // {value: 姓名: 小野, done: false}
console.log(iterator.next()); // {value: 年龄: 28, done: false}
console.log(iterator.next()); // {value: 爱好: 我爱JavaScript, done: false}
console.log(iterator.next()); // {value: undefined, done: true}
```
## 3. ES6提供的Generator方法
```js
function* createIterator(arr) {
  for (let i = 0; i < arr.length; i++) {
    yield arr[i];
  }
}

const iterator1 = createIterator(arr);
console.log(iterator.next()); // {value: 姓名: 小野, done: false}
console.log(iterator.next()); // {value: 年龄: 28, done: false}
console.log(iterator.next()); // {value: 爱好: 我爱JavaScript, done: false}
console.log(iterator.next()); // {value: undefined, done: true}
```

**基本构成就是* 加上yield.**

## 4.  Generator实现async的写法
大佬写的文章还是不错的 https://juejin.cn/post/6844903599529541645