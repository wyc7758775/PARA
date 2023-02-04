

---
author:  橘子哥
createTime: 2022-01-19 20:31  
modificationDate: 星期三 19日 一月 2022 20:31:48
description: 
category: 面试
smallClass: JavaScript
key: artitle

---

# 手写实现trim

主要涉及[[正则基础]]的知识点.

```js
const str = '     abscc     '

const regStart = /^\s*/g
const regEnd = /\s+$/g

const targetStr = str.replace(regStart, '').replace(regEnd, '')
```

知识点：

- `replace`返回一个新的值，所以可以连续`.replace`.


```js
const reg = /(^\s*)|(\s*$)/gi
const targetStr = str.replace(reg, '')
```


使用字符截取方法，性能更加的强，比正则表达式还要强:

```js
  String.prototype.trim = function () {
	var str = this,
	  str = str.replace(/^\s+/, "");
	for (var i = str.length - 1; i >= 0; i--) {
	  if (/\S/.test(str.charAt(i))) {
		str = str.substring(0, i + 1);
		break;
	  }
	}
	return str;
  };
```

- 倒循环的时候，退出循环的条件是 `\S`. 不为零。然后看此时循环到的此时。使用`substring(0, i + 1)`方法就可以把字符串尾部的空格。