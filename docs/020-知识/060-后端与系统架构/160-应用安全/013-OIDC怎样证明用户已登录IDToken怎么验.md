---
id: be4edf98-6875-484c-a882-a736aed7d5e0
anki: true
slug: /知识/应用安全/be4edf98-6875-484c-a882-a736aed7d5e0
---

# OIDC 怎样证明用户已登录，ID Token 该怎么验？

## 常见问题

- OIDC 怎样在授权之上表达用户身份？
- ID Token 与 Access Token 怎么区分？
- 授权与认证在设计中如何分开？
- 为什么拿到 Access Token 不等于完成用户登录？
- UserInfo 和 introspection 是一回事吗？

## 知识点清单

- OIDC: 在 OAuth 上加身份层，签发可验证的登录身份;
- OP 与 RP: 身份提供方认证用户，依赖方验证后建会话;
- ID Token: JWT 形式的身份声明，给客户端验证登录;
- Access Token: 给资源服务器的授权凭据，不等于登录证明;
- UserInfo: 用访问令牌按权限获取用户资料.

网页来源查阅于 2026-12-23；OIDC 规范与 NIST 为现行依据。

## OIDC 在 OAuth 上加了什么？

- OAuth: 解决能否访问资源，本身不告诉客户端用户是谁;
- OIDC: 增加身份令牌与 UserInfo，让客户端能验证登录;
- 关系: OIDC 复用 OAuth 授权，但身份语义由自己规范定义.

规范见 [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) 与 [NIST SP 800-63C-4](https://pages.nist.gov/800-63-4/sp800-63c.html)（2025-08）。

## OP、RP 和 ID Token 各是什么角色？

- OP: 认证用户并签发身份断言的 OpenID Provider;
- RP: 依赖 OP 结果的应用，负责验证断言并建会话;
- 受众: 身份令牌的受众是发起登录的客户端，不是资源服务.

## ID Token 里有什么？

- 核心: 签发者、主体、受众、过期与签发时间等声明;
- 可选: `nonce` 对应请求，`auth_time` 等给出认证上下文;
- 注意: 声明只是可读 JSON，可信与否看签名和校验.

## 为什么收到 JWT 不代表登录成功？

- 签名: 用受信任 OP 的公钥验签，别信令牌自带的密钥;
- 声明: 核对签发者、受众包含自己、未过期、nonce 与请求一致;
- 结论: 全部通过后，才把主体 `sub` 当作已认证用户.

校验要求见 [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) 与 [RFC 8725](https://www.rfc-editor.org/rfc/rfc8725.html)（2020-02）。

```mermaid
flowchart TD
    A[收到 ID Token] --> B{签名有效且算法受信任?}
    B -->|否| X[拒绝 不建立会话]
    B -->|是| C{iss 可信且 aud 含本客户端?}
    C -->|否| X
    C -->|是| D{exp 未过期且 nonce 匹配?}
    D -->|否| X
    D -->|是| E[接受 sub 为本次登录用户]
```

读图要点：签名只是第一关，签发者、受众、有效期和请求绑定都要过，任一失败都不能登录。

## ID Token 与 Access Token 怎么区分？

- 用途: 身份令牌向客户端证明登录，访问令牌用于调用资源;
- 受众: 前者给客户端，后者给资源服务器，两者不能互换;
- 风险: 互用或受众混淆，会把一种凭证拿到错误场景.

```text
ID Token 声明: aud=web-app
mobile-app 收到同一令牌: 受众不含自己 → 拒绝登录
Access Token 声明: aud=orders-api，拿它当 web-app 登录凭据 → 用途不符
```

## 授权与认证在设计中如何分开？

- 认证: OIDC 回答谁已登录并签发身份声明;
- 授权: OAuth scope 与资源服务器策略决定能做什么;
- 边界: scope 只是范围，资源服务器仍要做对象级业务授权.

认证与授权区别见 [NIST SP 800-63C-4](https://pages.nist.gov/800-63-4/sp800-63c.html)（2025-08）与 [OWASP 授权速查表](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)。

## nonce、state 与 PKCE 各管什么？

- state: 把授权响应与发起的会话对应，缓解请求伪造;
- `nonce` 是客户端为本次登录生成并保存的一次性随机值。若请求带了它，身份提供方须把原值写入 ID Token。
- 客户端核对 `nonce`，缺失或不符就拒绝登录，用过即作废。即使上次的令牌签名有效且未过期，也不能用它完成这次登录。
- PKCE: 保护授权码兑换，不能替代令牌的签名与声明校验.

## 令牌有效期有统一标准吗？

- exp: 身份令牌有效期由过期声明决定，由签发方设定;
- 误读: 规范没有统一的一小时，别硬编码令牌时长;
- 实践: 访问令牌宜短期，刷新令牌靠轮换或发送方约束.

## UserInfo 怎样用？

- 调用: 用访问令牌按授权范围请求用户资料接口;
- 核对: 返回主体应和身份令牌中的 `sub` 一致;
- 边界: 资料不必全塞进令牌，减少敏感声明暴露在客户端和日志.

有效期与 UserInfo 见 [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)；刷新令牌要求见 [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700.html)（2025-01）。

## UserInfo 和 introspection 是一回事吗？

- UserInfo: 用访问令牌按范围获取用户资料，返回用户声明;
- introspection: 资源服务向授权服务器查询令牌是否有效及范围、受众、过期时间;
- 区别: 前者取用户资料，后者校验令牌状态，不能互相替代;
- 边界: UserInfo 返回正常不等于令牌经过 introspection，也不等于令牌是 JWT.
