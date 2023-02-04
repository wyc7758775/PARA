---
author:  橘子哥
createTime: 2022-02-14 21:58  
modificationDate: 星期一 14日 二月 2022 21:58:02
description:  webpack4.0和5.0版本
category:  Web
smallClass: 自动化工具
key: artitle

---

# webpack

## 一、功能总览

- 能够节写 CommonJs 和 ES module 的语法. 自动合并这些模块的代码.
- 默认是只能识别 js 和 json,所以为了适应 web 前端开发的工程.需要额外配置一些解析器.这些解析器放在 loader 配置属性当中
- css 使用 style-loader 和 cs-loader, 图片在 4.0 版本可以使用 file-loader 或者 url-loader 来解析.
- 为了自动把把生成好的 js 文件自动引入到 html 当中.需要使用 htmlWebpackPlugins 的插件进行配置.还能使用默认的模版
- 如果要使用其他预编译 scss、sass、styleUi,同样是需要对应的 loader
- 生成的 js 文件浏览器不识别,就需要 babel 来对你的 es6 翻译成 es5 语法.

由此, 一个基本的自动化打包工具就可以构成了 .
如果还要在开发环境中进行更好的开放的.

- 需要修改了 js 代码,网页就能够自动刷新,并自动打包好. 最常用的就是 webpack-dev-serve 插件.
- 更进一步的就是使用热更新功能,英文缩写是 HMR. 差量更新的功能.
- 差量更新的功能,也叫 HMR,css 的 style-loader 自带有,所以不用配置.而 js 没有,所以需要手动配置 module.asset 一套逻辑
- vue 同理,react 是通过 babel-press 内置功能来实现的

上面两部分就构成了基本的项目工程化.

其他部分就到了性能优化和方便项目调试的部分了.

**性能优化**这些手段: 代码压缩、代码分割、tree-shaking 等
**项目调试**有些手段: `sourceMap`的配置, webpack-dev-serve、HMR

学习webpack,第一层是学习webpack的配置方式.第二层是学习它的配置思路,为什么要这样配置,第三层是学习loader的原理、手动写自己的plugins.

前两层已经能够保证你能够很好的灵活使用webpack来搭配自己的项目脚手架了 .后者是让自己可以站在造轮子的角度去学习,提升自己对于前端工程化的实现原理的理解.

## 二、webpack安装方式

### 2.1 初始化项目

```bash
npm init -y
```

`-y`中的代表`yes`, 如果不用话,会弹出很多默认配置,需要手动yes.

初始化成功之后,会在当前目录目录下生成`package.json`文件.

> 由于我们前端的工程化是基于node,所以在使用任何工具之前,都需要配置好node开发环境.

### 2.2 安装webpack和webpack-cli

> webpack-cli用于在命令行中运行webpack，cli即命令行接口（Command Line Interface）

```bash
npm install --save-dev webpack webpack-cli
```

安装成功之后,可以在`node_modules`中的`.bin`文件夹中可以看到这两个库的执行命令.

我们平时在终端中执行`npx xxx`就是执行这里面的脚本文件.

## 2.5 配置快捷使用命令

```json
// package.json
{
  "scripts": {
    "build": "webpack",
  }
}

```

之后我们就可以使用`npm run build`来执行`node_modules`中`.bin`文件夹中`webpack`脚本.

npm自定为我们加上了`node_modules/.bin`的前缀.

> npx是npm的高级使用形象.如果这个包在当前环境不存在,会自动下载一个临时的包来运行,而不会影响到当前的环境.运行完毕之后,就把这个包给删除.

## 2.4 初始化`webpack.config.js`

```json
const path = require('path')

module.exports = {
  entry: "./index.js",
  output: {
    filename: "main.js",
    path: path.resolve(__dirname, "dist"),
  }
}
```

- `_dirname`代表当前目录

上面就是webpack打包最基本的配置.一个输入文件,一个输出文件.


## 三. 不同的打包方式

我们不同的环境需要不同的配置,这个就不能单单使用`webpack.config.js`这么一个文件了.当然了,在vue-cli3.0中,就是只有一个配置文件的,里面需要的可能配置,都是通过传进去的参数来进行判断.

### 开发环境打包配置

### 生产环境打包配置

### 合并两者共有的配置

### 搭配 package.json 快捷使用对应配置

```json
{
  "scripts": {
    "build": "webpack --config webpack.pro.js",
	 "dev:build" "webpack --config webpack.dev.js"
  }
}
```

## 代码切割

```json
{
  "optimization": {
    "splitChunks": {
      "chunks": "all"
    }
  }
}
```
