---
id: c405c0bb-5191-45cd-bd62-b10251678aa8
anki: true
---

# WebSocket 是如何建立连接并传输数据的？

## 常见问题

- 简述 WebSocket 是如何进行传输的
- WebSocket 与轮询、SSE 有什么区别？

## 概念索引

- 轮询: 客户端反复发请求询问服务端是否有新数据;
- SSE: 基于 HTTP 的服务端单向实时事件推送流;
- Upgrade: 通过 HTTP 首部请求把连接升级为 WebSocket 协议;
- 101: 协议切换成功的状态码（Switching Protocols）;
- 帧: WebSocket 传输数据的最小二进制单元;
- 掩码: 客户端发出的数据帧必须用随机 4 字节异或加密;
- 心跳: 借 ping 与 pong 控制帧探测长连接是否存活;

## 实时通信有哪些方案？

| 方案 | 通信方向 | 协议基础 | 特点与适用 |
| --- | --- | --- | --- |
| 短轮询 | 客户端拉 | HTTP | 实现简单，但大量空请求浪费带宽、延迟高 |
| 长轮询 | 客户端拉 | HTTP | 服务端挂起连接直至有数据或超时，减少空转 |
| SSE | 服务端单向推 | HTTP | 基于文本流、天然自动重连，适合通知、行情与 AI 流式输出 |
| WebSocket | 全双工双向 | 独立协议（借 HTTP 握手） | 单条 TCP 长期双向收发、首部极小，适合聊天、协同与游戏 |

- 轮询代价: 每次拉取都附带完整 HTTP 请求头，高并发下服务端压力大;
- 选型原则: 仅需服务端单向推送优先考虑轻量的 SSE，需要双向高频低延迟交互选 WebSocket;

## 握手是怎么完成的？

```http
GET /chat HTTP/1.1
Host: example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
```

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

- 借 HTTP 升级: 握手复用了 HTTP 报文与 80/443 端口，便于穿透防火墙和既有代理;
- 协议切换: 服务端返回 `101` 后，同一条 TCP 连接立即切换为二进制帧协议，不再走 HTTP;
- 配对校验: 服务端将 `Sec-WebSocket-Key` 拼接固定 GUID 后做 SHA-1 再 Base64 返回 `Sec-WebSocket-Accept`，客户端核对一致才完成建连;

```text
accept = base64(sha1(key + "258EAFA5-E914-47DA-95CA-C5AB0DC85B11"))
```

## 数据帧里有什么？

| 字段 | 作用 |
| --- | --- |
| `FIN` | 标记是否为当前完整消息的最后一帧 |
| `opcode` | 标识帧类型：文本、二进制、续传帧、`ping`、`pong`、`close` |
| `MASK` | 标记是否掩码，规范要求客户端发的帧必须置 1 |
| `payload len` | 载荷长度（7 位，超长时扩展为 16 位或 64 位） |
| `mask key` | 4 字节随机掩码密钥（仅客户端帧携带） |
| `payload` | 实际业务数据，传输时按掩码逐字节异或 |

- 轻量低开销: 建连后每帧首部最少仅 2~6 字节，远小于 HTTP 文本首部;
- 消息分片: 大消息可拆成多帧传输，首帧带类型 `opcode`，后续帧用续传类型直至 `FIN = 1`;
- 客户端掩码: 防止恶意脚本构造伪造 HTTP 载荷污染老旧中间缓存代理，服务端发回的帧无需掩码;
- 控制帧: `ping`/`pong` 用于保活探测，`close` 携带关闭状态码与原因;

## 连接怎么维护？

- 心跳保活: 客户端或服务端定时发 `ping` 帧，超时未收到 `pong` 即判定死连接;
- 断线重连: 异常断开后采用指数退避加抖动重连，并在重连后按消息序号补拉漏掉的数据;
- 反向代理配置: Nginx 等网关需显式转发 `Upgrade` 与 `Connection` 头，并放宽空闲读超时;
- 优雅关闭: 主动方先发 `close` 控制帧，等对端回 `close` 帧确认后再关闭底层 TCP 连接;
