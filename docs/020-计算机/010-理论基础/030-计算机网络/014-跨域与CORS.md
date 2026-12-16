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

- 三要素: 协议、主机、端口全相同才同源，路径不参与;
- 默认端口: 省略时按协议补 80 或 443 再比较;
- 子域与 IP: 主机名不同即跨域，解析到同一服务器也一样;
- 触发: `fetch`/`XHR` 请求不同源接口，或访问不同源 iframe;

## 同源策略限制了什么？

- 读存储: 禁止读非同源页面的 DOM、Cookie 与 `localStorage`;
- 跨源响应: 请求能发出，但服务端未放行时浏览器拦截响应;
- 嵌入隔离: 父页面与非同源 iframe 不能互读文档;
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

- 简单请求: `GET`/`HEAD`/`POST` 且无自定义头、表单类型正文;
- 行为: 直接发主请求，不经 `OPTIONS` 预检;
- 非简单请求: `PUT`/`DELETE`、JSON 或 `Authorization` 头先预检;
- 执行: 校验由浏览器强制，服务端只声明响应头;
- 排障: 预检失败看 `OPTIONS` 状态码与 `Allow-*` 头;
- 错误响应: 4xx/5xx 漏加 CORS 头也会报跨域错;

## CORS 的基本设置有哪些？

- 放行源: `Access-Control-Allow-Origin` 写具体源或 `*`;
- 预检头: 声明允许的方法与自定义头，并可用 `Max-Age` 缓存;
- 凭证: 带 `credentials: 'include'` 时不能写 `*`，需回写具体源;
- 缓存串源: 回写具体源时加 `Vary: Origin`，防代理缓存串源;
- 暴露头: JS 默认只读少数头，其余用 `Expose-Headers` 放开;
- 易错: `OPTIONS` 返回 204/200，错误响应也要带 CORS 头;

## JSONP 的原理是什么？

- 原理: `script` 不受同源限制，服务端返回回调调用，加载即执行;
- 前提: 约定回调参数名，前端先挂好同名全局函数;
- 局限: 只支持 `GET`、不能设头、拿不到状态码、易 XSS;
- 现状: 已被 CORS 取代，只在兼容极老环境时出现;

## 还有哪些跨域方案？

- 代理: dev server 或 Nginx 转发，让前后端对浏览器同源;
- `postMessage`: 跨源窗口显式通信，接收方校验 `event.origin`;
- WebSocket: 不受同源策略限制，由服务端校验 `Origin` 防跨站;
- 区分: CORS 是显式放行，JSONP 与代理是绕过浏览器检查;
- 范围: 同源策略只约束浏览器，服务端互调不存在跨域;