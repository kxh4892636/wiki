---
id: 1f08f845-39a4-4c88-b4a5-3511bdb09355
anki: true
---

# fetch 的请求、响应与选项有哪些关键语义？

## 常见问题

- fetch 什么时候会 reject？
- Request 和 Response 有哪些关键语义？

fetch 把请求和响应建模成对象：Request 描述发什么，Response 描述收到什么。Promise 只负责传输层的兑现，HTTP 业务错误要自己判断。

```mermaid
sequenceDiagram
    participant C as 调用方
    participant B as 浏览器
    participant S as 服务端
    C->>B: fetch(url)
    S-->>B: 响应头到达，例如 200 或 404
    B-->>C: 外层 Promise 兑现为 Response
    C->>C: 检查 ok 与 status
    C->>B: response.json() 开始读正文
    S-->>B: 正文数据继续到达
    B-->>C: 解析完成给数据，或解析失败而拒绝
```

读图要点：响应头到齐只兑现外层 Promise，正文还没读完；因此状态检查与正文解析是两步。

例：服务端返回 404 和一个 HTML 错误页，await fetch 不会抛错，res.ok 为 false；若跳过检查直接 await res.json()，得到的是 JSON 解析错误而不是 404。若服务端返回 200 但正文是纯文本，res.json() 同样会拒绝。

## fetch 的 Promise 何时兑现与拒绝？

- 兑现: 收到响应头时就兑现，不等正文下载完;
- 拒绝: 只有网络错误、无效地址、被中止等才拒绝;
- HTTP 错误: 404、500 仍兑现，要自己查状态;

见 [MDN fetch](https://developer.mozilla.org/en-US/docs/Web/API/Window/fetch)。把 fetch 放进 try/catch 只能接住网络或中止错误，接不住 404。

## 怎样判断成功并读取正文？

- ok: 状态码在 200 到 299 时为 true，只读;
- 读取: 可按 JSON、文本、Blob 或二进制解析正文;
- 一次性: 正文流只能消费一次，需要副本时先 clone;

见 [MDN Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)。读取方法返回 Promise，读过正文后不能换一种格式再读同一个响应；需要两份时应在读取前先 clone。

## Request 与 Response 表示什么？

- Request: 描述地址、方法、头、正文与凭证等请求配置;
- Response: 描述状态、头、正文与响应类型;
- 流与复用: 两者正文都是流，带正文的请求发送后不能直接二次发送;

见 [MDN Request](https://developer.mozilla.org/en-US/docs/Web/API/Request)。同一份配置可以生成多个请求，但正文流会被消费；响应同理，缓存或克隆要在读取前决定。

## 请求选项里哪些默认值会影响判断？

- 凭证: 默认同源才带，跨源要显式 include 且服务端允许;
- 重定向: 默认自动跟随；manual 不跟随并返回不透明重定向响应;
- 隐私与送达: Referer 默认跨源只带源；integrity 与 keepalive 各有适用前提;

见 [MDN Request.credentials](https://developer.mozilla.org/en-US/docs/Web/API/Request/credentials)与 [Request.cache](https://developer.mozilla.org/en-US/docs/Web/API/Request/cache)。integrity 按哈希校验资源，不匹配则拒绝；keepalive 让请求可能活过页面卸载，但请求体与总量受到限制。

## 请求头与正文类型有哪些默认规则？

- 自动设置: 浏览器按 body 类型给出 Content-Type，字符串只算 text/plain;
- JSON 坑: JSON.stringify 的结果仍是字符串，要手动声明 application/json;
- 禁止头: Cookie、Host、Origin 等由浏览器管理，脚本设置会被忽略;

见 [MDN 使用 Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)。URLSearchParams 用表单编码，FormData 用 multipart 并自动生成分隔边界，Blob 用自身 type；这些不要手写 Content-Type，否则容易丢 boundary 或声明错误。

## Request.cache 怎样取舍？

- no-store: 不读也不写缓存，适合不能留副本的响应;
- no-cache 与 reload: no-cache 先验证；reload 跳过读取并更新缓存;
- force-cache: 匹配副本即使过期也先用，不先向源站验证;

见 [MDN Request.cache](https://developer.mozilla.org/en-US/docs/Web/API/Request/cache)。no-store 不是加密；force-cache 可能直接复用旧内容，是否更新取决于后续缓存策略。需要拿新版本时用 reload，或让服务端以 no-cache/短新鲜期要求验证，而不是 force-cache。

## Response.type 怎样决定能读到什么？

- basic 与 cors: 同源为 basic；跨源通过校验为 cors，只暴露允许的头;
- opaque: no-cors 得到不透明响应，状态、头与正文都不可读;
- opaqueredirect: manual 重定向的响应属性被清空，不能当正常内容读;

见 [MDN Response.type](https://developer.mozilla.org/en-US/docs/Web/API/Response/type)。网络错误会直接拒绝 Promise，不会返回 error 类型；Response.error() 只是手工构造错误响应的接口。

## 重试请求要满足什么条件？

- 可重试: 网络错误、超时或 429、部分 5xx;
- 不要盲重试: 主动取消、解析失败与非幂等写请求;
- 配套: 退避加随机抖动，写操作需幂等键或服务端去重;

超时后服务端可能已经处理了请求，只是响应没回来，所以“没收到响应”不等于“没执行”。重试是独立的可靠性设计，不能用重试替代错误处理与状态确认。

## 怎样把 HTTP 错误和解析错误分开处理？

- 状态错误: 先查 ok，再区分 4xx 与 5xx;
- 异常错误: 网络或中止、JSON 解析失败会分别拒绝;
- 原则: 三类错误分开处理，别只写一个 catch;
