---
id: 99404fcf-6679-48bd-9080-b2626847945e
anki: true
---

# 中间人攻击为什么能被 HTTPS 挡住，边界在哪？

## 常见问题

- 什么是中间人攻击？如何防止攻击？
- 中间人攻击如何实施？
- 如何防御中间人攻击？

## 知识点清单

- 中间人攻击: 攻击者夹在通信双方之间，窃听、篡改或冒充;
- TLS: 为传输加密、保完整性并认证服务端，是 HTTPS 的基础;
- 证书校验: 浏览器核对证书链、域名与有效期，确认对端;
- HSTS: 要求浏览器此后只用 HTTPS 访问该主机，防降级;
- 边界: HTTPS 只保传输，不保终端、落库数据或受信代理.

网页来源查阅于 2026-12-23；标准按 RFC 编号与发布年月标注。

## 中间人怎样插入通信？

- 前提: 能截获并转发流量，如恶意 Wi-Fi、劫持路由或 DNS;
- 手法: 分别假扮两端，窃听内容、篡改数据或诱导连接假站点;
- 判据: 未经认证加密的链路，任何中转点都可能是中间人.

## TLS 防住哪三件事？

- 机密性: 握手协商密钥后加密数据，链路上看不到明文;
- 完整性: 篡改过的记录无法通过校验，接收方能察觉;
- 身份认证: 服务端用证书证明身份，客户端认证可选.

依据见 [RFC 8446 / TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446.html)（2018-08）：服务端总被认证，客户端认证可选。

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant M as 链路中转
    participant S as 银行站点
    B->>M: 发起访问 bank.example
    M->>S: 转发请求
    S-->>M: 出示证书并完成握手
    M-->>B: 转交证书与握手消息
    B->>B: 校验证书链和域名
    B->>M: 发送 TLS 加密数据
    M->>S: 只能转发密文
    Note over M: 看不到明文，改包会被完整性校验发现
```

读图要点：中转者能转发密文，但没有受信任的 bank 证书就过不了浏览器校验；跳过告警或信任假根证书才会失守。

## 证书怎样让浏览器确认身份？

- 绑定: 证书把域名与公钥绑定，并由受信任证书机构签名;
- 校验: 浏览器核对签名链、域名与有效期，确认对端身份;
- 警告: 自签或过期证书会触发明显告警，用户不应继续访问.

```text
浏览器访问: https://bank.example
服务器出示证书: 仅签给 other.example
校验域名: 不匹配 → 浏览器告警，不能当作 bank 的加密连接
```

## 为什么 HTTPS 仍可能失守？

- 用户绕过: 忽略证书告警，或手动信任了伪造证书;
- 终端受控: 设备装了恶意根证书或代理，端点处仍可被解密;
- 首次访问: 从没加密入口进入，站点还没机会下发 HSTS.

## HSTS 怎样防止降级？

服务器通过 HTTPS 响应头 `Strict-Transport-Security` 下发策略，常见指令有 `max-age`、`includeSubDomains`、`preload`。

- 作用: 浏览器记住后，后续对主机的 HTTP 访问自动升级;
- 范围: `max-age` 定有效期，`includeSubDomains` 覆盖子域;
- 预载: `preload` 依赖浏览器预载列表，不属 RFC 标准;
- 边界: 首个 HTTPS 响应前不生效，预载列表由浏览器维护.

依据见 [RFC 6797 / HSTS](https://www.rfc-editor.org/rfc/rfc6797.html)（2012-11）与 [MDN Strict-Transport-Security](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Strict-Transport-Security)（2026-12-23 查阅）。

## HTTPS 不保护什么？

- 落库与备份: 存储、日志或备份是否加密，要另外设计;
- 业务授权: 加密只保传输，越权与输入可信仍靠应用校验;
- 端点与元数据: 终端被控防不了，域名与流量大小仍可能暴露.

## 部署时怎样减少中间人风险？

- 全程 HTTPS: 全站启用 HTTPS，重定向后再下发 HSTS;
- 证书管理: 妥善保管私钥，到期前续签，别用过期或自签证书;
- 用户侧: 更新浏览器，尊重证书告警，别装未知根证书或代理.

首次访问限制见 [MDN Strict-Transport-Security](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Strict-Transport-Security)（2026-12-23 查阅）。
