---
id: bd5a4705-3ba0-4093-a330-65039ac8bbd9
anki: true
---

# HTTP 有哪些方法，常见状态码各表示什么？

## 常见问题

- HTTP 的方法有哪些？
- 简述常见的 HTTP 状态码的含义（301，304，401，403）
- HTTP 中 GET 和 POST 区别
- HTTP 方法的安全性和幂等性有什么作用？

## 方法与语义

- 方法清单: GET、HEAD、OPTIONS、PUT、DELETE、PATCH、CONNECT、TRACE，语义查 [MDN 方法列表](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Methods) 与 [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110);
- 安全方法 (safe method): 不改变服务端状态，GET、HEAD、OPTIONS 安全;
- 幂等方法 (idempotent method): 重复执行与一次执行效果相同，GET、HEAD、PUT、DELETE 幂等，PATCH 不保证;
- 作用与边界: 安全决定能否缓存与预取，幂等决定能否自动重试，幂等只看最终状态不保证返回码相同;
- CONNECT: [CONNECT](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Methods/CONNECT) 让代理建双向隧道转发原始字节，HTTPS 正向代理靠它转发加密流量，代理看不到正文;

## GET 与 POST 的真实差异

- 差异来源: 来自语义与浏览器、代理约定，不是协议能力不同;
- 参数与正文: GET 参数放查询串，长度受浏览器与代理限制；POST 可带请求体，但不更安全，抓包一样能看见;
- 缓存与重试: GET 可被缓存、收藏与自动重试，POST 默认不行;
- 误区: 用 POST 做查询会丢掉缓存与幂等，出问题先看语义;
- 文档: 对比查 [GET](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Methods/GET) 与 [方法列表](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Methods);

## 状态码分段怎么看

- 分段: 首位数字表示类别，1xx 信息、2xx 成功、3xx 重定向、4xx 客户端错误、5xx 服务端错误;
- 排障: 先按首位定责任方，5xx 常见网关错误，再看状态码与响应头定位限流;
- 206 (Partial Content): 服务端按 Range 请求头返回资源的一部分，用于视频拖动与断点续传，详见 [MDN 206](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Status/206);
- 查阅: 200、201、204 等具体含义查 [MDN 状态码](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Status);

## 重定向怎么选

- [301/302](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Status/301): 301 永久重定向（Moved Permanently）可被缓存，302 临时重定向（Found）不更新索引；域名迁移用 301，临时跳转用 302;
- 排查: 跳转改了浏览器还走旧地址，先查 301 缓存;
- [307/308](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Status/307): 对应临时与永久重定向（Temporary / Permanent Redirect），明确保留原请求方法与请求体;
- 坑: 用 302 转发 POST 可能被改成 GET，排查请求体丢失先看这里，要保留方法用 307 或 308;
- [304](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Guides/Conditional_requests): 304 Not Modified，条件请求命中时只回首部复用本地副本，机制见 [浏览器缓存机制](./022-浏览器缓存机制.md);

## 认证与跨域

- 401 与 403: 401 Unauthorized 是未认证或凭据失效，403 Forbidden 是身份已识别但无权访问，排障先分清决定重新登录还是申请权限;
- 查阅: 细节查 [401](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Status/401) 与 [MDN 状态码](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Status);
- 预检 (preflight): 非简单跨域请求先发 OPTIONS 询问服务器许可，一个跨域请求因此变成两次;
- 排障: 预检失败看 OPTIONS 状态码与允许头，详见 [跨域与CORS](./014-跨域与CORS.md);

## 重试与幂等键

- 幂等键 (idempotency key): 客户端为一次业务请求生成的唯一键，服务端据此避免超时重试、支付与下单重复处理，重复请求返回首次结果;
- 设计边界: 键要落库并能过期，只在结果未知时重试幂等请求，非幂等方法先加键，详见 [API幂等设计](../../040-系统设计/035-API幂等设计.md);
- 术语: 幂等的定义见 [Idempotence](https://developer.mozilla.org/zh-CN/docs/Glossary/Idempotence);
