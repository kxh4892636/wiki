---
id: a701a70d-35ab-406f-a623-783be5b49a54
anki: true
---

# URI、URL 与 URN 有什么区别，HTTP 为何还依赖 DNS 和传输层？

## 常见问题

- HTTP 与 URI 基础
- URI 与 URL 是什么关系？
- HTTP 依赖哪些协议完成一次通信？

导语：URI 是统一资源标识符的总称；URL 在标识之外还给出定位或访问方式，URN 更强调持久名称。HTTP 负责请求并传输资源表示，还要靠 DNS 与运输层找到并连接对端。

## Web 的三项核心技术各做什么？

- HTML: 标记网页结构与内容；
- HTTP: 规定请求与响应的报文和语义；
- URL: 给出资源位置与访问方式。

三者分工不同：HTML 写内容，HTTP 定交互，URL 定地址。URL 中的域名通常还要由 DNS 解析成 IP 才能建立网络连接。

## URI、URL 与 URN 怎样区分？

| 术语 | 含义 | 例子 |
| --- | --- | --- |
| URI | 统一资源标识符，通用总称 | `https://example.com/a`、`mailto:a@example.org` |
| URL | 在标识资源之外给出访问机制或位置 | `ftp://ftp.example.net/pub/readme.txt` |
| URN | 强调持久名称标识，不依赖资源当前是否可取 | `urn:isbn:9780141036144` |

- URI: 统一资源标识符，是通用总称；
- URL: 提供访问机制或位置的 URI 子集；
- URN: 强调持久名称，不依赖资源当前可取。

[RFC 3986 §1.1.3](https://www.rfc-editor.org/rfc/rfc3986.html#section-1.1.3) 把 URL 视为 URI 的子集，URN 强调持久名称。具体方案不必只属一元，例如同一 URI 方案可同时带命名与访问线索。URI 不只指网址，`mailto:`、`tel:` 也标识可操作对象，不能都当可下载网页。

## 一个 HTTP(S) URL 怎样拆成部件？

```text
https://example.com:8443/docs/page?id=7#section-2
scheme=https; host=example.com; port=8443
path=/docs/page; query=id=7; fragment=section-2
```

- 方案与主机: 决定访问方式与服务位置，端口可省默认值；
- 路径与查询: 参与定位表示，查询常带筛选分页参数；
- 片段: 多用于客户端定位文档位置，通常不发给服务端。

浏览器 URL 解析与同源计算按 WHATWG URL 标准；它面向 Web 实现，不能与通用 URI 分类简单画等号。方案名决定处理器与语法，如 `mailto:` 触发写信、`urn:` 标识名称，却不能直接当网页取回。

## HTTP 一次通信还依赖哪些协议？

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant D as DNS解析器
    participant S as HTTP服务器
    B->>D: 查询 example.com 的地址
    D-->>B: 返回IP地址
    B->>S: 建立运输连接，发送HTTP请求
    S-->>B: 返回状态码、首部与表示字节
```

读图要点：DNS 先把主机名变成 IP，HTTP 报文再经运输连接送到服务器。

- DNS: 把域名解析成服务器地址，受缓存与调度影响；
- 运输层: HTTP/1.1 与 HTTP/2 通常用 TCP，HTTP/3 用 QUIC；
- HTTPS: 在 HTTP 与运输层间加 TLS，提供加密认证与完整性。

HTTP 语义与报文见 [HTTP 内容协商](042-HTTP内容协商与范围请求.md)，连接复用演进见 [HTTP/2 与 HTTP/3](013-HTTP多条TCP连接与HTTP2、HTTP3如何减少等待.md)。
