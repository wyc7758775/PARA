

---
author:  橘子哥
createTime: 2022-01-27 19:19  
modificationDate: 星期四 27日 一月 2022 19:19:43
description: DNS解析
category: Web
smallClass: 网络
key: artitel

---

# DNS 解析

https://www.bilibili.com/video/BV1F54y1R7BC?p=2

解析过程基本可以说是分成两种情况.
第一次解析:
	本地DNS服务器寻找未果,就是根服务器找,根服务器就一千多个自然是没有的,然后它会叫你去.conDNS服务器上面去寻找,未果,它叫你去二级域名服务器去找. 然后真的找到了,就返回到本地DNS服务器缓冲下来. 同时也返回给浏览器.
第二次解析:
	直接查本地DNS服务器是否存在,如果存在就直接返回.

![[截屏2022-01-27 19.21.30.png]]