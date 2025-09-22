# MCP协议

要两个前置只是：[[stdio通信方式]] 和 [[sse协议]]

很多人对于MCP被称呼为协议有意思疑惑，认为它不是什么新的东西。

[黑人问号？]

我倒是想问，http协议是新东西吗？TCP协议是新东西吗？MCP和他们在体系上有什么区别吗？提供了一套 API，一套标准的数据结构，这就是新东西。这些都是脱胎于对于现实生活的抽象。

对于 MCP 的质疑就是在显得自己慧眼如珠，显得自己能了。

先从整个 MCP 协议在使用 AI 功能中的调用流程，然后使用一个具体的例子来理解这一过程。

MCP 是工具还是协议呢？我们接入 MCP 之后，它和大模型的工具流程如下：

```PlainText
   用户自然语言输入
        ↓
   AI意图识别引擎
        ↓
   结构化工具调用
        ↓
    MCP协议传输
        ↓
   服务器工具路由
        ↓
    业务API调用
        ↓
   结构化数据返回
        ↓
    MCP协议传输
        ↓
   AI结果处理
        ↓
   自然语言回复
```

### 📊 详细流程分析

#### **1. 用户意图识别阶段**
```
用户输入："我想看看我的书架"
        ↓
AI分析：查看书架 → 选择工具 get_bookshelf
```

#### **2. 结构化数据生成**
```json
{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "params": {
    "name": "get_bookshelf",    // AI识别的工具
    "arguments": {}             // AI提取的参数
  }
}
```

#### **3. MCP服务器路由**
```typescript:/Users/wuyucun/programmer/mcp-server-weread/src/index.ts
server.setRequestHandler(CallToolRequestSchema, async (request) => {
  // request.params.name = "get_bookshelf" (AI已选择)
  switch (request.params.name) {
    case "get_bookshelf": {
      // 开发者定义的业务逻辑
      const wereadApi = new WeReadApi();
      const data = await wereadApi.getEntireShelf();
      // 处理和返回数据
    }
  }
});
```

#### **4. 业务API调用**
```typescript
// 开发者通过 params.name 判断调用哪个工具
const toolName = request.params.name; // "get_bookshelf"

// 调用对应的业务接口
const wereadApi = new WeReadApi();
const shelfData = await wereadApi.getEntireShelf();
const notebookData = await wereadApi.getBookshelf();
```

#### **5. 结构化数据返回**
```typescript
return {
  content: [{
    type: "text",
    text: JSON.stringify({
      stats: { totalBooks, readingBooks, finishedBooks },
      books: [...]
    }, null, 2)
  }]
};
```

#### **6. MCP协议传输回AI**
```json
{
  "jsonrpc": "2.0",
  "result": {
    "content": [{
      "type": "text",
      "text": "{\"stats\":{...}, \"books\":[...]}"
    }]
  }
}
```

#### **7. AI处理并回复用户**
```
AI分析返回数据 → 生成自然语言回复
"您的书架共有245本书，其中53本已读完，113本正在阅读..."
```

### 🎯 关键技术点

#### **1. 意图识别的智能性**
- AI能理解多种表达方式
- 自动匹配最合适的工具
- 智能提取和构造参数

#### **2. 结构化数据的标准化**
- JSON-RPC 2.0协议
- 统一的请求/响应格式
- 类型安全的参数传递

#### **3. 开发者的简化体验**
```typescript
// 开发者只需关注业务逻辑
switch (request.params.name) {
  case "get_bookshelf": {
    // 专注于数据获取和处理
    return processBookshelfData();
  }
}
```

MCP在这个过程中的左右：

```PlainText
AI客户端：专注理解和生成
    ↕️
MCP协议：标准化通信
    ↕️
MCP服务器：专注业务逻辑
```
        

## MCP 协议包括什么内容呢？

一套 API: 

```ts
// MCP 服务器初始化
const server = new Server(
	{
		name: "mcp-server-weread",
		version: "0.1.0",
	},
	{
		capabilities: {
			tools: {},
		},
	}
)
// 注册想要使用的工具
server.setRequestHandler(ListToolsRequestSchema)
// 根据回调调用工具
server.setRequestHandler(CallToolRequestSchema)


// 创建标准IO传输层
const transport = new StdioServerTransport();
// 启动服务器
await server.connect(transport);
```

```ts
{
  tools: [
    {
      name: "tool_name",           // 工具名称（必需）
      description: "...",          // 工具描述（必需）
      inputSchema: {               // 输入参数schema（必需）
        type: "object",
        properties: { ... },
        required: [ ... ]
      }
    }
  ]
}
```

## 需要学习的知识点

```mermaid
flowchart TD
    A[学习MCP的前置知识] --> B
    
    subgraph B[第一阶段：核心基础]
        B1[编程语言<br>（Python/TypeScript/Java/C#）]
        B2[异步编程<br>（asyncio/Promise）]
        B3[API与网络通信<br>（REST/HTTP/WebSocket）]
        B4[数据格式<br>（JSON/JSON-RPC）]
    end
    
    B --> C
    
    subgraph C[第二阶段：工具与协议]
        C1[命令行操作]
        C2[SDK与库的使用]
        C3[协议概念<br>（客户端-服务器架构）]
    end
    
    C --> D
    
    subgraph D[第三阶段：扩展知识（可选）]
        D1[安全概念<br>（OAuth/认证/授权）]
        D2[云原生与容器化<br>（Docker/Kubernetes）]
    end
    
    D --> E[实践练习：<br>从简单MCP服务器开始]
    
    B4 --> F[重点理解JSON-RPC协议]
    C3 --> F
```


它的作用就是给大模型提供一个较为精准的上下文，让大模型输出的结果更加幂等。大模型本身就是一个函数，但他不是一个幂等的函数，而 MCP 可以让它更加的精准接近幂等，这里的幂等是一种抽象的概念。

举一个例子，我们用问 AI，我对于某本书的看法是怎么样的？ 大模型会天南地北的去搜索答案，你是谁，你在网上对这本书说了什么？得出的结论可能每次都不一样。
但是使用了 MCP 注册微信读书的工具，这些工具就是微信读书官方提供给用户的一些接口，比如根据你微信读书的 token 获取这本书上面你记录的笔记，设计了两个工具，一个是获取这本书的详情，另外一个就是获取你在这本书上面的划线和笔记。

然后在 MCP 将这个两个接口返回的数据按照 MCP 协议规范拼接接口给到大模型。是不是就相当于非常精准的提示词呢？越精准是不是意味着得出的结论会靠近你的想象呢？是的。