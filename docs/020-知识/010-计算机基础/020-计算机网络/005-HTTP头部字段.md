---
id: a45eed75-8839-4c96-9429-3d48ad99eecb
anki: true
---

# HTTP 头部字段分为哪几类，常见字段各管什么？

## 常见问题

- HTTP请求中的头部字段有哪些常见的类型？它们各自的作用是什么？

导语：字段说明“我是谁、要什么、内容怎么解释、连接怎么处理”。

## 为什么旧四分法过时了？

- 旧分法: 早期教材分请求头、响应头、通用头、实体头；
- 现行: [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html) 统一语义，[RFC 9112](https://www.rfc-editor.org/rfc/rfc9112.html) 管 HTTP/1.1 语法；
- 理解: 同一字段可出现在请求或响应，关键看它在消息里的作用。

```mermaid
flowchart TD
    A["起始行：请求行或状态行"] --> B["头部字段：多行 name: value"]
    B --> C["空行：标记头部结束"]
    C --> D["可选正文：由长度或分块定界"]
```
读图：空行是头部与正文的分界；即使没有正文，头部行结束后也必须留出空行。

## 请求怎样表明目标和偏好？

- `Host` 在 HTTP/1.1 必须带，缺失或非法回 400；
- `Accept` 声明客户端可接受的媒体类型；
- `User-Agent` 标识客户端软件与版本。

## 请求怎样携带身份？

- `Authorization` 携带认证凭证；
- `Cookie` 携带服务器先前设置的标识；
- 提醒: `User-Agent`、`Referer` 可伪造，不能当鉴权依据。

## 响应怎样给出位置与内容？

- `Location` 指向 3xx 目标或 201 新建的资源；
- `Set-Cookie` 让客户端保存 Cookie；
- `Content-Type` 说明正文的媒体类型；
- `Content-Encoding` 说明压缩等编码方式。

## 响应怎样认证与校验？

- `WWW-Authenticate` 说明 401 的认证方式；
- `ETag` 标识表示版本，`Last-Modified` 记最后修改时间；
- 验证: 客户端下次可用条件请求确认缓存是否仍有效。

## 还有哪些常见字段值得补上？

- `Origin` 标明发起源；`Referer` 给页面来源，可伪造；
- `Accept-Encoding` 协商压缩；
- `If-None-Match` 用 ETag 做条件请求；
- `Vary` 告诉缓存按哪些请求头字段区分表示版本。

这些字段的语义同样见 [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html)，缓存相关规则见 [RFC 9111](https://www.rfc-editor.org/rfc/rfc9111.html)。

## Date 与 Last-Modified 怎么区分？

- `Date` 是消息生成时间，`Last-Modified` 是资源修改时间；
- 时效: 服务器时钟可能不准，`Date` 不能当精确业务时间；

## Cookie 安全属性与缓存指令怎么读？

- `Set-Cookie`: `Secure` 限 HTTPS，`HttpOnly` 禁脚本读；
- `Cache-Control`: `max-age` 设新鲜期，`no-store` 禁存储；

## `TE` 和 `Transfer-Encoding` 是一回事吗？

- 区别: `Transfer-Encoding` 管消息编码，`TE` 是请求能力头；
- `TE` 在 HTTP/1.1 声明可接受哪些传输编码、是否接受 trailer；
- 边界: 传输编码仅用于 HTTP/1.1；`TE` 不声明长度。

`TE` 是客户端对 transfer codings 与 trailer sections 的能力声明，定义见 [RFC 9110 §10.1.4（2022）](https://www.rfc-editor.org/rfc/rfc9110.html)。正常叠加的是同一 `Transfer-Encoding` 字段里的传输编码值，不是 `TE` 与 `Content-Length` 相加。

## 长度和分块怎么区分？

- `Content-Length` 是正文字节数；
- `Transfer-Encoding` 是传输编码，不是压缩；
- 正常: HTTP/1.1 可发 `Transfer-Encoding: gzip, chunked`；
- 读法: 先 gzip 压缩，再 chunked 分块；
- 发送方: 有 `Transfer-Encoding` 就不再发 `Content-Length`；
- 接收方: 两者同现时以 `Transfer-Encoding` 为准并视为错误。

依据 [RFC 9112 §6.2–6.3（2022）](https://www.rfc-editor.org/rfc/rfc9112.html)：接收方看到两者同现时，`Transfer-Encoding` 覆盖 `Content-Length`，这类消息可能暗示请求走私或响应拆分；服务器可拒绝请求，或仅按 `Transfer-Encoding` 处理，响应后必须关闭连接。选择转发的中间件必须先移除收到的 `Content-Length`，再按 `Transfer-Encoding` 处理。`Content-Encoding` 属于表示编码，与传输编码分属不同层。

例：UTF-8 编码的「你好」占 6 个字节，`Content-Length` 应写 6，而不是 2 个字符。若同一条消息里同时看到 `Transfer-Encoding: chunked` 和 `Content-Length`，不能按两个长度各读一遍。

## 连接与缓存字段管什么？

- `Connection: close` 表示本响应后关闭连接；
- HTTP/1.x 的 `Connection` 是逐跳头，不应原样转发。

例：请求经过客户端 → 代理 → 源站时，某一跳的 `Connection: close` 只约定这一跳在此次响应后关闭；代理到源站那一跳是否保持连接要由代理重新决定。`Authorization` 则是给目标站点的端到端凭证，不应被普通代理当成逐跳字段消费掉。

## HTTP/2、HTTP/3 还这么用吗？

- HTTP/2: 禁用 `Connection`、`Transfer-Encoding` 等连接专属字段；`TE` 只可为 `trailers`；
- HTTP/3: 同样禁用 `Transfer-Encoding`，`TE` 只可为 `trailers`；
- 原因: 多路复用或流复用由协议层负责定界，逐跳字段会冲突；
- 安全: 别把用户输入直接拼进字段，要过滤换行防注入。

依据见 [RFC 9113 §8.2.2（2022）](https://www.rfc-editor.org/rfc/rfc9113.html) 与 [RFC 9114 §4.2（2022）](https://www.rfc-editor.org/rfc/rfc9114.html)：HTTP/2 与 HTTP/3 都不使用传输编码，禁用 `Transfer-Encoding`，`TE` 仅允许 `trailers`。
