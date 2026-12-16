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

## HTTP 到底是不是无状态的？

- 协议层: 每条请求独立，连接不要求复用;
- 现实层: 登录、购物车、多步表单需关联前后请求;
- 做法: 状态放 Cookie、Session 或 token，请求时带上;
- 边界: 状态是应用在协议上搭建的，协议本身不提供;

## Cookie 是怎么工作的？

- 下发: 服务端 `Set-Cookie` 写入;
- 回传: 同源请求自动带 `Cookie`，跨站默认不带，需 CORS 配合;
- 范围: 单条约 4KB，作用域由 `Domain`、`Path` 决定;
- 属性: `HttpOnly` 防脚本，`Secure` 只走 HTTPS;
- 其余: `SameSite` 限跨站，`Max-Age`/`Expires` 控过期;
- 风险: XSS 可窃取、CSRF 可利用，属性与 HTTPS 是首要防线;

## Session 方案及与 Cookie 的关系与区别是什么？

- 关系: Cookie 传凭证，Session 存服务端状态，常配合使用;
- 流程: 登录后建会话并下发 Session ID，后续请求带回查询;
- 优点: 可随时踢下线或改权限，客户端只持无意义 ID;
- 代价: 多机需 Redis 或粘性会话，在线多时占内存;
- 安全: ID 随机不可预测，登录后更换防固定，泄露即登录态;

## JWT 的结构与校验是怎样的？

- 结构: 三段 `header.payload.signature`，header 声明算法与类型;
- payload: 放用户标识与 `sub`、`exp`、`iss`、`aud` 等声明，只编码不加密;
- 敏感边界: payload 明文可读，不能放密码等敏感数据;
- 签名: 对 `header.payload` 用密钥或私钥签名防篡改;
- 校验: 白名单验签防 `alg: none` 混淆，再核对 `exp`、`nbf`、`iss`、`aud`;
- 结果与代价: 通过即信声明、不查会话；但默认难撤销，过期前一直有效;

## Session 与 JWT 怎么选？

| 项 | Session | JWT |
| --- | --- | --- |
| 状态位置 | 服务端有状态 | 客户端自包含、服务端无状态 |
| 主动撤销 | 删服务端会话立即失效 | 默认难撤销，需短过期加 Refresh Token 或黑名单 |
| 横向扩展 | 多机需共享 Redis 等存储 | 只要共享验签密钥或公钥，易扩展与跨服务 |
| 传输体积 | 只传短 Session ID | 声明越多令牌越长，每次请求都携带 |
| 典型风险 | 会话固定、ID 泄露 | 载荷明文可读、算法混淆、存 localStorage 怕 XSS |

- 选型: 单域强管控登录选 Session，跨服务鉴权与移动 API 常用短期 JWT;
- 存放: JWT 放 `HttpOnly` Cookie 比 `localStorage` 更抗 XSS;
- 代价: 放 Cookie 仍要处理 CSRF，二者不可偏废;
- 搭配: 短命 access token 配可撤销 refresh token，关键状态留服务端;
- 不要做: 别用 JWT 存大量可变数据，它每次请求都上行;