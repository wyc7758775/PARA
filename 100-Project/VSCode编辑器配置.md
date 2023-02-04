

---
author:  橘子哥
createTime: 2022-02-10 16:41  
modificationDate: 星期四 10日 二月 2022 16:41:49
description: VSCode常用配置 
category: 程序员
smallClass: 开发工具
key: artitle

---

# VSCode编辑器配置

| 名称           | 作用           |
| -------------- | -------------- |
| background     | 背景图         |
| Bether Comments | 更好的代码注释 |
| Color Highlight               |        颜色高亮        |
| Document This | 输入`\\`可以选择自定义头部注释
| GitLens git | git代码追踪,可以查看每一行是谁,什么时候上传的
| Path Autocomplete | 路径不全
| Polacode-2020| 生成代码截图
| vim | 不解释
| waketime | 监听你时间花到了哪里
| jsdoc |  自动生成jsdoc风格的函数注释
| preview jsdoc | 预览jsdoc生成的文档
| Image preview | 图片预览
| Import Cost | 自动现实引入的包的大小
| Simple React Snippets| react快捷输入,webstore自带的
| Draw.io Integration | 流程图工具
| Noctis | 主题大合集
| Material Icon Theme | 种类最多的文件图标

## 1. jsdoc

![](https://p1-jj.byteimg.com/tos-cn-i-t2oaga2asx/gold-user-assets/2020/7/28/173947548361d59e~tplv-t2oaga2asx-watermark.image)

```json
{
    "jsdoc.author": "橘子哥哥" // 配置jsdoc的注释
}
```

## 2. preview jsdoc

`ctrl + shift + P` 后输入`preview jsdoc`并选择`Preview JSDoc: Open Browser`命令


### 3. Draw.io Integration

生成后缀喂`.drawio`就可以自动出现了