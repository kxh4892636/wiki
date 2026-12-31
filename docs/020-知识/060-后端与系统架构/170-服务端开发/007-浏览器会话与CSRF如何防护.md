---
id: f1eb253e-e772-4477-b8af-5bb30eafab9c
anki: true
---

# 服务端的会话存储与 CSRF token 应怎样设计？

## 常见问题

- 有状态会话把哪些状态放在哪里？
- 会话 Cookie 与标识怎么设才不容易被冒用？
- CSRF token 怎么绑定，选每会话还是每请求？

CSRF 的攻击原理、SameSite 与来源校验机制归[CSRF 为什么能冒用登录状态](../160-应用安全/004-CSRF为什么能冒用登录状态怎么防.md)。本篇只从服务端设计会话存储、Cookie 属性和 token 校验粒度。

## 有状态会话把状态放在哪里？

- 客户端 Cookie 只存随机标识，不放权限或业务状态
- 服务端保存主体、权限与过期；多实例须共享会话存储
- 登出删除服务端会话并换新标识，只清 Cookie 不够

这样做的价值是服务端能主动撤销与改权；代价是每次请求多一次会话存储读取，并要考虑存储故障时拒绝还是降级。

## 会话 Cookie 与标识怎么设置？

- 属性: `HttpOnly`、`Secure`、合适的 `SameSite` 与 `Path`
- `__Host-` 前缀须 Secure、Path=/ 且无 Domain
- 随机性: 用密码学安全随机数，不用递增 ID 或时间戳

属性与前缀约定见 [OWASP 会话管理指南](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)。

## CSRF token 在服务端怎样绑定会话？

```mermaid
sequenceDiagram
  participant B as 浏览器
  participant S as 服务端
  B->>S: 登录后获得绑定当前会话的 CSRF token
  B->>S: 写请求带 Cookie 与 token
  S->>S: 核对 token 对应当前会话与操作来源
  S-->>B: 通过才执行写操作
```

- 读图：写请求同时带 Cookie 与令牌，服务端核对后才执行。
- 有状态服务把随机令牌绑定会话，写请求由服务端校验
- 无状态 API 用双提交（Double Submit Cookie），服务端不存会话状态
  - 双提交: 额外把同一令牌放进请求头或请求体，服务端比对两值
  - 收益: 跨站攻击者读不到 Cookie、加不了自定义头，造不出匹配请求；服务端不存令牌

OWASP 对同步令牌、双提交与 API 场景的取舍见 [CSRF 防护指南](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)。

## token 粒度选每会话还是每请求？

- 每会话: 简单稳定，令牌泄露后可在该会话内重放
- 每请求: 更难重放，但多标签页与刷新需额外协调
- 不必一次性: 关键是不可预测、绑定会话并在服务端校验
- 令牌不放 URL 或日志，放表单隐藏字段或自定义请求头

