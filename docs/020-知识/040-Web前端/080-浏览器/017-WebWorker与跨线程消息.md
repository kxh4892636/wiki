---
id: 9a3d829a-b068-46e5-8720-d68412cdbb9e
anki: true
---

# Web Worker 怎样减负，线程之间怎样传递数据？

## 常见问题

- Web Worker 和 SharedWorker 有什么区别？
- 主线程和 Worker 怎样交换数据？

Worker 把计算放到另一条线程，让主线程继续绘制和响应交互。线程之间不共享普通对象，靠消息传递数据。

```mermaid
sequenceDiagram
    participant M as 主线程
    participant W as Worker
    M->>W: postMessage(buffer, [buffer])
    Note over M: 原引用被分离，不能再读
    W->>W: 直接使用转移来的缓冲
    W-->>M: postMessage(result, [result])
    Note over M: 收到后再次可用
```

读图要点：transfer 把资源所有权搬过去，而不是复制；发送后在对方接收前原引用已不可用。

## 有哪些工作者线程？

| 类型 | 谁在用 | 主要用途 |
| --- | --- | --- |
| 专用 Worker | 创建它的页面 | 把纯计算移出主线程 |
| SharedWorker | 多个同源上下文 | 共享连接或状态 |
| Service Worker | 页面与网络之间 | 拦截请求、离线缓存、推送 |

- 共性: 独立线程和全局环境，不能直接访问 DOM;
- 取舍: 适合计算密集任务，频繁传大数据有通信成本;

见 [MDN Web Workers API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API)。SharedWorker 在 MDN 标为 2026 年 5 月起 Baseline 新可用，旧浏览器可能不支持，兼容要求高时先做回退。

## Worker 怎样创建和终止？

- 创建: 传入同源脚本地址，模块模式可显式声明;
- 通信: 彼此发消息，靠 message 事件收;
- 终止: terminate 立即结束，不用时及时关闭;

见 [MDN Worker](https://developer.mozilla.org/en-US/docs/Web/API/Worker)。Worker 内可调 close 自行收尾，主线程用 worker.onerror 感知异常。

## Worker 里能用什么、不能用什么？

- 隔离: 没有 DOM、window，也没有页面对话框;
- 可用: 网络、缓存、存储与定时器等后台能力;
- 加载: 经典脚本受同源限制，模块可用 import;

Worker 的全局环境是 WorkerGlobalScope，界面元素与页面状态必须留在主线程，再把任务所需的数据和结果通过消息交换。动态脚本可用 Blob URL 生成，但模块模式对 data URL 有限制并继承页面的凭证策略。

## terminate 与 close 的停止语义差在哪？

- terminate: 立即终止，当前任务被中断;
- close: 当前任务执行完，之后不再接新任务;
- 清理: 卸载时终止不再使用的 Worker，异常通过 error 通知主线程;

终止后线程资源会释放，但主线程保存的数据与外部资源仍由页面负责清理。不要把 Worker 当成可忘记的后台任务，长寿命线程与监听同样会持有引用。

## 为什么传对象不是共享引用？

- 克隆: postMessage 默认按结构化克隆复制整个对象图;
- 限制: 函数、DOM 节点和某些内部状态不能克隆;
- 可用类型: 普通对象、数组、Map、Set 与缓冲等;

见 [MDN 结构化克隆算法](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Structured_clone_algorithm)。原型链不会保留，传过去的是数据副本而不是原类实例。

例：`obj = { x: 1 }` 通过 postMessage 发给 Worker 后再改 `obj.x = 2`，Worker 收到的副本仍是 1；若把 `buffer` 放进 transfer list，主线程随后读 `buffer.byteLength` 得到 0，因为内存所有权已经移走。

## Transferable 与 SharedArrayBuffer 差在哪？

- 转移: 把缓冲所有权移交对方，原引用失效;
- 共享: 多线程直接读写同一块内存，不克隆;
- 同步: 用 Atomics 原子操作协调读写，避免竞争;

见 [MDN Transferable objects](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Transferable_objects)与 [SharedArrayBuffer](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/SharedArrayBuffer)。转移大缓冲比克隆省内存也更快，但发送方之后不能再读原缓冲。

## SharedArrayBuffer 为什么受限制？

- 前提: 文档必须是安全上下文且跨源隔离;
- 条件: 服务端要配合 COOP 与 COEP 等响应头;
- 原因: 共享高精度内存可能被用于侧信道攻击，浏览器收紧了条件;

见 [MDN SharedArrayBuffer 的安全要求](https://developer.mozilla.org/en-US/docs/Web/API/SharedArrayBuffer)。条件不满足时构造器可能不可用，别把它当作通用并发内存。

## SharedWorker 的端口怎样连起来？

- 复用: 同源、脚本地址与 name 相同时才共享一个线程实例;
- 隔离: 每个页面连接得到自己的端口，消息经端口转交;
- 生命周期: 页面离开只断开自己的端口，只要还有端口连接线程就继续存活;
- 停止: 页面侧对象没有 terminate，只能关闭自己的端口，线程可自行关闭;

它是多标签页共享连接或协调状态的长期线程，不是页面自己的计算 Worker。

## MessageChannel 与 BroadcastChannel 怎么选？

- 点对点: 给两个端口，可把一端转给 Worker;
- 多播: 同源上下文按频道广播，发送者收不到;
- 清理: 用完 close 关闭端口或频道，监听器才易被回收;

见 [MDN MessageChannel](https://developer.mozilla.org/en-US/docs/Web/API/MessageChannel)与 [BroadcastChannel](https://developer.mozilla.org/en-US/docs/Web/API/BroadcastChannel)。对端用 addEventListener 监听端口时，要记得先调用 port.start。

## Worker 与 Service Worker 的角色差在哪？

- 计算 Worker: 把重任务挪出主线程，页面保持可交互;
- 离线代理: 站在页面与网络之间，拦截请求并管理缓存;
- 边界: 可能随时休眠，限安全上下文，不适合长计算;

见 [MDN Service Worker API](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API)。它通常由 HTTPS 提供，localhost 是开发例外；离线页首屏要算上它启动的开销。
