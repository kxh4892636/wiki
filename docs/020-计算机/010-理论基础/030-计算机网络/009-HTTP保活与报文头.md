---
id: 4403f3dd-1b0d-49e2-ad16-3554b0c912ec
anki: true
---

# HTTP 的 keepalive 与报文头结构是什么？

## 常见问题

- 简述 HTTP 的 keepalive 的原理和使用场景
- 简述 HTTP 报文头部的组成结构

## HTTP keepalive 的原理是什么？

```text
无 keepalive:
TCP 握手 → 请求 1 → 响应 1 → 四次挥手
TCP 握手 → 请求 2 → 响应 2 → 四次挥手

keepalive:
TCP 握手 → 请求 1 → 响应 1 → 请求 2 → 响应 2 → ... → 关闭
```

- 连接复用: 同一条 TCP 连接串行发多次 HTTP 请求与响应;
- 核心收益: 省去重复 TCP/TLS 握手与慢启动，降低延迟与服务端 CPU;
- 版本差异: HTTP/1.1 默认开启，HTTP/1.0 需显式 `Connection: keep-alive`;
- 边界识别: 靠 `Content-Length` 或 chunked 确定每个报文何时结束;
- 关闭机制: 任一方发 `Connection: close` 或超过服务端空闲超时;
- 重要风险: 残留未读完的响应体会污染后续请求，必须读完或断开;

## keepalive 的使用场景有哪些？

| 场景 | 适合 | 原因 |
| --- | --- | --- |
| 网页加载多个静态资源 | 是 | 单页几十个资源复用连接，大幅减少握手延迟 |
| API 高频调用 | 是 | 降低建连延迟与服务端 TIME_WAIT 压力 |
| 低频一次性请求 | 否 | 空闲连接长期挂起会白占服务端内存与句柄 |
| 需严格隔离的长耗时任务 | 否 | 串行复用容易被前序慢请求阻塞 |

- 浏览器限制: 同源并发连接数约 6 条，连接复用能提升吞吐;
- 队头阻塞: HTTP/1.1 按序收发，HTTP/2 用多路复用解决;
- 超时协调: 服务端、代理与负载均衡空闲超时要错开留余量，一方先关会导致 502 或 EOF;
- 重试边界: 复用死连接的自动重试只应用于幂等或可安全重试的请求;

## HTTP 报文由哪几部分组成？

```text
起始行 (请求行 / 状态行)
首部字段 1: 值
首部字段 2: 值
（空行 CRLF）
报文主体 (可选)
```

- 起始行: 请求为方法 + 目标 + 版本，响应为版本 + 状态码;
- 首部与空行: 若干 `Key: Value` 键值对，空行 CRLF 标记首部结束、主体开始;
- 报文主体: GET 通常为空，204/304 响应也为空;
- 解析约束: 头部不能有未转义换行，否则可能被头部注入;

## 首部字段如何分类？

| 类别 | 作用 | 示例 |
| --- | --- | --- |
| 通用首部 | 请求与响应均可用 | `Cache-Control`、`Connection`、`Date` |
| 请求首部 | 客户端能力与请求条件 | `Host`、`Accept`、`User-Agent`、`Cookie` |
| 响应首部 | 服务端信息与响应控制 | `Server`、`Set-Cookie`、`Location`、`ETag` |
| 实体首部 | 主体格式与长度 | `Content-Type`、`Content-Length`、`Content-Encoding` |

- 端到端首部: 必须透传给最终接收方，如 `Cache-Control`;
- 逐跳首部: 只对当前单跳有效，代理转发时必须剔除;
- 代理风险: 混淆端到端与逐跳会引发缓存或认证问题，未知首部通常应保留透传;

## 常见首部字段有哪些？

- Host: HTTP/1.1 必填，支撑虚拟主机路由，错填会路由到错误站点;
- 报文边界: `Content-Length` 与 `Transfer-Encoding` 冲突可能引发请求走私，代理应拒绝歧义报文;
- 缓存: `Cache-Control` 与 ETag 降低带宽，但需关注一致性，机制见 [浏览器缓存机制](./022-浏览器缓存机制.md);
- Cookie: 会话放客户端，用 HttpOnly、Secure、SameSite 防 XSS/CSRF，详见 [Cookie-Session与JWT](./013-Cookie-Session与JWT.md);
- Content-Type: 解析 JSON 或表单前必须校验媒体类型与字符集;
