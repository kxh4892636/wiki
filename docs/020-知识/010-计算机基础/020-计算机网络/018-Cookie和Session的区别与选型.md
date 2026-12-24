---
id: e5e7d80c-98dd-4dd8-b62a-df7c9a5d8279
anki: true
---

# Cookie 和 Session 有什么区别，现代系统怎样管理会话状态？

## 常见问题

- Cookie和Session的区别？

Cookie 是 HTTP 的客户端状态载体，Cookie 协议见 RFC 6265（2011）；Session 是服务端会话抽象，令牌格式参考 [RFC 7519（2015）](https://www.rfc-editor.org/rfc/rfc7519.html)。属性与安全建议参考 [MDN Cookie 文档](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies) 和 [OWASP 会话管理清单](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)（2026-12-23 查阅）。

## Cookie 和 Session 是同一层的东西吗？

- 下发: 服务器用 `Set-Cookie` 让浏览器保存键值;
- 回传: 后续匹配请求自动带 Cookie 头，用来承载状态; [RFC6265](https://www.rfc-editor.org/rfc/rfc6265.html)
- Session: 服务端维护的会话状态，ID 常放 Cookie;
- 比较: 比的是“Cookie 加服务端状态”与“Cookie 加令牌”;

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant S as Web 服务器
    participant T as 会话存储
    B->>S: 提交登录凭据
    S->>T: 创建会话并保存用户状态
    S-->>B: Set-Cookie 下发随机 ID
    Note over B: HttpOnly Secure SameSite 按需设置
    B->>S: 后续请求自动带 Cookie ID
    S->>T: 用 ID 查会话并校验有效性
    T-->>S: 返回会话状态
    S-->>B: 返回该用户的响应
```

读图：浏览器只拿随机 ID 作凭据，登录状态留在会话存储；注销时让记录失效，旧 ID 即使被复制也查不回有效状态。

## 为什么 Session ID 必须当凭据保护？

- 风险: 偷到有效 Session ID 就能冒充；存服务端不等于安全;
- 生成: 随机且不可预测；登录或提权时轮换并废止旧会话;
- 注销: 删浏览器 Cookie 不够，还须让服务端会话失效;

## Cookie 的安全属性各防什么？

- `HttpOnly`: 脚本读不到，请求仍自动带，挡不住 XSS;
- `Secure`: 只经 HTTPS 发送，防窃听但不防失陷终端;
- `SameSite`: 限制跨站携带，辅助防 CSRF，不替代令牌;
- `Domain`/`Path`: 只决定发送范围，不是安全隔离;
- 携带: Cookie 会随匹配请求自动发送，不是按需取用;

## Session 数据放哪里，代价是什么？

- 本机: 访问快；进程重启或换实例可能丢会话，需要粘性;
- 共享: Redis/数据库便于共享撤销，但有延迟与故障风险;
- 权衡: 粘性怕单机故障；集中存储要防瓶颈、单点与过期清理;

## JWT 能完全取代 Session 吗？

- JWT: 可签名或加密；普通签名令牌的内容可读，只保证完整性;
- 取舍: 验签省查询，但到期前难撤销，常配短期令牌或状态表;
- 选择: 要即时踢下线用服务端会话；短期跨服务验签可用令牌;

例：管理员角色被写进签名 JWT，服务端验签即可读取；但管理员刚撤销其权限时，旧令牌在到期前仍可能被当作旧角色的有效凭据。要立即生效，需版本号、黑名单或查会话状态。
