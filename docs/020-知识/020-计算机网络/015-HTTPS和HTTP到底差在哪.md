---
id: 5eb03767-7eea-4964-9334-b3365985f334
anki: true
---

# HTTPS 和 HTTP 到底差在哪，哪些只是浏览器表现？

## 常见问题

- HTTPS和HTTP有哪些区别？

HTTPS 是 HTTP 语义跑在 TLS 安全通道上。协议依据为 RFC 9110、RFC 9113、RFC 9114（2022-06），证书路径见 RFC 5280（2008-05）；浏览器行为参考 MDN 文档（2026-12-23 查阅）。TLS 怎样认证双方并协商密钥见 [TLS 握手如何建立加密通信](016-TLS握手如何建立加密通信.md)。

## HTTPS 比 HTTP 多了什么？

- 保护: TLS 提供机密性、完整性与服务器认证;
- 边界: HTTPS 不保证网站可信，也不替代权限控制;

```mermaid
flowchart TB
    subgraph P["明文 HTTP"]
        A1["HTTP 报文"] --> A2["TCP"]
    end
    subgraph T["HTTPS"]
        B1["HTTP 报文"] --> B2["TLS 加密与认证"]
        B2 --> B3["TCP"]
    end
    subgraph Q["HTTP/3"]
        C1["HTTP 报文"] --> C2["QUIC 含 TLS 1.3"]
        C2 --> C3["UDP"]
    end
```

读图：三者顶部都是 HTTP 语义；HTTPS 在 TCP 上多一层 TLS，HTTP/3 则把加密并入 QUIC，直接跑在 UDP 上。

## 证书到底证明了什么？

- 绑定: 证书把域名与公钥绑定，靠信任链验证; [RFC5280](https://www.rfc-editor.org/rfc/rfc5280.html)
- 校验: 客户端还查域名、有效期与吊销状态，异常会告警或失败;
- 边界: 有效证书只证明域名密钥受控，不证明网站内容可信;

## HTTP/2、HTTP/3 必须走 HTTPS 吗？

- 标准: `h2c` 可明文；HTTPS 下用 TLS 与 ALPN 协商 h2; [RFC9113](https://www.rfc-editor.org/rfc/rfc9113.html)
- 现实: 主流浏览器只在 HTTPS 上启用 HTTP/2;
- HTTP/3: QUIC 内置 TLS 1.3，没有明文模式; [RFC9114](https://www.rfc-editor.org/rfc/rfc9114.html)

其中 `h2c` 指明文 TCP 上的 HTTP/2；ALPN 让双方在 TLS 握手里选择应用协议。

## HTTPS 页面加载 HTTP 资源会怎样？

- 混合内容: HTTPS 页面加载 HTTP 子资源会削弱保护;
- 处理: 图片音视频多被自动升级，其他类型直接阻止; [MDN](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Mixed_content)
- 工程: 资源、重定向与下载都应走 HTTPS，别靠升级;

例：`https://shop.example` 页面里的 `<script src="http://cdn.example/app.js">` 属于可阻止的混合内容；图片等可升级类型即使能显示，也应直接改成 HTTPS。

## TLS 与 TCP 的关系变了吗？

- HTTP/1.1、2: 通常先 TCP，再 TLS，最后发请求;
- HTTP/3: QUIC 把传输与 TLS 1.3 握手合并;
- 命名: SSL 是旧称，HTTPS 的安全来自实际 TLS;

## 怎样判断真实风险？

- 明文 HTTP: 同链路攻击者可读改内容，也能冒充服务;
- 范围: HTTPS 只护传输，挡不住钓鱼、XSS、越权与数据泄漏;
- 选择: 现代站点默认全站 HTTPS，只给受控本地调试例外;
