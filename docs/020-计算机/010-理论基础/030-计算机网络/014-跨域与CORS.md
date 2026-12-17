---
id: 56df66a7-0bf8-4620-93a5-55d53e748b23
anki: true
---

# 什么是跨域，CORS 与 JSONP 各怎么解决？

## 常见问题

- 什么是跨域，什么情况下会发生跨域请求？
- 什么是同源策略？
- 简述 CORS 的用途以及基本设置
- 简述 jsonp 的工作原理
- 除了 CORS 和 JSONP，还有哪些常见跨域方案？

## 同源如何判定？

- 三要素: 协议、主机、端口全相同才同源，路径不参与，省略端口按协议补 80 或 443;
- 子域与 IP: 主机名不同即跨域，解析到同一服务器也一样;
- 触发范围: `fetch`/`XHR` 请求不同源接口，或访问不同源 iframe 都受约束;

## 同源策略限制了什么？

- 读存储: 禁止读非同源页面的 DOM、Cookie 与 `localStorage`;
- 跨源响应: 请求能发出，但服务端未放行时浏览器拦截响应;
- 不限制加载: `script`、`img` 等可跨源加载，但读不到内容;
- 目的: 防恶意站点借用户登录态偷读其他站点数据;

## CORS 的两种请求怎么走？

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant S as 服务端
    B->>S: OPTIONS 预检（Origin + 请求方法 + 自定义头）
    S->>B: 返回允许的源、方法、头与缓存时间
    B->>S: 主请求（携带 Origin）
    S->>B: 响应 + Access-Control-Allow-Origin
    B->>B: 校验通过才把响应交给 JS
```

- 简单请求: `GET`/`HEAD`/`POST` 且无自定义头、表单类型正文，直接发主请求;
- 非简单请求: `PUT`/`DELETE`、JSON 或 `Authorization` 头先发 `OPTIONS` 预检;
- 执行与用途: 服务端用响应头显式声明放行范围，校验由浏览器强制;
- 排障: 预检失败看 `OPTIONS` 状态码与 `Allow-*` 头，4xx/5xx 漏加 CORS 头也会报跨域错;

## CORS 配置有哪些边界与风险？

- 放行源: `Access-Control-Allow-Origin` 写具体源或 `*`，带凭证时不能写 `*`，需回写具体源;
- 缓存串源: 回写具体源时加 `Vary: Origin`，防代理缓存串源;
- 暴露头: JS 默认只读少数响应头，其余用 `Expose-Headers` 放开;
- 预检缓存: `Max-Age` 设太长会让改配置迟迟不生效，`OPTIONS` 也要返回可读的成功响应;

## 跨域方案怎么选？

- JSONP: 借 `script` 不受同源限制，服务端返回回调调用；只支持 `GET`、拿不到状态码且易 XSS，已被 CORS 取代;
- 代理: dev server 或 Nginx 转发，让前后端对浏览器同源，适合开发联调;
- `postMessage`: 跨源窗口显式通信，接收方必须校验 `event.origin`;
- WebSocket: 不受同源策略限制，由服务端校验 `Origin` 防跨站;
- 取舍: CORS 是浏览器强制校验后显式放行，JSONP 与代理靠绕过同源检查；同源策略只约束浏览器，服务端互调不存在跨域;
