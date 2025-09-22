Vite 的配置是面试中的常见考察点，理解其核心配置项和背后原理非常重要。下面我为你梳理了高频的 Vite 配置面试题及参考答案，希望能帮助你准备。

### 📝 ​**​Vite 配置高频面试题​**​

|面试题|参考答案（要点）|考察点/备注|
|---|---|---|
|​**​vite.config.js 文件的作用是什么？​**​|Vite 的​**​配置文件​**​，用于​**​自定义构建和开发行为​**​。可配置入口、路径、服务器选项、插件等。|基础概念|
|​**​如何自定义 Vite 的配置？​**​|在项目根目录创建 `vite.config.js`文件，并导出配置对象。例如，配置开发服务器端口和构建输出目录：  <br>`export default { server: { port: 3000 }, build: { outDir: 'dist' } }`|基本操作|
|​**​vite.config.js 中 server 和 build 部分有哪些常见配置项？​**​|* ​**​server​**​: 配置开发服务器。常见项有 `port`（端口）、`proxy`（代理，用于解决跨域）、`open`（启动后自动打开浏览器）、`cors`（CORS 设置）。  <br>* ​**​build​**​: 配置生产构建。常见项有 `outDir`（输出目录）、`assetsDir`（静态资源输出子目录）、`minify`（压缩工具）、`sourcemap`（是否生成 sourcemap）、`rollupOptions`（Rollup 配置）。|常用配置项，`proxy`和 `rollupOptions`是重点。|
|​**​如何在 Vite 中配置环境变量？​**​|1. 在项目根目录创建 `.env`、`.env.development`、`.env.production`等文件。  <br>2. 变量名需以 `VITE_`开头（如 `VITE_APP_MODE=development`）。  <br>3. 在代码中通过 `import.meta.env.VITE_APP_MODE`访问。|环境变量的命名约定和访问方式是关键。|
|​**​如何在 Vite 中配置别名 (alias)？​**​|在 `vite.config.js`的 `resolve.alias`中配置，通常将 `@`指向 `src`目录：  <br>`import { defineConfig } from 'vite'; export default defineConfig({ resolve: { alias: { '@': '/src' } } });`|简化导入路径的常用配置。|
|​**​Vite 如何配置代理 (proxy) 来解决跨域问题？​**​|在 `vite.config.js`的 `server.proxy`中配置：  <br>`export default { server: { proxy: { '/api': { target: 'http://api.example.com', changeOrigin: true, rewrite: (path) => path.replace(/^\/api/, '') } } } }`|开发阶段前后端联调必备，理解 `changeOrigin`和 `rewrite`的作用。|
|​**​如何在 Vite 中配置插件？​**​|在 `vite.config.js`的 `plugins`数组中配置。例如，使用官方 Vue 插件：  <br>`import vue from '@vitejs/plugin-vue'; export default { plugins: [vue()] }`|插件是扩展 Vite 能力的核心。知道一些常用插件（如 `@vitejs/plugin-react`, `vite-plugin-sass`）是加分项。|
|​**​Vite 生产构建阶段使用什么工具？如何进行深度定制？​**​|Vite 使用 ​**​Rollup​**​ 进行生产构建。  <br>通过 `build.rollupOptions`可以深度定制 Rollup 的配置，例如配置输入、输出、外部依赖、代码分割等。|理解 Vite 和 Rollup 的关系，以及如何利用 Rollup 的配置进行优化。|
|​**​如何优化 Vite 的构建性能？​**​|* ​**​依赖预构建​**​: 使用 `optimizeDeps.include`预构建那些未预构建的依赖项。  <br>* ​**​缓存​**​: 利用持久化缓存 (`cacheDir`) 加速二次构建。  <br>* ​**​代码分割​**​: 利用 RollupOptions 或动态导入 (`import()`) 进行代码分割，避免单个 bundle 过大。  <br>* ​**​异步加载​**​: 使用动态导入实现按需加载，减少初始包体积。|考察对构建优化手段的了解。|

---

### 💡 ​**​进阶与原理​**​

1. ​**​Vite 的开发和生产环境有何不同？​**​
    
    - ​**​开发环境​**​：基于浏览器原生 ES Module，​**​按需编译​**​，启动快，HMR 迅速。
        
    - ​**​生产环境​**​：使用 ​**​Rollup​**​ 进行​**​打包和优化​**​（代码压缩、分割、Tree-shaking），输出高效、静态资源。
        
    
2. ​**​Vite 的热更新 (HMR) 为什么快？​**​
    
    基于浏览器原生 ESM。文件修改时，只需让浏览器重新请求该模块即可，​**​无需打包整个项目​**​或重新加载页面。
    
3. ​**​Vite 如何处理不同类型文件（CSS, 图片等）？​**​
    
    Vite 内置了对许多文件格式的支持。例如，导入 `.css`文件会将其内容注入到页面中；导入图片会返回解析后的 URL。更复杂的处理（如 CSS 预处理器）可通过插件扩展。
    

希望这些梳理能帮助你更好地准备面试。理解配置背后的“为什么”和“怎么用”，比死记硬背更重要。祝你面试顺利！

## 为什么dev 用 esbuild，构建使用 rollup呢？

|特性维度|ESBuild (开发环境)|Rollup (生产环境)|
|---|---|---|
|​**​构建速度​**​|⚡️ ​**​极快​**​ (Go编写，多核并行，10-100倍优势)|✅ 较快 (但基于JavaScript，单线程，速度不及esbuild)|
|​**​Tree Shaking​**​|✅ 支持，但​**​优化精度和成熟度不及Rollup​**​|🎯 ​**​极其精准​**​ (静态分析，Dead Code Elimination能力强)|
|​**​代码分割​**​|⚠️ 支持，但​**​能力相对基础​**​，优化策略不如Rollup灵活|🎯 ​**​非常成熟强大​**​，能生成最优化的chunk|
|​**​CSS处理​**​|⚠️ 支持，但​**​功能仍在发展中​**​ (如CSS代码分割)|🎯 ​**​成熟全面​**​ (支持CSS代码分割、提取等)|
|​**​插件生态​**​|⚠️ ​**​相对年轻​**​，API和生态丰富度不及Rollup|🏆 ​**​非常丰富成熟​**​，Vite可直接复用大量Rollup插件|
|​**​生产优化​**​|⚠️ ​**​功能仍在完善中​**​，优化能力不如Rollup全面|🏆 ​**​久经考验​**​，稳定性和输出质量高，适合生产环境|
|​**​适用场景​**​|​**​开发环境​**​：需要​**​快速启动​**​和​**​热更新​**​|​**​生产环境​**​：需要​**​极致优化​**​、​**​稳定输出​**​和​**​兼容性​**​|