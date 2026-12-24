---
id: c63f0dd5-988a-41c8-8ade-65bebafbbd2e
anki: true
---


# readyState、DOMContentLoaded、load 与卸载事件有什么关系？

## 常见问题

- readyState 的不同返回值有什么区别？
- load 事件与 DOMContentLoaded 事件什么区别？

页面生命周期事件描述文档从解析到离开。DOMContentLoaded 关心 DOM 可用，load 关心子资源，离开页面用 visibilitychange 或 pagehide。

```mermaid
flowchart TB
  A["loading"] --> B["interactive"]
  B --> C["DOMContentLoaded"]
  C --> D["子资源继续加载"]
  D --> E["complete"]
  E --> F["window load"]
  G["任意阶段：切后台或离开 → hidden 或 pagehide"]
```

读图要点：加载状态按时间推进，complete 后才触发 load；但离开或隐藏可发生在任意时刻，与加载是否完成无关，用户可能在 load 前切后台，甚至尚未 load 就离开。例：图片很慢时先看到 interactive 与 DOMContentLoaded，complete 和 load 要等图片；若脚本在事件后才加载，readyState 已不是 loading，应直接初始化。

## document.readyState 有哪三个值？

| 值 | 含义 |
| --- | --- |
| `loading` | HTML 仍在解析，DOM 尚未建完 |
| `interactive` | 文档已解析完，延迟脚本执行后触发 DOMContentLoaded |
| `complete` | 文档和子资源都加载完，load 即将触发 |

定义见 [MDN readyState](https://developer.mozilla.org/en-US/docs/Web/API/Document/readyState)。

## DOMContentLoaded 与 load 差在哪？

| 事件 | 触发位置 | 等什么 |
| --- | --- | --- |
| DOMContentLoaded | document | DOM 解析完、延迟脚本执行完；不等图片、子框架、async 脚本 |
| load | window | 页面及其图片、样式等子资源加载完 |

- 怎么选: 操作 DOM 等前者，读资源尺寸等后者;

参见 [DOMContentLoaded](https://developer.mozilla.org/en-US/docs/Web/API/Document/DOMContentLoaded_event)与 [load](https://developer.mozilla.org/en-US/docs/Web/API/Window/load_event)。

## 哪些情况会推迟 DOMContentLoaded？

- defer 与 module: 要下载并执行完，事件才触发;
- 样式表: 会阻塞其后的延迟脚本，间接推迟事件;
- async: 不阻塞，可能先于也可能晚于事件执行;

## 怎样避免脚本错过已触发事件？

- 判断: 状态不是 loading 时，事件已经发生;
- 监听: 只在 loading 时注册，否则直接初始化;
- 组织: 初始化函数封装好，两条路径共用;

```js
function init() { /* 绑定事件、查询 DOM */ }
if (document.readyState === "loading") {
  document.addEventListener("DOMContentLoaded", init, { once: true });
} else { init(); }
```

## beforeunload 与 unload 有什么问题？

- beforeunload: 可提示未保存更改，但文案不可定制;
- 前提: 用户与页面交互过才会弹，移动端不可靠;
- unload: 破坏 bfcache，MDN 建议避免使用;

MDN 说明 Chrome 已默认停止触发 unload，收尾逻辑应改用 visibilitychange 或 pagehide，见 [unload](https://developer.mozilla.org/en-US/docs/Web/API/Window/unload_event)与 [beforeunload](https://developer.mozilla.org/en-US/docs/Web/API/Window/beforeunload_event)。

## 离开页面怎样做收尾和上报？

- visibilitychange: 隐藏时收尾，比 unload 可靠;
- pagehide: 兼容 bfcache，可读取 persisted;
- 恢复: pageshow 的 persisted 为 true 时重新同步状态;
- sendBeacon: 异步 POST 入队，排队成功不等于送达;

详见 [pagehide](https://developer.mozilla.org/en-US/docs/Web/API/Window/pagehide_event)、[pageshow](https://developer.mozilla.org/en-US/docs/Web/API/Window/pageshow_event)与 [sendBeacon](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/sendBeacon)。队列总量受 64 KiB 上限约束，送达仍是尽力而为。

为什么需要保活：页面卸载后浏览器会中断普通异步请求，不保证发送完成；同步 XHR 又会阻塞卸载流程。keepalive 让 fetch 越过卸载继续发送，sendBeacon 把数据交给浏览器排队，但两者都不保证业务送达，可靠落库仍需服务端确认与重试设计。
