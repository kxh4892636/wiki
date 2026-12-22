---
id: 9e10d149-bbcf-478f-8969-d4982f2f2fe0
anki: true
---

# CSRF 为什么能冒用登录状态，怎么防？

## 常见问题

- CSRF 的攻击原理是什么？
- 如何防御 CSRF？
- CSRF 与 XSS 有什么区别？
- 简述什么是 XSS 攻击以及 CSRF 攻击？

## 知识点清单

- CSRF: 借浏览器自动携带的凭证，冒用已登录用户发请求;
- 同源策略边界: 限制跨源读响应，不阻止跨站请求到达服务端;
- CSRF Token: 绑定会话的随机值，由请求显式提交并核对;
- SameSite: 控制 Cookie 跨站发送，只能缓解不能单独依赖;
- 区别: XSS 在站点执行脚本，CSRF 借身份伪造操作.

网页来源查阅于 2026-12-23；OWASP、MDN 为现行维护资料。

## CSRF 是怎么发生的？

- 前提: 用户已登录银行，浏览器存着会话 Cookie;
- 触发: 用户访问恶意页面，页面自动向银行站点发出请求;
- 结果: 浏览器自动带 Cookie，银行误以为是本人操作.

```mermaid
sequenceDiagram
    participant U as 用户浏览器
    participant A as 恶意页面
    participant B as 银行站点
    U->>B: 先前登录，保存 Cookie
    U->>A: 访问被诱导页面
    A-->>U: 页面自动发起对 B 的请求
    U->>B: 请求自动携带 B 的 Cookie
    B-->>U: 服务端执行操作并返回响应
```

读图要点：恶意页读不到响应，但请求已经以用户身份到达银行。

## 为什么读不到响应也能成功？

- 不需要读: CSRF 只要让服务端执行状态变更，不依赖响应内容;
- 能发出: 图像、表单等跨站请求会把 Cookie 一并带上;
- 边界: 读不到响应不代表没写入，改数据或转账都能完成.

## 为什么同源策略和 Cookie 都不够？

- 自动携带: Cookie 由浏览器按域名发送，脚本无须知道内容;
- 同源策略: 只限制跨源读取与 DOM 访问，不拦跨站写入;
- 默认 Lax: 可降低风险，但顶级导航等场景仍可能带 Cookie.

## CSRF Token 怎么绑定？

- 生成: 服务端生成不可预测的令牌，与会话或登录态绑定;
- 提交: 放进表单字段或自定义请求头，由请求显式携带;
- 核对: 服务端与会话中令牌比对，缺失或不符就拒绝;
- 边界: 不能只从 Cookie 读令牌，令牌也不要放进 URL.

依据见 [OWASP CSRF 预防](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)（2026-12-23 查阅）。

```text
跨站请求: 自动带会话 Cookie，但拿不到页面里的 CSRF Token
服务端核对: Token 缺失或不匹配 → 403，写操作不执行
同站表单: Cookie 与显式提交的 Token 都与会话匹配 → 放行
```

## SameSite 应该怎么设？

- Strict: 仅同站请求发送，防护强但外链跳转可能不带登录态;
- Lax: 跨站顶级安全导航可带，兼顾登录体验，会话常用;
- None: 允许跨站携带，必须同时设 Secure，别当默认选择.

属性行为见 [MDN Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)（2026-12-23 查阅）。

## 来源校验与 Fetch Metadata 怎么用？

- Origin/Referer: 对写请求核对是否来自本站或允许来源;
- Fetch Metadata: 用 `Sec-Fetch-Site` 等判断请求发起上下文;
- 边界: 请求头可能缺失或被代理改写，不能替代令牌.

## 敏感操作还要加什么？

- 重新认证: 改密码或转账时再验身份，必要时加人机校验;
- 事务授权: 高危动作由服务端核对意图，不只靠一次点击;
- 状态变更: 删除或支付别用 GET，防被图片链接触发.

## XSS 与 CSRF 有什么区别？

- XSS: 在目标站点执行脚本，滥用站点信任，可读页面并冒名请求;
- CSRF: 不执行脚本，只借自动凭证让服务端替用户执行操作;
- 能力: XSS 能读取 CSRF Token，所以 CSRF 令牌防不了 XSS.

对照可查 [OWASP XSS 预防](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) 与 [OWASP CSRF 预防](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)（2026-12-23 查阅）。
