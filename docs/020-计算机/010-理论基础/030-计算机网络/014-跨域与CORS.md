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

## 概念索引

- 源: 协议 + 主机 + 端口，三者任一不同即跨域;
- 同源策略: 浏览器隔离不同源文档与脚本读写的安全边界;
- CORS: 跨域资源共享，由服务端通过响应头声明放行规则;
- 预检请求: 非简单请求前浏览器自动发送的 `OPTIONS` 询问请求;
- 凭证: Cookie、HTTP 认证等身份信息，跨源默认不携带;
- JSONP: 利用 `script` 标签不受同源限制的特性实现跨源 GET;
- 代理转发: 由同源服务器代发请求，绕开浏览器跨源限制;

## 同源如何判定？

| 页面地址 | 目标地址 | 同源 | 原因 |
| --- | --- | --- | --- |
| `https://a.com/x` | `https://a.com/y` | 是 | 协议、主机、端口全相同，路径不影响 |
| `https://a.com` | `http://a.com` | 否 | 协议不同 |
| `https://a.com` | `https://a.com:8443` | 否 | 端口不同 |
| `https://a.com` | `https://api.a.com` | 否 | 主机不同，不同子域也算跨域 |

- 默认端口: 省略端口时按协议补默认值（HTTP 80、HTTPS 443）参与比对;
- 跨域触发时机: 页面脚本通过 `fetch` / `XHR` 请求不同源接口、或访问不同源 iframe/存储时即触发跨域限制;
- 判定边界: 同源只看协议、主机与端口，与解析出的 IP 是否相同无关;

## 同源策略限制了什么？

- 读存储与 DOM: 禁止脚本读取非同源页面的 DOM、`cookie`、`localStorage` 与 `IndexedDB`;
- 读跨源响应: `fetch` 与 `XHR` 发出跨源请求后，若目标服务端未声明放行，浏览器会拦截响应不交给 JS;
- 嵌入隔离: 父页面与非同源 `iframe` 无法直接互相读写文档对象;
- 不限制嵌入加载: `script`、`img`、`link` 等标签可加载跨源资源，但脚本不能直接读像素或源码;
- 安全目的: 防止恶意站点借用户已登录的身份偷读银行、邮箱等其他站点数据;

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

- 简单请求: 同时满足「方法为 `GET`/`HEAD`/`POST`」「无自定义请求头」「`Content-Type` 限于 `text/plain`、`multipart/form-data`、`application/x-www-form-urlencoded`」，直接发出主请求;
- 非简单请求: 如使用 `PUT`/`DELETE`、`application/json` 或带 `Authorization` 头，浏览器先发 `OPTIONS` 预检，通过后才发主请求;
- 执行主体: 放行校验由浏览器强制执行，服务端仅通过响应头声明策略;

## CORS 的基本设置有哪些？

| 响应头 | 作用 |
| --- | --- |
| `Access-Control-Allow-Origin` | 允许访问的源，具体源或通配符 `*` |
| `Access-Control-Allow-Methods` | 预检响应中允许的 HTTP 方法列表 |
| `Access-Control-Allow-Headers` | 预检响应中允许的自定义请求头 |
| `Access-Control-Expose-Headers` | 允许前端 JS 读取的非默认响应头 |
| `Access-Control-Max-Age` | 预检结果缓存秒数，减少重复 `OPTIONS` |
| `Access-Control-Allow-Credentials` | 设为 `true` 时允许跨源携带 Cookie 等凭证 |

- 响应头暴露: JS 默认只能读 `Cache-Control`、`Content-Type` 等少数基本响应头，其余需靠 `Expose-Headers` 显式放开;
- 凭证互斥规则: 允许携带凭证（前端设 `credentials: 'include'`）时，`Allow-Origin` 不能写 `*`，必须回写具体源并加 `Vary: Origin`;
- 预检兜底: 服务端需正确处理 `OPTIONS` 返回 204/200，且 4xx/5xx 错误响应也要带 CORS 头，否则前端只能看到跨域报错;

```js
// 动态白名单放行并通知缓存按 Origin 区分
res.setHeader("Access-Control-Allow-Origin", "https://app.example.com");
res.setHeader("Vary", "Origin");
```

## JSONP 的原理是什么？

```html
<script src="https://api.example.com/user?id=1&callback=handleUser"></script>
```

```js
function handleUser(data) {
  console.log(data.name);
}
// 服务端返回: handleUser({"name":"alice"})
```

- 核心原理: 利用 `script` 标签不受同源策略限制的特点，由服务端把 JSON 数据包进约定好的回调函数调用中返回并执行;
- 通信前提: 前后端需约定回调参数名（如 `callback`），前端提前在全局挂载同名函数接收数据;
- 主要局限: 仅支持 `GET` 请求、无法设置自定义请求头、拿不到 HTTP 状态码、错误处理弱且存在 XSS 注入风险;

## 还有哪些跨域方案？

| 方案 | 做法 | 适用场景 |
| --- | --- | --- |
| 开发代理 | 本地 dev server（如 Vite/Webpack）转发接口 | 本地开发联调 |
| 反向代理 | Nginx/网关将前后端挂在同一域名不同路径下 | 生产统一域名部署 |
| `postMessage` | 跨源窗口/iframe 间显式发送并校验 `event.origin` | iframe 或多窗口通信 |
| WebSocket | 协议本身不受同源策略限制，由服务端校验 `Origin` | 实时双向通信 |
| CORS | 目标服务端按规范声明响应头放行 | 正规跨源 API 调用 |

- 绕行与放行: 代理与 JSONP 是绕过浏览器同源检查，CORS 是在同源策略框架内由服务端显式放行;
- 作用范围: 同源策略仅是浏览器安全机制，服务端调用服务端不存在跨域问题;
