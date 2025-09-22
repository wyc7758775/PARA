
## JavaScript

### 1. JavaScript 有哪些数据类型，它们的区别？

Undefined、 Null、 Boolean、Number、String、Object、Symbol、BigInt。

### 2. 数据类型检测的方式有哪些？

**2.1 typeof**

```JS
console.log(typeof 2)            // number
console.log(typeof true)         // boolean
console.log(typeof 'str')        // string
console.log(typeof [])           // object
console.log(typeof function(){}) // function
console.log(typeof {})           // object
console.log(typeof undefine)     // undefined
console.log(typeof null)         // object
```

**2.2 instanceof**

```js
console.log(2 instanceof Number)              // false
console.log(true instanceof Boolean)          // false
console.log('str' instanceof String)          // false
console.log([] instanceof Array)              // true
console.log(function(){} instanceof Function) // true
console.log({} instanceof Object)             // true
```

只能针对对象的类型的检测，但是 `null` 还没有办法。

**2.3 constructor**

```js
console.log([].constructor === Array);      // true  
console.log("abc".constructor === String);  // true  

// 风险：属性可被修改  
function Test() {}  
const obj = new Test();  
obj.constructor = Object;  
console.log(obj.constructor === Test);      // false（误判为 Object）[1,12](@ref)
```

而且也可以直接修改原型为`new Date()` ，所以说这玩意儿它不足够的可靠。

```js
function Test() {}
Test.prototype = new Date();
const a = new Test();

console.log(a); // Date { name: 'wuyucun' }
console.log(a.__proto__); // 2025-08-21T15:58:53.275Z
console.log(a.constructor); // [Function: Date]
```

**2.4 Object.prorotype.toString.call()** 

最可靠的方式了。

```js
console.log(Object.prototype.toString.call(null));      // "[object Null]"  
console.log(Object.prototype.toString.call([]));        // "[object Array]"  
console.log(Object.prototype.toString.call(new Map())); // "[object Map]"  

// 封装为工具函数  
function getType(obj) {  
  return Object.prototype.toString.call(obj).slice(8, -1);  
}  
console.log(getType(42));                // "Number"  
console.log(getType(Promise.resolve())); // "Promise"[1,3,5](@ref)
```

> 同样是检测对象 obj 调用 toString 方法，obj.toString()的结果和Object.prototype.toString.call(obj) 的 结 果 不 一 样 ， 这 是 为 什么？这是因为 toString 是 Object 的原型方法， 而 Array、 function 等类型作为 Object 的实例， 都重写了 toString 方法。


### 3. null 和 undefined 区别

1. undefined 在 JavaScript 中不是一个保留字，这意味着可以使用undefined 来作为一个变量名。
2. `typeof null === object`为`true`。

### 4. `Object.is()`和 `'=='`, 以及`'==='`的区别？

`Object.is()` 约等于 `'==='`,也就是说判断类型之后再比较值。

但是处理了一些特殊情况，比如 `+0`和`-0` 不相等，两个`NaN` 是相等的。

> 这两个是之前违背直觉的东西，凭什么 NaN 不是一样的东西。

### 5. 什么是 JS 的包装类型

```js
cosnt a = 'str'
console.log(a.length)
```

基础类型怎么会有`.length`这个属性呢？这就是包装类型的作用了。JavaScript 将 'abc' 在 后 台 转 换 成`String('abc')`，然后再访问其 length 属性，然后删除这个包装对象。

下面是包装带来的一个非常有误导性的代码。

```js
const a = new Boolean(false)
if (!a) {
	console.log('出现')
}
```

a 是一个对象，所以`!a` 自然还是 `false`。

### 6. 为什么会有 BigInt 的提案？

JavaScript 中 Number.MAX_SAFE_INTEGER 表示最⼤安全数字，计算结果是 9007199254740991， 即在这个数范围内不会出现精度丢失 （⼩数除外）。但是⼀旦超过这个范围，js 就会出现计算不准确的情况，这在⼤数计算的时候不得不依靠⼀些第三⽅库进⾏解决， 因此官⽅提出了 BigInt 来解决此问题。


### 7. 如何判断一个对象是空对象？

```js
if (JSON.stringify(obj) === '{}') {}

if (Object.keys(obj).length < 0) {}
```

### 8. new一个箭头函数会怎么样？

先理解 new 一个普通函数的过程是什么：
1. 创建一个对象
2. `__proto__`指向这个对象的原型函数
3. 将构造函数中`this`的属性指向这个对象
4. 判断 return 的是什么，如果是基础类型就直接返回临时对象，如果是对象就直接返回对象。

### 9. 箭头函数的this指向哪里？

```js
const obj = {
	getArrow() {
		return () => {
			console.log(this === obj)
		}
	}
}
```

通过`Babel`转化为 ES5如下：

```js
var obj = {
	getArrow: function getArrow() {
		var _this = this
		return function() {
			console.log(_this === obj)
		}
	}
}
```

### 10. JS脚本延迟加载的方式有哪一些？

- defer 属性：
	- 和文档同步下载，等待文档解析完成之后再执行。
- async属性：
	- **不让页面等待脚本下载和执行**，从而**异步加载页面其他内容**。
	- 注意：async和defer一样，都不会阻塞其他资源下载，所以不会影响页面的加载。
	- 缺点：**不能控制加载的顺序**
- 动态创建DOM方式
- 使用settimeout延迟方法
- 让js最后加载。

### 11. 尾调用优化

尾调用指的是函数的最后一步调用另一个函数。 代码执行是基于执行栈的， 所以当在一个函数里调用另一个函数时， 会保留当前的执行上下文，然后再新建另外一个执行上下文加入栈中。使用尾调用的话，因为已经是函数的最后一步， 所以这时可以不必再保留当前的执行上下文，从而节省了内存，这就是尾调用优化。但是 ES6 的尾调用优化只在严格模式下开启，正常模式是无效的。

```js
"use strict"; 
// 无优化:尾调用没有返回 
function outerFunction(){
	innerFunction()
} 
// 无优化:尾调用没有直接返回 
function outerFunction() { 
	let innerFunctionResult = innerFunction()
	return innerFunctionResult
} 
// 无优化:尾调用返回后必须转型为字符串
function outerFunction() {
	return innerFunction().tostring()
} 
// 无优化:尾调用是一个闭包
function outerFunction() {
	let foo = 'bar'
	function innerFunction() {
		return foo
	}
	return innerFunction()
}
```

### 12. for...in 和 for...of 的区别

|**特性​**​|`for...in`|`for...of`|
|---|---|---|
|​**​设计目的​**​|遍历对象的​**​可枚举属性​**​（键名）|遍历​**​可迭代对象​**​的值（元素）|
|​**​适用对象​**​|普通对象、数组（不推荐）|数组、字符串、Map、Set、NodeList 等可迭代对象|
|​**​返回值​**​|属性名（字符串类型）|元素值（直接值）|
|​**​原型链处理​**​|遍历自身及原型链上的可枚举属性|仅遍历对象自身元素，忽略原型链|
|​**​遍历顺序​**​|不确定（依赖引擎实现）|按插入顺序迭代|
|​**​性能​**​|较慢（需检查原型链）|较快（基于迭代器）|


### 13. 对原型、原型链的理解

在 JavaScript 中是使用构造函数来新建一个对象的，每一个构造函数的内部都有一个 prototype 属性，它的属性值是一个对象，这个对象包含了可以由该构造函数的所有实例共享的属性和方法。

当使用构造函数新建一个对象后， 在这个对象的内部将包含一个指针， 这个指针指向构造函数的 prototype 属性对应的值，在 ES5 中这个指针被称为对象的原型。

一般来说不应该能够获取到这个值的， 但是现在浏览器中都实现了`__proto__`属性来访问这个属性，但是最好不要使用这个属性 ，因为它不是规范中规定的。ES5中新增了一个Object.getPrototypeOf() 方法，可以通过这个方法来获取对象的原型。

当访问一个对象的属性时， 如果这个对象内部不存在这个属性， 那么它就会去它的原型对象里找这个属性， 这个原型对象又会有自己的原型， 于是就这样一直找下去， 也就是原型链的概念。 

原型链的尽头一般来说都是 Object.prototype 所以这就是新建的对象为什么能够使用 toString() 等方法的原因，最终的原型链是`null`。


### 14. call() 和 apply() 的区别，this?
- 函数调用模式下，`this` 永远指向离它最近的调用对象，如果没有调用对象，`this` 指向 `window`
- 构造函数模式下，构造函数中的 `this` 指向实例化对象
- 箭头函数中的 `this` 指向的是外部作用域的 `this`
- `apply,call,bind` 调用模式下，`this` 指向第一个参数；


它们的作用一模一样，区别仅在于传入参数的形式的不同。
* apply 接受两个参数， 第一个参数指定了函数体内 this 对象的指向，第二个参数为一个带下标的集合， 这个集合可以为数组， 也可以为类数组， apply 方法把这个集合中的元素作为参数传递给被调用的函数。
* call 传入的参数数量不固定， 跟 apply 相同的是， 第一个参数也是代表函数体内的 this 指向， 从第二个参数开始往后， 每个参数被依次传入函数。

### 15. 闭包
- 定义: 外部作用域能够访问到内部作用域的变量的一种方法.
- 场景:
	- 单例模式
	- 私有变量
	- 防抖节流
	- 输出正确的循环结果, var 和 `setTimeout`结合的那个
- 作用总结:
	- 保护私有变量不受外部的干扰
	- 形成不被销魂的栈内存
	- 将上级作用域引用保存下来,实现方法和属性的私有化
### 16. JS 继承

1. 原型链继承

```JavaScript
fucntion Super() {}
Super.prototype = {}

Child.prototype = new Super()
function Child() {}
```

```
缺点: 
  1. 子组件之间共享,会出现篡改的机会
```

2. 构造函数继承(bind)

```JavaScript
funciton Super(name) {
  this.name = name
}
Super.prototype = {}

function Child() {
  Super.apply(this, argument)
}

const child = new Child()
```

```
缺点: 很骚气, 父级上的 `prototype` 都没有继承下来
```

3. 组合继承(原型+ bind)

```JavaScript
funciton Super(name) {
  this.name = name
}
Super.prototype = {}

Child.prototype = new Super()
function Child() {
  Super.apply(this, argument)
}

const child = new Child()
```

```
既可以继承 父级的原型对象, 也可以直接 `Super.apply(this, argument)` 来实现屏蔽属性
```

4. 原型式

```JavaScript
function object(obj) {
  function F() {}
  F.prototype = obj
  return new F()
}

const personObj = {
  name: '沾满',
  nums: [1, 2, 3]
}

const personObj1 = object(personObj)
```

```
1. 没有办法传参数
2. 原型链继承多个实例的引用类型属性指向相同，存在篡改的可能。
```

5. 寄生式继承

```js
function createAnother(original){
  var clone = object(original); // 通过调用 object() 函数创建一个新对象
  clone.sayHi = function(){  // 以某种方式来增强对象
    alert("hi");
  };
  return clone; // 返回这个对象
}
```

> 缺点: 同上
    
6. 寄生组合式继承(企业级)
	- 一个是继承构造函数内的属性,一个是要继承构造函数的原型对象的属性.
	- 我们可以分开进行继承.
	- 1. 继承`prototype`
```JavaScript
function inheritPrototype(subType, superType) {
  const prototype = Object.create(superType.prototype)
  subType.prototype = prototype
  prototype.construtor = subType
}
```

	- 2. 继承构造函数上面的属性:

```JavaScript
function SuperType(){}
SuperType.prototype = {}

// 借用构造函数传递增强子类实例属性（支持传参和避免篡改）
function Child() {
  Supertype.apply(this, arguments)
}
```

- ES6类继承 extends
    - 实现和 [[寄生组合式继承]]一致

## 17. 1. commonJS 的 require和import 的区别?为什么后面要使用import导入
|特性维度|`require`(CommonJS)|`import`(ES6 Modules)|
|---|---|---|
|​**​规范来源​**​|CommonJS 规范|ECMAScript 2015 (ES6) 标准|
|​**​加载时机​**​|​**​运行时加载​**​ (动态)|​**​编译时静态解析​**​ (静态)|
|​**​语法位置​**​|可出现在代码任何地方 (包括条件语句中)|必须位于模块顶层 (动态导入需使用 `import()`)|
|​**​输出特性​**​|​**​值的拷贝​**​ (基本类型为复制，引用类型为共享地址)|​**​值的引用​**​ (动态绑定，模块内变化影响导入)|
|​**​同步/异步​**​|同步加载|静态导入同步，动态导入异步|
|​**​Tree Shaking​**​|不支持|​**​支持​**​ (利于打包优化)|
|​**​主要适用环境​**​|Node.js 传统环境|现代浏览器、Node.js (需配置)|