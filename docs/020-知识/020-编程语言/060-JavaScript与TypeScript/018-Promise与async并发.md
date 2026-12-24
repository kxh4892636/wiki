---
id: 8d061474-1729-4d65-9a94-6d6699f40bb4
anki: true
---

# Promise 与 async/await 如何表示异步结果，组合与并发时常踩哪些坑？

## 常见问题

- promise 有哪些状态？简述 promise.all 的实现原理
- 简述常见异步编程方案 (promise, generator, async) 的原理
- Promise 有哪些潜在的问题？
- 如何用 Promise 控制异步任务的并发数？

Promise 把未来结果变成可传递的对象；async/await 用接近同步的写法消费它，但不会把异步变同步，也不会自动并行或取消。要掌握的是状态落定、回调调度、组合方法与并发边界。

## 异步方案为什么从回调走到 Promise 与 async？

| 方案 | 是什么 | 收益与代价 |
| --- | --- | --- |
| 回调 | 把完成后的函数交给异步 API | 直接但嵌套深，错误分支重复，控制反转 |
| Promise | 表示最终结果的对象，可 then 链式组合 | 扁平化与统一错误通道，但本身没有取消 |
| 生成器 | yield 暂停、next 恢复，需执行器驱动 | 可写成同步式流程，执行器负责推进 Promise |
| async/await | 基于 Promise 的暂停恢复语法 | 像同步一样读写，仍要设计并行与错误处理 |

## Promise 有哪几种状态，回调何时执行？

英文状态名是 pending、fulfilled、rejected；落定后状态与值都不再改变。构造 Promise 时 executor 同步运行，而注册的回调总是异步进入微任务。

- 状态: 待定、成功、失败，落定后不再改变。
- 执行器: 构造时同步运行，抛错会让 Promise 拒绝。
- 调度: then、catch、finally 回调总是异步执行。

```mermaid
stateDiagram-v2
  [*] --> Pending: 创建 Promise
  Pending --> Fulfilled: resolve 普通值或成功采用 thenable
  Pending --> Rejected: reject 或 executor 抛错
  Pending --> Pending: 采用尚未落定的 thenable
  Fulfilled --> [*]
  Rejected --> [*]
```

读图要点：只有 pending 能转移；一旦 fulfilled 或 rejected，后续 resolve/reject 都被忽略，注册的回调仍要等微任务执行。

```js
Promise.resolve(1).then(v => { console.log(v); return v + 1; }).then(console.log); // 1 2
console.log("sync"); // 先输出 sync，再输出 1、2：回调在当前同步代码之后
```

`then` 返回新 Promise，回调返回值决定下一步，抛异常使新 Promise 拒绝；`resolve(value)` 收到 thenable 会采用其结果，可能继续等待。executor 内同步代码结束后异步错误不会自动被外层 try/catch 捕获，要在链尾或 await 处处理。

## 组合方法 all、allSettled、race、any 怎么选？

| 方法 | 何时落定 | 适合场景 |
| --- | --- | --- |
| Promise.all | 全部成功则按输入顺序给结果；任一拒绝即拒绝 | 一组都必需，缺一不可 |
| Promise.allSettled | 等全部落定，返回每项 status 与 value/reason | 批量操作后统一汇报成败 |
| Promise.race | 第一个落定的成功或失败决定结果 | 多个来源竞速或超时包装 |
| Promise.any | 第一个成功者决定结果；全失败抛 AggregateError | 镜像或备用源，只需一个成功 |

- 选型: 都要成功用 all，全量汇报用 allSettled。
- 竞速: race 取最先落定，any 取首个成功。
- 取消: 组合落定不会取消其余任务。

`Promise.all` 把每个输入归一为 Promise，按索引写结果并计数，全部完成才成功；空输入立即得 `[]`。`any` 全失败才拒绝，AggregateError 的 errors 保存各理由。其余任务继续运行且结果不再被采纳，其拒绝若没人处理还可能被宿主报告为未处理拒绝。

[Promise.withResolvers](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/withResolvers) 把 promise、resolve、reject 一起暴露，MDN 标为 2024 年起广泛可用；[Promise.try](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/try) 把同步抛错与异步结果统一为 Promise，MDN 标为 2025 年新近可用，老运行时需兼容。

## async/await 实际怎样暂停与恢复？

- 返回: async 调用总返回 Promise，throw 使其拒绝。
- 暂停: await 挂起当前函数，不阻塞线程。
- 恢复: 值就绪后作为微任务继续，await 1 也让出。

async 正常 return 使结果成功；被 await 的拒绝可用 try/catch 接住，没 await 的孤立 Promise 不会被此函数捕获。await 之后的代码不在当前同步调用栈立即执行，所以同一函数的 await 前后输出会被其他同步代码或更早的微任务隔开。

```js
async function f() {
  console.log("A");
  await null;
  console.log("C");
}
f();
console.log("B"); // 输出 A、B、C：await 之后的代码在微任务里恢复
```

## 怎样避免把并行写成串行？

在循环里逐个 await，下一项要等上一项完成，是串行；先创建多个异步任务再 Promise.all，才是并行等待。async 函数在第一个 await 前的部分同步执行，调用即启动，并不会等到你 await 才运行。

```js
const urls = ["/a", "/b", "/c"];
const serial = []; for (const u of urls) serial.push(await fetch(u)); // 串行
const together = await Promise.all(urls.map(u => fetch(u))); // 同时发起，按输入顺序取结果
```

## 异步任务的并发数怎么控制？

Promise.all 接收的已是启动后的 Promise，所以 map 里直接调用任务函数会一次启动全部。限流要在启动前排队，只允许至多 limit 个任务同时运行；失败也要释放名额，否则队列会卡死。 示例只用来验证并发名额与失败释放的语义，不要求背写实现；实际项目可用成熟限流库。

```js
async function runLimited(tasks, limit) {
  const results = new Array(tasks.length);
  let next = 0;
  async function worker() {
    while (next < tasks.length) {
      const i = next++;
      try { results[i] = await tasks[i](); }
      catch (err) { results[i] = { error: err }; }
    }
  }
  await Promise.all(Array.from({ length: Math.min(limit, tasks.length) }, worker));
  return results;
}
```

- 名额: 固定 worker 数，完成一个再取下一个。
- 容错: 失败也要释放名额，否则队列会卡住。
- 取消: 限流不等于取消，底层需支持 AbortSignal 等。

## 超时与手写 Promise 的关键是什么？

- 超时: race 只提前给结果，原任务仍在运行。
- 手写: 状态只落定一次，then 返回新 Promise。
- 陷阱: 简版常漏 thenable 采用与自引用循环。

要真正中止请求，需把 AbortSignal 传给底层异步 API；仅 race 出超时并不会停止原 Promise。手写实现还要把回调放微任务里异步执行，并正确处理回调抛错、返回值是 Promise 时的递归解析。Promise A+ 约束互操作行为，是理解手写的起点，但不覆盖 ES Promise 的全部细节。

```js
function withTimeout(promise, ms) {
  let timer;
  const timeout = new Promise((_, reject) => {
    timer = setTimeout(() => reject(new Error("timeout")), ms);
  });
  return Promise.race([promise, timeout]).finally(() => clearTimeout(timer));
}
```

## async 返回值、拒绝传播与顶层 await 还有哪些边界？

async 函数调用总是立即返回 Promise；return 一个 Promise 或 thenable 时外层 Promise 会采用其最终状态，相当于等待并展平，不会出现 `Promise<Promise<T>>`。在 async 函数里 return Promise.reject(err) 会把拒绝传播给调用方；若表达式只创建被拒绝的 Promise 而既不 await 也不 return，外层函数不会自动接住它，可能形成未处理拒绝。调用 async 函数得到拒绝后，继续用 then 或 await 组合；不使用两路错误处理会让拒绝一路传染到顶层，边界处统一 catch 并转换。顶层 await 只能在 ESM 模块顶层或支持的环境使用，不能放普通脚本函数体内，它会让本模块求值挂起并延迟依赖它的模块。

```js
async function returnsRejected() { return Promise.reject(new Error("失败")); } // 调用者接到拒绝
async function firesAndForgets() { Promise.reject(new Error("逃逸")); } // 未返回也未 await，可能未处理拒绝
async function recovers() { try { await returnsRejected(); } catch (err) { return "已处理"; } }
recovers().then(console.log); // "已处理"
```

## finally 与 thenable 的概念边界是什么？

finally 在成功和失败两种落定时都会执行清理，但它通常不改变结果：原值或原拒绝继续向后传递，回调返回普通值会被忽略，只有回调抛错或返回被拒绝的 Promise 才改结局。thenable 指任何具有可调用 then 方法的对象或函数，Promise.resolve 会采用其 then 的行为，这也是不同 Promise 实现能互操作的原因；普通值则直接兑现。

```js
Promise.resolve(2).finally(() => 10).then(console.log); // 2：finally 的返回值被忽略
Promise.reject(new Error("x")).finally(() => 10).catch((e) => console.log(e.message)); // "x"：拒绝原样传播
const thenable = { then(resolve) { resolve("adopted"); } };
Promise.resolve(thenable).then(console.log); // "adopted"
```
