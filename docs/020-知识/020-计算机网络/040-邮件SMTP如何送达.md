---
id: 4b801141-934d-4079-b1e2-78536eedb7dd
anki: true
---

# 邮件如何从发件人抵达收件箱，SMTP 与现代邮件差在哪？

## 常见问题

- 电子邮件与 SMTP
- 电子邮件系统由哪些部分组成？
- 邮件访问协议解决什么问题？

导语：发信是把邮件推给服务器并逐域中继，收信是用户从邮箱取回。SMTP 负责前者，POP3、IMAP 或网页 HTTP 负责后者；现代邮件还在 SMTP 上协商编码与安全扩展。

## 一封邮件经过哪些角色？

- 用户代理: 邮件客户端，供用户写信、阅读和管理邮箱；
- 提交与中继: 客户端交给发信服务器，服务器之间按收件域转发；
- 收件端: 服务器把信投入邮箱，用户经 IMAP、POP3 或 HTTPS 读取。

```mermaid
sequenceDiagram
    participant M as 邮件客户端
    participant A as 发件服务器
    participant B as 收件域MX服务器
    participant U as 用户邮箱
    M->>A: 提交邮件到587端口并接受鉴别
    A->>B: SMTP 按收件域直连投递
    B->>U: 写入邮箱
    Note over A,B: 对方暂不可用时，A 先入队并稍后重试
    U-->>M: 用户经 IMAP、POP3 或 HTTPS 拉取
```

读图要点：服务器之间是推送式中继，用户读信则是单独的访问协议。提交服务与中继分工可分别实施鉴别与限发策略，见 [RFC 6409](https://www.rfc-editor.org/rfc/rfc6409.html)。

## SMTP 为什么能暂存重试？

- 基础: TCP 上逐跳发命令收应答，支持排队与重试；
- 找 MX: 查收件域的 MX 记录定位收件服务器，再建立连接；
- 重试: 对方暂不可达时先保留队列稍后再投，不保证即时到达。

SMTP 的逐跳命令、应答与队列见 [RFC 5321](https://www.rfc-editor.org/rfc/rfc5321.html)。中继成功只表示交给下一跳，不能凭已发出断言对方已阅读。

## 邮件只能用 7 位 ASCII 吗？

- 基线: 未扩展 SMTP 只保证传 7 位 ASCII 内容；
- 正文: 两端协商 8BITMIME 后可承载 8 位正文；
- 国际化: 协商 SMTPUTF8 后可承载国际化地址与首部。

8BITMIME 见 [RFC 6152](https://www.rfc-editor.org/rfc/rfc6152.html)，SMTPUTF8 见 [RFC 6531](https://www.rfc-editor.org/rfc/rfc6531.html)。能否发送取决于双方是否宣告并协商扩展，不能只见一端支持就假定全链路可用。

## IMAP 与 POP3 等访问协议怎么选？

- POP3: 通常把邮件下载到本地并删除服务器副本，适合单设备离线读；
- IMAP: 邮件与文件夹状态保留在服务器，多客户端可同步已读标记等；
- HTTPS 网页邮箱: 浏览器经加密 HTTP 访问邮箱，不是 SMTP 的中继方式。

POP3 定位简单取件，不擅长服务器端多文件夹管理；IMAP 把邮箱状态留在服务器并支持多端同步，细节按双方支持的能力协商。

## 现代邮件为什么强调传输加密？

- 风险: 明文提交与访问会暴露正文、凭据与元数据；
- 建议: 邮件提交与访问应使用 TLS 保护相邻会话；
- 边界: 逐跳 TLS 不是端到端加密，只覆盖相邻服务器或用户到服务器。

[RFC 8314](https://www.rfc-editor.org/rfc/rfc8314.html) 推荐以 TLS 取代提交与访问的长期明文传输；端到端正文保密需额外机制，不能把 SMTP over TLS 等同于端到端加密。
