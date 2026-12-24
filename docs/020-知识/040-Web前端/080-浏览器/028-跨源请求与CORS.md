---
id: c225cae6-8b61-4641-9449-cfd7c73f1048
anki: true
---


# 跨源请求为什么要预检，CORS 怎样放行？

## 常见问题

- 什么算跨源，为什么浏览器要拦截？
- 简单请求与预检请求差在哪？
- 带凭证的 CORS 为什么要额外响应头？

同源策略限制一个源的脚本读取另一个源的资源，CORS 则让服务端用响应头声明允许哪些源访问。浏览器负责执行校验，服务端负责授权。

## 什么算跨源，CORS 解决什么？

- 源: 协议、主机、端口三元组，任一不同就跨源，路径不参与;
- 同源策略: 脚本不能读取别的源的数据、DOM 或存储，但不是禁止向别处发请求;
- CORS: 服务端授权后浏览器才把跨源响应交给脚本，不替代服务端鉴权;

见 [MDN CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)。子域名不同、https 与 http 不同、端口不同都算跨源；CORS 防的是恶意站点借用户浏览器读数据，不是替代服务端鉴权。

## 简单请求与预检请求怎么分？

| 项目 | 安全清单内，可直接发送 |
| --- | --- |
| 方法 | GET、HEAD、POST |
| 常用头 | Accept、Accept-Language、Content-Language |
| Content-Type | 仅限表单编码、multipart/form-data、text/plain |
| 其它方法、自定义头或 JSON 类型 | 先发 OPTIONS 预检 |

- 例子: PUT、自定义 API-Key 头或 JSON 类型都会触发预检;
- 边界: 可直接发出不保证脚本可读，响应仍要允许源;

见 [MDN CORS 简单请求](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)。简单请求是旧术语，现行 Fetch 规范按 CORS 安全方法和安全头判定。

例：页面用 GET 带自定义头 X-Token 请求 API。GET 本身安全，但自定义头不在清单内，浏览器先发 OPTIONS；若预检响应没有把 X-Token 列进 Allow-Headers，真正的 GET 不会发出，前端只看到网络错误。

## 简单请求与预检的流程怎样走？

```mermaid
sequenceDiagram
    participant JS as 页面脚本
    participant B as 浏览器
    participant S as 目标服务端
    JS->>B: 发起跨源请求
    alt 简单请求
        B->>S: 请求 + Origin
        S-->>B: 响应 + ACAO
        B-->>JS: 校验通过才交付
    else 需要预检
        B->>S: OPTIONS 预检
        S-->>B: 允许的方法与头
        B->>S: 真正的请求
        S-->>B: 响应 + ACAO
        B-->>JS: 再校验后交付
    end
```

读图要点：预检由浏览器自动发起，脚本看不到中间过程；预检通过后主响应仍要通过允许源校验。

## 预检与主响应各带哪些头？

| 报文 | 关键头 | 作用 |
| --- | --- | --- |
| 预检请求 | Origin、Access-Control-Request-Method、Access-Control-Request-Headers | 说明想用的源、方法与头 |
| 预检响应 | Access-Control-Allow-Origin、Allow-Methods、Allow-Headers | 列出放行范围 |
| 预检缓存 | Access-Control-Max-Age | 让预检结果在秒数内复用，浏览器有上限 |
| 主响应 | Access-Control-Allow-Origin | 脚本可读响应的最终许可 |

- 主响应仍要允许源，否则照样报 CORS 错误;
- 错误响应也必须有允许头，否则脚本只看到网络错误;

见 [MDN CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)。Allow-Methods 与 Allow-Headers 列出被请求的方法和头，而不是自动全部放行。

## 带凭证的请求为什么更严格？

- 默认: 跨源不带 Cookie 和认证信息;
- 开启: 客户端显式要求携带凭证;
- 服务端: 要允许凭证，并写明具体源;

见 [MDN Request.credentials](https://developer.mozilla.org/en-US/docs/Web/API/Request/credentials)与 [CORS 凭证](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)。客户端用 credentials 设为 include，XHR 设 withCredentials；服务端要回 Access-Control-Allow-Credentials 为 true，Access-Control-Allow-Origin 必须写明确源，且 Allow-Headers、Allow-Methods、Expose-Headers 也不能用星号。

## 哪些响应头脚本能读？

- 默认白名单: 只有少数标准缓存与内容头可读;
- 扩展: 服务端可显式开放更多可读响应头;
- 边界: 读不到额外头不代表请求失败;

白名单包括 Cache-Control、Content-Language、Content-Length、Content-Type、Expires、Last-Modified、Pragma 等，其余要用 Access-Control-Expose-Headers 列出，见 [MDN CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)。

## no-cors 与不透明响应是什么？

- 语义: no-cors 只允许安全方法和有限请求头;
- 结果: 响应不透明，状态、头和正文都读不到;
- 用途: 加载资源可以，不能绕过 CORS 取数据;

见 [MDN Request.mode](https://developer.mozilla.org/en-US/docs/Web/API/Request/mode)与 [Response.type](https://developer.mozilla.org/en-US/docs/Web/API/Response/type)。不透明响应的 status 为 0，读不到数据是设计使然。

## 拿不到对方 CORS 响应时还有什么办法？

- JSONP: 借 script 标签取数据，只支持 GET，响应被当脚本执行，有注入风险，不再推荐;
- 同源后端代理: 浏览器请求自己的后端，由后端转调第三方再返回，适合对方不能改 CORS 的场景;
- postMessage: 跨源窗口或 iframe 间传递消息，接收方必须校验来源，不能用来读取任意跨源响应;

JSONP 的响应进入脚本执行环境而不是普通数据，敏感接口不应依赖它；代理能绕过浏览器读取限制，但不等于绕过访问控制，仍需鉴权、限制目标并防止被滥用。同源策略也不约束服务端之间的 HTTP 调用。

## CORS 报错怎样排查？

- 看预检: 是否有 OPTIONS，允许的方法和头齐不齐;
- 对条件: 核对源、凭证、自定义头与要读的头;
- 常见坑: 错误响应缺允许头，也会报网络错误;
- 定位: 通常改服务端响应头，不要靠绕过 CORS;

