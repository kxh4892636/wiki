---
id: 4403f3dd-1b0d-49e2-ad16-3554b0c912ec
anki: true
---

# HTTP 的 keepalive 与报文头结构是什么？

## 常见问题

- 简述 HTTP 的 keepalive 的原理和使用场景
- 简述 HTTP 报文头部的组成结构

## 概念索引

- 持久连接: 在同一条 TCP 连接上复用发送多次 HTTP 请求;
- Connection: 逐跳首部，控制当前连接保持或关闭;
- 报文结构: 起始行 + 首部字段 + 空行 + 报文主体;
- 通用首部: 请求与响应都可使用的首部字段;
- 请求首部: 仅用于客户端请求的附加信息;
- 响应首部: 仅用于服务端响应的附加信息;
- 实体首部: 描述报文主体类型、长度与编码的字段;

## HTTP keepalive 的原理是什么？

```text
无 keepalive:
TCP 握手 → 请求 1 → 响应 1 → 四次挥手
TCP 握手 → 请求 2 → 响应 2 → 四次挥手

keepalive:
TCP 握手 → 请求 1 → 响应 1 → 请求 2 → 响应 2 → ... → 关闭
```

- 连接复用: 在同一条 TCP 连接上串行发送多次 HTTP 请求与响应，不每次重建连接;
- 核心收益: 省去重复 TCP 三次握手、TLS 握手与慢启动过程，显著降低延迟与 CPU 开销;
- 版本差异: HTTP/1.1 默认开启持久连接，HTTP/1.0 需显式携带 `Connection: keep-alive`;
- 边界识别: 复用连接必须靠 `Content-Length` 或 `Transfer-Encoding: chunked` 确定每个报文何时结束;
- 关闭机制: 任一方发送 `Connection: close` 或超过服务端 `Keep-Alive` 空闲超时即断开连接;

```http
GET /index.html HTTP/1.1
Host: example.com
Connection: keep-alive

HTTP/1.1 200 OK
Content-Length: 5
Connection: keep-alive
Keep-Alive: timeout=5, max=100

hello
```

## keepalive 的使用场景有哪些？

| 场景 | 适合 | 原因 |
| --- | --- | --- |
| 网页加载多个静态资源 | 是 | 单页几十个资源复用连接，大幅减少握手延迟 |
| API 高频调用 | 是 | 降低建连延迟与服务端 TIME_WAIT 压力 |
| 低频一次性请求 | 否 | 空闲连接长期挂起会白占服务端内存与句柄 |
| 需严格隔离的长耗时任务 | 否 | 串行复用容易被前序慢请求阻塞 |

- 浏览器限制: 浏览器对同源并发 TCP 连接数有限制（通常 6 条），复用连接可提升吞吐;
- 队头阻塞: HTTP/1.1 长连接仍需按序收发响应，HTTP/2 通过帧级多路复用彻底解决;
- 超时协调: 服务端应设合理 `idle timeout` 清理空闲连接，且代理超时需与上游保持一致避免竞态断连;

## HTTP 报文由哪几部分组成？

```text
起始行 (请求行 / 状态行)
首部字段 1: 值
首部字段 2: 值
（空行 CRLF）
报文主体 (可选)
```

| 部分 | 请求报文 | 响应报文 |
| --- | --- | --- |
| 起始行 | 方法 + 请求目标 + 协议版本 | 协议版本 + 状态码 + 原因短语 |
| 首部字段 | 若干 `Key: Value` 键值对 | 若干 `Key: Value` 键值对 |
| 空行 | 标记首部结束、主体开始 | 标记首部结束、主体开始 |
| 报文主体 | 提交的数据，GET 通常为空 | 返回的资源内容，204/304 为空 |

```http
POST /api/users HTTP/1.1
Host: example.com
Content-Type: application/json
Content-Length: 27

{"name":"alice","age":18}
```

## 首部字段如何分类？

| 类别 | 作用 | 示例 |
| --- | --- | --- |
| 通用首部 | 请求与响应均可用 | `Cache-Control`、`Connection`、`Date` |
| 请求首部 | 说明客户端能力与请求条件 | `Host`、`Accept`、`User-Agent`、`Cookie` |
| 响应首部 | 说明服务端信息与重定向等 | `Server`、`Set-Cookie`、`Location`、`ETag` |
| 实体首部 | 描述报文主体的格式与长度 | `Content-Type`、`Content-Length`、`Content-Encoding` |

- 端到端首部: 必须透传给最终接收方，如 `Cache-Control`、`Content-Type`;
- 逐跳首部: 只对当前单跳链路有效，代理转发时必须剔除，如 `Connection`、`Keep-Alive`、`Transfer-Encoding`;

## 常见首部字段有哪些？

| 字段 | 方向 | 作用 |
| --- | --- | --- |
| `Host` | 请求 | 指定目标主机域名，HTTP/1.1 必填（支撑虚拟主机） |
| `Connection` | 双方 | 控制连接保持或关闭，并列出逐跳首部 |
| `Content-Type` | 双方 | 标明主体的媒体类型与字符集 |
| `Content-Length` | 双方 | 标明主体精确字节长度 |
| `Transfer-Encoding` | 响应 | 标明传输编码，如 `chunked` 分块传输 |
| `Cache-Control` | 双方 | 控制浏览器与代理的强缓存策略 |
| `Cookie` / `Set-Cookie` | 请求/响应 | 携带与下发客户端会话状态 |
| `ETag` / `Location` | 响应 | 分别标识资源版本与重定向目标地址 |
