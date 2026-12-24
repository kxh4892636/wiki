---
id: e96b7f18-292b-4431-bc41-bac36bac4580
anki: true
---

# iframe 如何隔离，跨窗口怎样安全通信？

## 常见问题

- iframe 里的内容怎样访问？
- 跨窗口怎样安全地 postMessage？

iframe 是嵌入当前页面的独立窗口，有自己的 window 和 document。窗口引用总能拿到，但能不能读内容由同源策略决定。

```mermaid
sequenceDiagram
    participant P as 父页面
    participant I as iframe
    P->>I: contentWindow.postMessage(data, 目标源)
    I->>I: 校验 event.origin 与 event.source
    I-->>P: event.source.postMessage(reply, 父源)
    P->>P: 再次校验来源与发送方
```

读图要点：postMessage 只负责送达，不证明发送方可信；两端都要校验 origin 与 source，回复时也要指定父页面的具体源。

## iframe 与弹窗里的 window 从哪拿？

| 目标窗口 | 获取方式 |
| --- | --- |
| 新弹窗 | window.open 的返回值 |
| 来源窗口，在弹窗内看 | window.opener |
| iframe 内窗口 | iframe.contentWindow 或 window.frames |
| 父窗口与顶层窗口 | window.parent 与 window.top |

- 独立环境: iframe 里的全局对象与主页面分开;
- 引用不等于可读: 能不能读内容由同源策略决定;

## 同源策略怎样限制窗口互访？

- 同源定义: 协议、主机、端口三者都相同;
- 同源: 可以自由读写对方文档与变量;
- 异源: 读不到内容，但可以导航对方或发消息;

见 [MDN 同源策略](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Same-origin_policy)。协议、域名、端口任一不同都算异源，子域名也算不同源。

## iframe 内容何时能访问？

- 窗口引用: contentWindow 总能拿到，跨源访问受限;
- 文档引用: 同源才返回活动文档，异源得到 null;
- 时机: 加载前可能是空白文档，等 load 后再操作;

见 [MDN contentWindow](https://developer.mozilla.org/en-US/docs/Web/API/HTMLIFrameElement/contentWindow)与 [contentDocument](https://developer.mozilla.org/en-US/docs/Web/API/HTMLIFrameElement/contentDocument)。contentWindow 跨源时仍可访问有限属性与 postMessage；contentDocument 同源返回活动文档，异源返回 null。

## sandbox 如何把 iframe 关进沙箱？

- 默认: 空 sandbox 最严格，所有能力需显式放开;
- 按需放开: 用令牌逐项恢复所需能力;
- 危险组合: 同源内容同时放开脚本与同源，就能自行移除沙箱;

见 [MDN iframe 的 sandbox](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/iframe)。空 sandbox 会限制脚本、表单等并把内容视为特殊源；allow-scripts 等令牌逐项恢复能力。sandbox 只能加限制，不能给本来异源的内容放宽同源访问。

例：给第三方内容设 `<iframe sandbox="allow-scripts">`，它可以在自己的特殊源里运行脚本，但读不到父页面 DOM 与存储；若嵌入内容与父页同源又同时加 allow-scripts 和 allow-same-origin，脚本就能自行去掉沙箱属性，几乎等于没有沙箱。

## document.domain 还能用吗？

- 现状: MDN 标为已弃用，不建议新项目使用;
- 原因: 放宽到父域会让同域下其他子域也能互访;
- 替代: 用 postMessage 做受控的跨窗口通信;

见 [MDN document.domain](https://developer.mozilla.org/en-US/docs/Web/API/Document/domain)。

## postMessage 怎样安全通信？

- 发送: 用 postMessage 传数据并指定接收源;
- 接收: 监听 message，校验来源与发送窗口;
- 数据: 默认克隆，transfer 可转移所有权;
- 安全: 敏感数据别把目标源写成通配符;

```js
window.addEventListener("message", (event) => {
  if (event.origin !== "https://example.com") return;
  if (event.source !== iframe.contentWindow) return;
  handle(event.data);
});

```

见 [MDN postMessage](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage)。发送时 targetOrigin 要写期望的源，接收时 origin 和 source 都要核对，不能只看消息内容。

## MessageChannel 与 BroadcastChannel 何时用？

- 点对点: 给出一对端口，可把一端转给 iframe;
- 多播: 同源上下文按频道广播，发送者收不到;
- 选择: 单次交互用消息，持续私密通道用端口;

见 [MDN MessageChannel](https://developer.mozilla.org/en-US/docs/Web/API/MessageChannel)与 [BroadcastChannel](https://developer.mozilla.org/en-US/docs/Web/API/BroadcastChannel)。线程间消息传递详见 [Web Worker 篇](017-WebWorker与跨线程消息.md)。
