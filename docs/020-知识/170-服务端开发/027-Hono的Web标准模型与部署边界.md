---
id: d4c4cb7a-ac2f-4c48-b1bb-7ed895f4526c
anki: true
---

# Hono 怎样用 Web 标准处理请求，在 Node 上部署和做流式长连接要注意什么？

## 常见问题

- Hono 如何路由、运行中间件和处理错误？
- Hono 在 Node.js 上部署要注意什么？
- SSE、WebSocket 与静态文件有哪些边界？

Hono 以 Web 标准 `Request`/`Response` 为接口，同一套路由可在多种运行时运行；Node 上由适配器负责接入真实服务器。以下行为对照官方文档，版本以锁定依赖为准。

## Web 标准模型和中间件如何运作？

```mermaid
flowchart TD
  A["运行时收到请求"] --> B["@hono/node-server 转成 Web Request"]
  B --> C["Hono 路由与中间件：可 await next"]
  C --> D["Handler 返回 Response"]
  D --> E["适配器写回 node:http 响应"]
```

- 读图：适配器把 Node 请求转为 Web Request，经 Hono 路由处理后再写回 HTTP 响应。

- Handler 返回 `Response`；状态与头返回前设置
- 中间件先入后出；提前 `return Response` 短路

异常处理：未捕获异常交 `app.onError`；预期内业务拒绝直接返回 4xx，不必抛。

中间件模型见 [Hono Middleware](https://hono.dev/docs/guides/middleware)；`HTTPException` 的构造状态码优先于 `res.status`，且响应开始写出后不能再改，见 [HTTPException 文档](https://hono.dev/docs/api/exception)。

## 路由、上下文与类型有哪些边界？

- 路由按注册顺序匹配，通配兜底放最后，防吞后续路由
- `app.route` 只复制当时子路由，先装配再挂载
- `c.env` 只读；`c.var` 存本请求；body 是一次流

路由语法与通配见 [Routing](https://hono.dev/docs/api/routing)；上下文和 RPC 类型推断见 [Context](https://hono.dev/docs/api/context) 与 [Validation](https://hono.dev/docs/guides/validation)。

## Node 部署、静态文件与退出怎么处理？

- `serve()` 返回 `node:http` Server，由应用关闭
- 静态根路径相对 cwd，容器要用模块 URL 锚定
- 退出: `close` 等在途后关池，兜底计时早于宽限期

缓存：只有带内容哈希的静态资源适合 `immutable` 长缓存，其余用短 `max-age` 或 ETag。

Node 适配与示例见 [Hono Node.js](https://hono.dev/docs/getting-started/nodejs)；静态文件行为见 `@hono/node-server` 官方文档。NotFound 与 405 遵循 Hono 约定：默认方法不匹配回 404，需显式挂 method-not-allowed 中间件。

## SSE、WebSocket 有哪些边界？

- `streamSSE` 发事件；`onAbort` 取消订阅与定时器
- SSE 要关代理缓冲、设够读超时，并用周期性心跳保活
- WS 用 node-server 加 ws；旧 node-ws 已弃用

挂载：WS 路由单独挂，避免 CORS 或压缩中间件改动不可变响应头。 房间或在线连接表若只存在进程内的 Map，就只对当前实例可见；多实例部署需要 Redis Pub/Sub、外置共享状态或专门的连接网关广播，否则同一房间用户跨实例收不到消息。`ws.send` 不等待对端消费，慢消费者的队列必须有上限并选择丢弃或断开。

见 [Streaming Helper](https://hono.dev/docs/helpers/streaming) 与 [WebSocket Helper](https://hono.dev/docs/helpers/websocket)。SSE 与 WebSocket 的通用取舍见[流式接口笔记](021-流式接口如何选型与收尾.md)。

## JSX 与 SSR 有哪些边界？

- `hono/html` 插值自动转义，仅 `raw()` 关闭；组件用 `hono/jsx`
- `jsxImportSource` 指向 `hono/jsx`；`jsxRenderer` 只挂页面路径
- 服务端 `renderToString` 输出，浏览器 `hydrateRoot` 水合

交互组件的水合入口见 [Hono JSX](https://hono.dev/docs/guides/jsx)；错误页按 `Accept` 返回 HTML 或 JSON，生产不要渲染堆栈。
