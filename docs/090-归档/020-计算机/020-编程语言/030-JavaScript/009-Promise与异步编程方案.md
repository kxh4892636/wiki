---
id: a272f904-9557-4aa0-8507-52aea9846e15
anki: true
---

# Promise 的状态与异步编程方案的原理是什么？

## 常见问题

- promise 有哪些状态？简述 promise.all 的实现原理
- 简述常见异步编程方案 (promise, generator, async) 的原理
- Promise 有哪些潜在的问题？
- 如何用 Promise 控制异步任务的并发数？

## 知识点清单

- Promise：表示异步操作最终结果的对象;
- 三态：pending、fulfilled、rejected，落定不变，无内建取消;
- 组合方法：all、allSettled、race、any 汇合结果;
- 异步演进：回调、Promise、generator、async/await;
- 并发：Promise.all 会一次启动全部任务，需要限流;

## Promise 有哪三种状态？

```mermaid
stateDiagram-v2
  [*] --> pending
  pending --> fulfilled: resolve(成功值)
  pending --> rejected: reject(失败原因)
```

- 读图要点: pending 进行中，fulfilled 成功，rejected 失败;
- 微任务（microtask）: then、catch 回调在同步代码后执行;
- 为什么用: 链式组合与统一错误通道，比回调扁平;

## Promise 的组合方法怎么选？

- Promise.all: 全部成功才成功，按输入顺序返回；一败即败;
- Promise.allSettled: 等全部落定，收集每项成败;
- Promise.race: 第一个落定者决定成败，适合超时竞争;
- Promise.any: 第一个成功者决定结果，只需一个成功时用;
- 示例: 三个同时启动的任务分别在 10ms 失败、20ms 成功 2、30ms 成功 3;

| 方法 | 落定结果 |
| --- | --- |
| all | 10ms 拒绝失败原因 |
| allSettled | 30ms 返回三项状态 |
| race | 10ms 拒绝（最先落定） |
| any | 20ms 成功 2（首个成功） |

## 异步编程方案为什么会演进？

| 方案 | 是什么 | 为什么用（代价） |
| --- | --- | --- |
| 回调 | 后续逻辑作为函数传入 | 最直接；嵌套深会成回调地狱（callback hell） |
| Promise | 代表未来结果的对象 | 拍平嵌套、统一错误；不能取消 |
| 生成器（generator） | yield 暂停，next 恢复 | 同步式写法；需调度器在 Promise 就绪后调用 next 推进 |
| async/await | await 等待 Promise | 最接近同步；连续 await 会串行 |

## Promise 有哪些潜在问题？

- 不能取消: Promise 无法外部中止，真取消靠底层 API;
- 提前结束: all、race 提前落定后，其余任务仍占资源;
- 错误可能漏掉: 未处理拒绝会被静默丢失，链尾要 catch;
- 什么时候检查: 请求会被取代、批量任务或不再等结果时;

## 异步任务的并发数怎么控制？

- 问题: map 后直接 Promise.all 会一次启动全部任务;
- 后果: 任务过多会触发限流，耗尽连接或内存;
- 思路: 限流器限制同时运行数，结算一个再补一个;
- 容错: 失败也要释放名额，否则队列会卡住;
- 验证: 用模拟任务测峰值并发，覆盖失败与超时;

```js
async function runLimited(tasks, limit) {
  let next = 0;
  const workers = Array.from({ length: limit }, async () => {
    while (next < tasks.length) {
      const task = tasks[next++];
      try { await task(); } catch {} // 失败也要继续取下一个，名额才会释放
    }
  });
  await Promise.all(workers);
}
// tasks 为返回 Promise 的函数数组；limit=2 时峰值并发不超过 2
```
