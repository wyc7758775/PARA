

---
author:  橘子哥
createTime: 2022-01-08 20:25  
modificationDate: 星期日 16日 一月 2022 23:28:33
description: CSS
category: Web
smallClass: CSS
key: artitle

---

# BFC
`BFC`是W3C CSS2.1 的一种规范. 全程是Block Formatting Contexts (块级格式化上下文). 
给它下一个定义:

**具有 BFC 特性的元素可以看作是隔离了的独立容器，容器里面的元素不会在布局上影响到外面的元素，并且 BFC 具有普通容器所没有的一些特性。**  

通俗来讲,就是一个封闭的箱子,你在里面不管怎么弄,都不会影响到外面的东西.

当触发`BFC`的时候, 就会贯彻上面这句话啊.

**总结一下它的特性:**
1. 在BFC内部的div的上边距会重合.
2. 可以让浮动元素在于其中, 子元素设置了浮动,父元素添加`overflow: hidden`就触发了`BFC`.父元素就能够被浮动的子元素撑开.
3. 清除文字环绕效果

**要触发`BFC`规范的话, 具备一下条件就可以:**
-   html 根元素(body是BFC的子元素)
-   浮动元素：float 除 none 以外的值
-   绝对定位元素：position (absolute、fixed)
-   display 为 inline-block、table-cells、flex
-   overflow 除了 visible 以外的值 (hidden、auto、scroll) 


**下面是一些评论可以算是对于BFC的补充:**
1. float为left/right是子元素本身触发了BFC，使普通布局流变成了浮动流布局；父级元素因为浮动从而高度塌陷，所以需要overflow来触发父级元素的BFC来重新布局回到普通布局。

2. 理解BFC不能只是从字面上的原理去，还需要结合CSS属性本身，比如position:absolute/fixed 这些优先级高于BFC规则。

内容来源: https://zhuanlan.zhihu.com/p/25321647