---
id: d098467d-b8fa-4526-88e1-a455a263d6d2
anki: true
---

# Cookie、Session 与 JWT 如何让 HTTP 记住用户？

## 常见问题

- Cookie 和 Session 的关系和区别是什么？
- 简述 JWT 的原理和校验机制
- HTTP 是无状态的吗？需要保持状态的场景应该怎么做？
- Session 与 JWT 两种认证方案有什么区别？

## 概念索引

- 无状态: 每个请求自带全部信息, 服务端不记上下文;
- Cookie: 浏览器按域保存并自动回传的键值对;
- Session: 服务端保存的会话数据, 用 Session ID 索引;
- Session ID: 只用来查会话的随机串;
- JWT: 把声明与签名打包成自包含的 token;
- 签名: 用密钥保证 token 未被改动;
- 无状态 token: 服务端不存会话, 只验签, 代价是不可撤销;

## HTTP 到底是不是无状态的？

- 协议层: 是, 每条请求独立, 连接也不要求复用;
- 现实层: 登录、购物车、多步表单都需要关联前后请求;
- 做法: 把状态放进 Cookie、Session 或 token, 每次请求带上;
- 边界: 状态不是协议给的, 是应用在协议上搭出来的;

## Cookie 是怎么工作的？

```http
HTTP/1.1 200 OK
Set-Cookie: sid=abc123; Path=/; HttpOnly; Secure; SameSite=Lax
```

- 下发: 服务端用 `Set-Cookie` 写, 浏览器按域与路径保存;
- 回传: 之后同站请求自动带 `Cookie: sid=abc123`;
- 容量: 单条约 4 KB, 每个域数量有限;
- 跨域: 默认不带, 要客户端与 CORS 双方配合;

| 属性 | 作用 |
| --- | --- |
| `Domain` / `Path` | 限定回传范围 |
| `Expires` / `Max-Age` | 过期时间, 缺省是会话级 |
| `Secure` | 只在 HTTPS 上发送 |
| `HttpOnly` | 脚本读不到, 挡 XSS 窃取 |
| `SameSite` | 限制跨站携带, 挡 CSRF |

## Session 方案及与 Cookie 的关系与区别是什么？

- 协作流程: 登录成功 → 服务端建会话并存内存或 Redis → 用 `Set-Cookie` 下发 Session ID → 后续请求自动带回 ID 查会话;
- 两者关系: Cookie 是客户端传递凭证的载体，Session 是服务端保存的用户状态数据，二者通常配合使用（禁用 Cookie 时也可通过 URL 或请求头传 ID）;
- 优缺点: 服务端完全掌控会话，可随时踢下线；但多机部署需要 Redis 等集中存储或粘性会话;

| 维度 | Cookie | Session |
| --- | --- | --- |
| 存储位置 | 客户端浏览器 | 服务端（内存、Redis、数据库） |
| 安全性 | 暴露在客户端，易被查看篡改，需签加密与 `HttpOnly` | 数据留在服务端，客户端仅持无意义 ID |
| 容量限制 | 单条约 4KB，单域条数受限 | 仅受服务端内存与存储容量限制 |
| 服务端开销 | 无存储开销，但每次请求都随首部上行消耗带宽 | 并发用户多时占用服务端内存与 Redis 压力 |

## JWT 的结构与校验是怎样的？

```text
header.payload.signature
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1c2VyXzEifQ.4pcPyMD09olPSyXnrXCjTw
```

- header: 声明签名算法与令牌类型，经 base64url 编码;
- payload: 存放用户标识与标准声明（`sub`、`exp`、`iss`、`aud`），仅编码不加密，切勿放密码等敏感明文;
- signature: 对 `header.payload` 用服务端密钥（HMAC）或私钥（RSA/ECDSA）签名防篡改;
- 校验流程: 按点拆三段 → 服务端按预设白名单算法验签（防 `alg: none` 或算法混淆）→ 核对 `exp`、`nbf`、`iss`、`aud`;
- 校验结果: 验签通过即可信任声明，无需查询服务端会话存储;

## Session 与 JWT 怎么选？

| 项 | Session | JWT |
| --- | --- | --- |
| 状态位置 | 服务端有状态 | 客户端自包含、服务端无状态 |
| 主动撤销 | 删服务端会话立即失效 | 默认难撤销，需短过期 + Refresh Token 或黑名单 |
| 横向扩展 | 多机需共享 Redis 等存储 | 只要共享验签密钥/公钥，天然易扩展与跨服务 |
| 传输体积 | 仅传短 Session ID | 声明越多令牌越长，每次请求都携带 |
| 典型风险 | 会话固定、ID 泄露 | 载荷明文可读、算法混淆、存 `localStorage` 怕 XSS |

- 选型建议: 传统单域强管控登录（需随时踢人）首选 Session；微服务跨服务鉴权、单点登录与移动 API 常用短期 JWT 配 `HttpOnly` Cookie 或刷新令牌;
