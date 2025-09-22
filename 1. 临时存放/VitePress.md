# 配置[[unoCSS]]

## Install

```bash
pnpm add -w -d unocss
```

在.vitepress下的`config.mts`

```ts
import { defineConfig } from 'vitepress'
import UnoCSS from 'unocss/vite'

export default defineConfig({
  title: " Yoran秘密空间",
  themeConfig: {},
  vite: {
    plugins: [
      UnoCSS()
    ]
  }
})
```

在入口文件引入即可，vitepress 的入口文件是root 目录下面的`index.md` 文件

```md
---
layout: home
---

<Home />
<script setup>
import 'virtual:uno.css'
import Home from './Home.vue'
</script>

```

这里是把初始化的主体使用 Home 给替换了，初始化的时候如下现实：

![[Pasted image 20250808153301.png]]

> import 'virtual:uno.css' 这个是文章最新的引入方法，它可以动态的收集本项目中用到的原子化的 css，然后再打包进入，没有用到的就打包不进去

## use

```md
# 这里是 MD 文件

<div class='text-red-500 font-bold'>文字</div>
```

md 文件和 vue 都可以直接使用，在 vitepress 中 md 文件等同于 vue, 可以在上面添加<div>标签和`<script setup></script>`。

## shortcuts

