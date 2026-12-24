---
id: 2571a88a-273a-4ff3-893a-748674bc2773
anki: true
---

# 同一 URL 为什么能返回不同表示，Range 又如何只取一段？

## 常见问题

- 内容协商与编码
- 内容协商如何为客户端挑选资源表示？
- 范围请求如何只取资源的一部分？

导语：资源是概念，表示才是实际传的字节。客户端用 Accept 系列说明偏好，服务器选媒体类型、语言或编码；Range 请求表示中的一段字节。

## 内容协商怎样选择表示？

- 请求偏好: Accept 系列首部表明可接受的表示；
- 权重: q 值只表相对偏好，服务器可选默认或返回 406；
- Vary: 声明选择表示所依据的请求首部，供缓存区分。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant P as 共享缓存
    participant O as 源站
    C->>P: GET 页面 Accept-Encoding: gzip
    P->>O: 未命中，转发偏好
    O-->>P: 200 Content-Encoding: gzip，Vary: Accept-Encoding
    P-->>C: 返回压缩表示
    Note over P: 之后按 Vary 区分可复用缓存
```

读图要点：Vary 告诉中间缓存哪些请求首部的差异不能混用。若语言页漏写 Vary，共享缓存可能把英文页发给中文用户。协商规则见 [RFC 9110 §12](https://www.rfc-editor.org/rfc/rfc9110.html)，缓存选择见 [RFC 9111 §4.1](https://www.rfc-editor.org/rfc/rfc9111.html)。

## 内容编码与传输编码差在哪？

- 内容编码: gzip 等改变表示本身，由请求偏好协商；
- 传输编码: chunked 是逐跳分块，连接层拆装；
- 区分: 前者随表示保存，后者只在当前连接有意义。

[RFC 9112 §7](https://www.rfc-editor.org/rfc/rfc9112.html) 用块大小与结束块界定 HTTP/1.1 消息边界。业务反序列化只需关心解出的表示，不必关心逐跳分块。

## Range 与 206 怎样配合？

- 请求: GET 带 Range 首部，指定资源的字节区间；
- 成功: 返回 206 与 Content-Range，标明区间和总长；
- 被忽略: 服务器可返回 200 完整正文，客户端不能当片段。

例：`Range: bytes=0-999` 请求前 1000 字节。多个范围可分批回 multipart/byteranges，各段有自己的范围头。

## 为什么下载要配合 If-Range？

- 场景: 断点续传时源文件更新，旧前缀拼新后缀会损坏；
- 方法: 校验器仍匹配才回片段，否则给完整新表示；
- 区分: ETag 等用于验证缓存版本，Range 只解决取哪一段。

若不带条件，客户端应检查响应类型和校验器再拼接。缓存验证见 [RFC 9111](https://www.rfc-editor.org/rfc/rfc9111.html)。
