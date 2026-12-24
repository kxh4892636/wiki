---
id: 233fb36d-33ac-47cc-8d15-32f9e66a867a
anki: true
---

# FormData 与 XMLHttpRequest 怎样上传文件？

## 常见问题

- FormData 怎样带文件上传？
- 为什么上传进度不能用来做续传？
- 分片断点续传需要什么协议？

FormData 负责把字段和文件编成多部分表单，XMLHttpRequest 负责发送并在上传阶段报告进度。要续传，浏览器进度不够，必须和服务端约定已收偏移。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务端
    C->>S: 查询文件标识已确认收到多少字节
    S-->>C: 返回 startByte
    C->>S: 上传从 startByte 开始的 slice
    S->>S: 校验偏移并追加写入，幂等记录分片
    C->>S: 全部发完后请求合并
    S-->>C: 哈希与大小校验通过则完成
```

读图要点：续传的关键不是本地进度条，而是双方对服务端已确认的偏移达成一致；每片重试要幂等，服务端收齐并校验后才能发布完整文件。

例：10KB 文件经查询，服务端已确认收到 4096 字节；客户端只发 slice(4096) 的剩余部分。本次 XHR 的 progress 从 0 开始计新分片，界面总进度要用 4096 加上已发送量。

## FormData 怎样表示表单数据？

- 本质: 名值对的集合，可作为 fetch 或 XHR 的请求体;
- 创建: 可空手装配或传入 form 收集;
- 编码: 作为 body 时按多部分表单编码;

见 [MDN FormData](https://developer.mozilla.org/en-US/docs/Web/API/FormData)。同名字段可保存多个值，读取时要区分第一个值与全部值；文件部分可带文件名元数据，普通字符串字段没有。

## FormData 的增删改查有哪些要点？

- append: 追加同名字段，同名多值不会覆盖;
- set: 先删掉同名再添加，保证只剩一个;
- 读取: get 取第一个，getAll 取全部;
- 删除: delete 按名删除，has 判断是否存在;

## 如何发送文件或 Blob？

- 三参形式: 第二个参数放 Blob，第三个参数是文件名;
- 效果: 文件名会出现在多部分表单的文件名元数据里;
- 非文件字段: 普通字符串用两参 append 即可;

```js
const fd = new FormData();
fd.append("title", "报告");
fd.append("file", blob, "report.pdf");
await fetch("/upload", { method: "POST", body: fd });
```

见 [MDN FormData.append](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest_API/FormData)。第三个参数是文件名不是字段名，字段名始终是第一个参数。

## Content-Type 该由谁决定？

- 自动: 浏览器按 body 类型设置并生成边界;
- 风险: 手写多部分类型会丢掉 boundary;
- 结论: body 是 FormData 时不要手设该头;

浏览器会根据 body 类型自动设置 Content-Type，并在 FormData 上传时生成分隔边界；手写类型容易丢掉边界，服务端就无法拆分。JSON 字符串默认按纯文本发送，要显式声明 application/json，否则服务端不会按 JSON 解析。

## 什么时候还需要 XMLHttpRequest？

- 上传进度: XHR 有 upload，fetch 没有;
- 旧环境: 需要兼容较老浏览器或维护已有代码;
- 异步事件: load、error、abort、timeout 等;

见 [MDN XMLHttpRequest](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest)。HTTP 404、500 仍会触发 load 而不是 error，是否成功要看状态码；只有网络失败或超时才走 error、timeout。同步 XHR 会阻塞主线程，已不推荐在新代码中使用。

## 如何监听上传进度？

- 对象: xhr.upload 是上传专用的监听目标;
- 时机: 监听器必须在 send 之前绑定，否则收不到;
- 进度事件: progress 带 loaded、total;

见 [MDN XMLHttpRequest.upload](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/upload)。上传进度给出已发出字节与可能的总量，但它只说明本地已发出多少数据，不证明服务端已收到或已落盘。

## 为什么上传进度不能直接做续传？

- 已发不等于已收: 本地代理可能缓冲，服务端可能中途失败;
- 缺失确认: 进度没有服务端确认的持久化偏移;
- 可靠做法: 另发请求查询服务端已确认收到多少字节，再从那里续传;

常见做法是给文件一个稳定标识，例如名称、大小、修改时间组合；文件名或修改时间变化就当成新文件。

## 分片续传需要哪些协议约定？

- 查询: 客户端先问服务端已有哪些分片或已确认多少字节;
- 上传: 用 slice 切出剩余片段，带文件标识和偏移发送;
- 服务端: 校验标识与偏移后幂等写入，收齐后做哈希校验再合并;

见 [MDN Blob.slice](https://developer.mozilla.org/en-US/docs/Web/API/Blob/slice)。每片独立重试，失败只需重传该片；并发上传要限制在途请求数，结束后清理未完成的上传。
