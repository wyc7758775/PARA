
---
createTime: 2023-01-19 13:27  
modificationDate: 星期四 19日 一月 2023 13:27:35
description: 可以画流程图，各种echart的图片
category: 程序员
smallClass: 开发工具
key: artitle
---

## 一、基本使用

信息全部来源，这里仅仅作为提炼使用，官网才是最清晰的文档。

官网地址： https://mermaid.js.org/intro/ 

下面是一个简单的例子：

**graph**

```mermaid
graph TD
	start --> B[\It is graph?\] --yes--> C(intro)
	B --no--> D(go home)
	D & C --> E((end))
```

**flowchart**

```mermaid
flowchart TD
	a[start] --> b[stop]
	a --> c[end]
```

源代码如下：

```text
graph TD
	start --> stop
```

**mermaid :** code类型。包裹着的code会自动进行mermaid解析
 **graph :**  mermarid类型。 代表下面的code会作为流程图来进行解析
 **TD :**  方向。
**start和stop :**  grapth模块对象。
**-->:** 箭头。
**(()):** 对象的边框。

由此可以看出来mermaid基本的构成就三要素: mermaid type、direction type、line type、border type、object。

## 二、属性

***Mermaid Type:***

|属性名|作用|描述|
|---|---|--|
|graph|流程图|语法简单风格较为好看的流程图|
|flowchat|同上|朴素风格的流程图|
|pie|饼状图|显示对象之间的百分比|
|sequenceDiagram|时顺图|纵轴表示时间递进，横轴表示对象|

> 基本就用上这些，更多看官网

***direction type***

|属性名|作用|描述|
|---|---|--|
|TB|top to bottom| 从上到下|
|TD| op-down/ same as top to bottom| 同上|
|BT|bottom to top|和上反之|
|RL|right to left|从右到左|
|LR|left to right|和上反之|

***line type***

|Length|1|2|3|
|---|---|--|--|
|Normal|---|----|-----|
|Normal with arrow|-->|--->|---->|
|Tick|===|====|=====|
|Thick with arrow| ==> | ===> | ====> |
| Dotted| -.- | -..-| -...-|
|Dotted with arrow|-.->|-..->|-...->|


***border type***

|属性名|作用|
|---|---|
|[]|矩形|
|()| 圆角矩形|
|(())|圆形|
|[\\]|平行四边形|
|[//]|平行四边形|
|>]|箭头边框
|{{}}|六边形|
|[/\\]| 正梯形|
|[\\/]| 反梯形|

很形象，而且内容，生动形象

```mermaid
graph TD
	A(start) --> B((stop))
	A --> C[\who are you?\]
	C --cat---> D[/where?/] --BeiJing---> F[To homework]
	C --dog---> E[who]
	D --LiuZhou---> G[goHome]
	G --> id1>grade] --> id2{{aiqiyi}}
	E --> id3{youku}
```

## 三、例子

### *3.1 pie*

```mermaid
pie title What China doesn't have?
	 "石油" : 25
	 "基建" : 40
	 "航天" : 35
```

### *3.2 sequenceDiagram*

* participant:

```mermaid
sequenceDiagram
    participant Bob
    participant Alice
    Alice->>Bob: Hi Bob
    Bob->>Alice: Hi Alice
```

* actor: 

```mermaid
sequenceDiagram
    actor Alice
    actor Bob
    Alice->>Bob: Hi Bob
    Bob->>Alice: Hi Alice
```

* as:

```mermaid
sequenceDiagram
    participant A as Alice
    participant J as John
    A->>J: Hello John, how are you?
    J->>A: Great!
```

* autonumber
```mermaid
sequenceDiagram
    autonumber
    Alice->>John: Hello John, how are you?
    loop Healthcheck
        John->>John: Fight against hypochondria
    end
    Note right of John: Rational thoughts!
    John-->>Alice: Great!
    John->>Bob: How about you?
    Bob-->>John: Jolly good!
```

* 实际例子
```mermaid
sequenceDiagram
	autonumber
    actor T as 系统管理员
    participant A as 登录管理
    participant B as 主界面
	T ->> A: 启动
	A ->> A: 验证
	A ->> B: 调用
	B ->> T: 显示主界面
```

### *3.3 flowchart*

```mermaid
graph LR
    A[Hard edge] -->|Link text| B(Round edge)
    B --> C{Decision}
    C -->|One| D[Result one]
    C -->|Two| E[Result two]
```
