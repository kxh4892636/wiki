---
id: 5d8c28fa-5bac-480f-b5d4-0afca9de078c
anki: true
---

# WebSocket、SSE 与轮询怎样承载实时更新？

## 常见问题

- WebSocket 与实时推送
- WebSocket 与轮询、SSE 有什么区别？
- 简述 WebSocket 是如何进行传输的

导语：实时更新先看消息由谁发起、方向是单向还是双向，再看频率与恢复要求。短轮询与长轮询借用 HTTP 请求响应，SSE 用一条响应持续推文本，WebSocket 握手后切换为双向消息帧。

## 短轮询与长轮询差在哪？

- 短轮询: 定时请求，空转多，延迟受间隔限制；
- 长轮询: 服务器无数据就暂挂，有消息或超时才响应；
- 代价: 每个在线者常占一个挂起连接，频繁消息开销大。

长轮询返回后客户端立刻再发下一轮，本质仍是一问一答；短轮询可能复用 TCP，但每次仍有完整请求与响应。

## SSE 怎样推送文本事件？

- 方向: 服务器经一条 HTTP GET 响应单向推送文本事件；
- 自动重连: EventSource 重连时可带 Last-Event-ID 续传；
- 格式: UTF-8 文本流，字段行组成事件，空行分隔并须及时刷新。

| 字段 | 含义 |
| --- | --- |
| data | 事件数据，多个 data 行会拼接并补换行 |
| event | 自定义事件名，缺省时派发 message 事件 |
| id | 事件标识，断线续传时作为 Last-Event-ID 发送 |
| retry | 建议客户端重连前等待的毫秒数 |

```text
retry: 3000
id: 42
event: price
data: {"price":12.5}

```

读例要点：空行结束一条事件，浏览器派发名为 price 的事件，数据是那行 JSON 字符串；若断线，约等 3 秒重连并带 Last-Event-ID: 42。冒号开头的注释行可作心跳；代理或压缩缓冲会让消息迟延到达。事件格式与重连规则见 [WHATWG HTML 标准](https://html.spec.whatwg.org/multipage/server-sent-events.html)。

## EventSource 有哪些适用边界？

- 只读: 只能 GET，不能自定义请求头或请求体；
- 跨源: 带 Cookie 等凭证须显式开启且服务端允许；
- 文本: 只支持 UTF-8 文本，二进制推送不适合。

因此 SSE 适合通知、行情、新闻等只需服务端说话的文本推送；双向交互、二进制流或高频低延迟通信应另选 WebSocket 等通道。

## WebSocket 怎样建立与传输？

- 握手: 借 HTTP 升级，服务器回 101 后改传 WebSocket 帧；
- 通信: 双方可随时发文本或二进制帧，也可 Ping/Pong；
- 边界: 握手键不是认证；加密用 wss，仍须验 Origin 与权限。

```mermaid
sequenceDiagram
    participant C as 浏览器
    participant S as 服务端
    C->>S: GET 带 Upgrade: websocket 与 Sec-WebSocket-Key
    S-->>C: 101 Switching Protocols 与 Accept 校验值
    Note over C,S: 从此改传 WebSocket 帧，不再是 HTTP 请求响应
    C->>S: 文本或二进制消息帧
    S-->>C: 主动推送消息帧
    S-->>C: Pong 回应客户端 Ping
```

读图要点：101 完成协议切换后双方对等通信；之后由 WebSocket 帧而非 HTTP 报文承载消息。浏览器 API 用 open、message、error、close 通知状态，send 可发文本或二进制。基础握手与帧见 [RFC 6455](https://www.rfc-editor.org/rfc/rfc6455.html)，在 HTTP/2 上建立 WebSocket 见 [RFC 8441](https://www.rfc-editor.org/rfc/rfc8441.html)。

## WebSocket 与 SSE 怎么选？

| 维度 | SSE | WebSocket |
| --- | --- | --- |
| 方向 | 服务端到客户端单向 | 双向全双工 |
| 传输 | HTTP 文本事件流 | 独立协议帧，支持二进制 |
| 重连 | 浏览器自动重连，可续事件编号 | 应用自行实现心跳与重连 |
| 典型场景 | 通知、状态、行情文本推送 | 聊天、协作、游戏、高频双向 |

选择判据是通信方向、消息形态与团队承担长连接治理的成本。只推送文本优先 SSE；需要客户端持续发消息、二进制帧或更低协议开销时用 WebSocket；偶尔查询无需长连接。

## 长连接为什么仍要设计可靠性？

- 心跳: 定时探活区分静默与断线，但不证明业务已处理；
- 重连: 指数退避加随机抖动，避免所有人同时重连；
- 补数: 按序号或游标补缺口并去重；多实例需跨节点广播。

SSE 自动重连不等于业务消息必达：Last-Event-ID 只是续传线索，服务端要保留可重放事件并允许幂等重放。WebSocket 的 Ping/Pong 只测连接活性，同样不能替代应用确认。

## 长连接还有哪些工程代价？

- 代理超时: 空闲可能被中间设备断开，心跳与重连须适应；
- 背压: 接收快于处理会积压，需限流、批处理或可背压通道；
- 资源: 每个长连接占服务端资源，浏览器同域并发也有限。

高频消息还会放大请求头与认证开销；页面离开前应关闭连接，避免阻止进入 bfcache。需要二进制流且要求应用背压时可评估 WebTransport，但要承担新协议与部署成本。连接复用背景见 [HTTP 多路复用](013-HTTP多条TCP连接与HTTP2、HTTP3如何减少等待.md)。
