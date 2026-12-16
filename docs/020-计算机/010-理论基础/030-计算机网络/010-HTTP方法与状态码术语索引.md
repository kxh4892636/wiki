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

- [安全方法](https://www.rfc-editor.org/rfc/rfc9110): 不改变服务端状态，GET、HEAD、OPTIONS 都安全;
- 幂等方法: 同一请求执行多次与一次效果相同，可安全重试;
- 作用: 安全决定能否缓存与预取，幂等决定网关能否自动重试;
- 边界: 幂等看最终状态，不保证每次返回码相同;

| 方法 | 语义 | 安全 | 幂等 |
| --- | --- | --- | --- |
| GET | 读取资源 | 是 | 是 |
| HEAD | 只取响应头 | 是 | 是 |
| OPTIONS | 询问服务器支持能力 | 是 | 是 |
| PUT | 整体替换资源 | 否 | 是 |
| DELETE | 删除资源 | 否 | 是 |
| PATCH | 局部修改资源 | 否 | 否 |

## 方法选型与 CONNECT

- 选型: 已知完整资源用 PUT 整体替换，只改部分字段用 PATCH;
- DELETE: 删掉后再删仍是不存在，最终状态一致，所以幂等;
- HEAD/OPTIONS: HEAD 只要首部，OPTIONS 常用于询问能力与跨域预检;
- CONNECT: 让代理与目标服务器建立双向隧道，之后转发原始字节流;
- 场景: HTTPS 正向代理靠 CONNECT 转发加密流量，代理看不到正文;
- 文档: 各方法语义查 [MDN 方法列表](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Methods)，[CONNECT](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Methods/CONNECT) 单列;

## GET 与 POST 的真实差异

- 差异: 来自语义与浏览器、代理约定，不是协议能力不同;
- URL: GET 把参数放查询串，长度受浏览器与代理限制;
- 正文: POST 可带请求体，但不更安全，抓包一样能看见;
- 缓存: GET 可被缓存、收藏与自动重试，POST 默认不行;
- 误区: 用 POST 做查询会丢掉缓存与幂等，出问题先看语义;
- 文档: 对比查 [GET](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Methods/GET) 与 [方法列表](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Methods);

## 状态码分段怎么看

- 分段: 首位数字表示类别，1xx 信息、2xx 成功、3xx 重定向;
- 错误: 4xx 客户端错误，5xx 服务端错误，5xx 常见网关错误;
- 排障: 先按首位定责任方，再看状态码与响应头定位限流;
- 常见: 200 正常、201 已创建、204 无正文、206 部分内容;
- 206: 服务端按 Range 请求头返回资源的一部分内容;
- 场景: 视频拖动、断点续传与分片下载，靠 [206](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Status/206) 与 Range 配合;
- 文档: 各状态码含义查 [MDN 状态码](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Status);

## 重定向怎么选

- [301/302](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Status/301): 301 永久重定向可被缓存，302 临时重定向不更新索引;
- 选型: 域名迁移用 301 传权重，临时跳转用 302;
- 排查: 跳转改了浏览器还走旧地址，先查 301 缓存;
- [307/308](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Status/307): 与 302/301 对应，但明确保留原请求方法与请求体;
- 坑: 用 302 转发 POST 可能被改成 GET，排查请求体丢失先看这里;
- 选择: 要保留方法用 307 或 308，长期迁移用 301 或 308;
- [304](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Guides/Conditional_requests): 带 If-None-Match 或 If-Modified-Since 校验，未变只回首部;
- 机制: 304 复用本地副本，详见 [浏览器缓存机制](./022-浏览器缓存机制.md);

## 认证与跨域

- 401: 未认证或凭据失效，响应会提示认证方式;
- 403: 身份已识别但无权访问，应提示用户申请权限;
- 排障: 先分清 401 与 403，决定重新登录还是申请权限;
- 预检: 非简单跨域请求先发 OPTIONS 询问服务器许可;
- 现象: 一个跨域请求变成两次，先 OPTIONS 再正式请求;
- 排障: 预检失败看 OPTIONS 状态码与允许头，详见 [跨域与CORS](./014-跨域与CORS.md);
- 文档: 401/403 细节查 [401](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Status/401) 与 [MDN 状态码](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Status);

## 重试与幂等键

- 幂等键: 客户端为一次业务请求生成的唯一键，服务端据此避免重复处理;
- 场景: 超时重试、支付与下单防重，重复请求返回首次结果;
- 设计: 键要落库并能过期，详见 [API幂等设计](../../040-系统设计/035-API幂等设计.md);
- 边界: 只在结果未知时重试幂等请求，非幂等方法先加键;
- 术语: 幂等的定义见 [Idempotence](https://developer.mozilla.org/zh-CN/docs/Glossary/Idempotence);
