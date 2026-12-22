---
id: 9e6883c9-092a-48ab-b763-0533108b7af0
anki: true
---

# Node.js 单线程为什么能处理并发，什么情况会阻塞，何时该用工作线程？

## 常见问题

- Node.js 单线程为什么还能处理并发？
- 事件循环有哪些阶段，`nextTick` 与 Promise 何时执行？
- 什么会阻塞事件循环，worker_threads、Tinypool、p-limit 各解决什么？

Node.js 默认只用一条 JavaScript 执行线程，但系统内核、libuv 与工作线程池会协作处理 I/O。理解分工，才能判断慢和卡顿究竟来自业务计算、同步 API 还是资源饱和。

## 单线程到底指什么？

- 主线程逐段执行 JS；同步代码运行完前不处理其他回调
- 网络 I/O 多由系统事件通知；文件、DNS 等部分交线程池
- 主线程阻塞会让所有连接、定时器与心跳一起停摆

机制见 [Node.js 事件循环官方指南](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick)。

## 事件循环按什么顺序推进？

```mermaid
flowchart TD
  T["timers：到期的 setTimeout、setInterval"] --> P["pending callbacks：上一轮延迟的 I/O 回调"]
  P --> I["idle、prepare：Node 内部使用"]
  I --> O["poll：取新 I/O 事件并执行回调，队列空时可等待"]
  O --> C["check：setImmediate 回调"]
  C --> X["close callbacks：如 socket close"] --> T
```

- 读图：事件循环按阶段循环，每轮 poll 可等待 I/O，check 阶段执行 setImmediate。

- 阶段: timers、pending、idle、poll、check、close 循环推进
- 定时器是至少等待阈值，可能被当前长任务或回调延后
- `nextTick` 与 Promise 微任务在当前操作后清空，递归会饿死 I/O

`nextTick` 被官方标为 Legacy，见 [process 文档](https://nodejs.org/api/process.html#processnexttickcallback-args)；在 I/O 回调内 `setImmediate` 通常先于 `setTimeout(0)`，主模块中两者顺序不确定。

## 什么会阻塞事件循环？

- 同步文件、加密、压缩、大 JSON 解析与大循环都会卡主线程
- 事件循环延迟、CPU profile 与分段耗时能定位阻塞点
- CPU 高且阻塞在 JS 代码，才考虑移出主线程

I/O 密集型任务用 Node 内置异步 API 往往比工作线程更高效；CPU 密集的 JavaScript 才适合移出主线程。

## worker_threads 与 Tinypool 该何时用？

- `worker_threads` 是独立 JS 执行环境，适合 CPU 密集计算
- 可用转移 ArrayBuffer 或 SharedArrayBuffer 共享内存
- Tinypool 是工作线程池，不用时 `destroy()` 回收 worker

见 [Node worker_threads](https://nodejs.org/api/worker_threads.html) 与 [Tinypool README](https://github.com/tinylibs/tinypool)。Tinypool 默认按物理核心规划并发，需按 CPU 与内存实测。

## p-limit 限的是线程数吗？

- 只限制在途 Promise 数量，不创建线程也不让计算并行
- 适合保护下游与内存；嵌套同一 limiter 可能死锁
- 当前版本必须传至少为 1 的并发数，默认 infinity 已过时
- 它限在途数不限每秒速率；限速需令牌桶等限速器

见 [p-limit 文档](https://github.com/sindresorhus/p-limit)。当前维护版本要求并发数为不小于 1 的数字；并发上限也不是 CPU 并行度，它只限制同时在途的 Promise 数量。

## 进程退出与致命错误怎么处理？

- 优先设 `exitCode` 让循环自然结束；`process.exit` 会丢异步写入
- `exit` 监听器只能同步操作；`beforeExit` 可调度异步收尾
- 未捕获异常或未处理拒绝后状态不可信，记录并退出重启

依据见 [Node process 文档](https://nodejs.org/api/process.html)。生产收尾顺序见[优雅退出笔记](013-服务优雅退出应按什么顺序.md)；CPU 观测指标见 [worker_threads](https://nodejs.org/api/worker_threads.html)。
