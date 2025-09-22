# stdio通信方式

学习[[nodeJS]]让前端开发一开始最不适应的其实就是它们的各种包名和导出的方法的命名

stdio主要是用于亲戚进程之间的通信，包括父子和兄弟

## 前端需要了解的父进程和子进程的关系



当你关闭启动 Vue 项目的终端时，通常会导致正在运行的 Vue 开发服务器（子进程）也被关闭，这确实是进程间关系和信号传递的结果。流程图如下：

```mermaid
flowchart TD
    A[启动Vue项目<br>npm run serve] --> B[终端成为父进程<br>Vue服务为子进程]
    B --> C{关闭终端?}
    
    C -- 是 --> D[终端向Vue服务发送SIGHUP信号]
    D --> E[Vue开发服务器进程终止]
    E --> F[浏览器无法访问项目]
    
    C -- 否 --> G[终端与Vue服务持续运行]
    
    H[希望关闭终端后服务保持运行?] --> I
    subgraph I [解决方案]
        direction LR
        I1[使用 nohup]
        I2[使用进程管理工具 PM2]
        I3[使用 screen 或 tmux]
    end
    
    I --> J[Vue服务变为孤儿进程<br>被init/systemd接管]
    J --> K[关闭终端后服务仍在运行]
```

从上图可以看出，关闭终端导致 Vue 服务停止，其核心原因在于 ​**​SIGHUP (Signal Hang Up) 信号​**​的传递。终端关闭时，系统会向该终端关联的会话（Session）发送 SIGHUP 信号。默认情况下，这个信号会通知会话内的所有进程（包括你的 Vue 开发服务器）退出。

### 💡 如何让服务在关闭终端后继续运行

如果你希望关闭终端后，Vue 开发服务器仍然在后台运行，可以参考流程图中的解决方案，这里再为你补充一些具体命令：

1. ​**​使用 `nohup`(不挂起)​**​
    
    在启动命令前加上 `nohup`，让进程忽略 SIGHUP 信号，并将输出重定向到文件（默认 `nohup.out`）。
    
    ```
    nohup npm run serve &
    ```
    
2. ​**​使用进程管理工具 (如 `PM2`)​**​
    
    PM2 是专业的 Node.js 进程管理工具，可以守护进程、监控和负载均衡。
    
    ```
    # 安装 PM2
    npm install -g pm2
    
    # 使用 PM2 启动 Vue 项目
    pm2 start npm --name "my-vue-app" -- run serve
    
    # 此后关闭终端也无妨，进程会被 PM2 守护
    # 常用命令
    pm2 stop my-vue-app    # 停止应用
    pm2 restart my-vue-app # 重启应用
    pm2 delete my-vue-app  # 删除应用
    pm2 logs my-vue-app    # 查看日志
    ```
    
3. ​**​使用终端复用器 (如 `screen`或 `tmux`)​**​
    
    这类工具可以创建独立的会话，即便关闭终端窗口，其中的进程也会继续运行。
    
    ```
    # 以 screen 为例
    # 安装 screen (如未安装)
    # sudo apt-get install screen  # Ubuntu/Debian
    
    # 创建一个新的 screen 会话并命名
    screen -S vue-session
    
    # 在新会话中启动项目
    npm run serve
    
    # 然后按下 Ctrl + A, 再按 D 脱离当前会话
    # 此时可以安全关闭终端
    
    # 需要恢复会话时，重新连接即可
    screen -r vue-session
    ```
    

### 📝 总结与建议

- ​**​常规开发​**​：直接在同终端中 `Ctrl+C`停止服务是最简单的方式。
    
- ​**​临时后台运行​**​：使用 `nohup`或 `&`将进程置于后台。
    
- ​**​长期或生产环境​**​：强烈推荐使用 `PM2`等进程管理工具，功能更强大稳定。
    

希望这些解释和方案能帮助你更好地理解和管理开发环境中的进程。