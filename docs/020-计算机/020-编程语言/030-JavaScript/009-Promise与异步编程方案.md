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

## Promise 有哪三种状态？

```mermaid
stateDiagram-v2
  [*] --> pending
  pending --> fulfilled: resolve(value)
  pending --> rejected: reject(reason)
  fulfilled --> [*]
  rejected --> [*]
```

- 三态: pending、fulfilled、rejected，后两者合称 settled;
- 凝固: 离开 pending 即固定，再调 resolve/reject 无效;
- 时机: executor 同步执行，then 回调进微任务队列，在同步代码后执行;
- 开始: 创建即开始运行，想延后就用函数包一层;
- 链式: then 返回新 Promise，每一环独立结算，错误能被后续 catch 接住;
- 目的: 用统一异步结果对象把回调扁平化;

## Promise.all 的实现原理是什么？

- 输入: 接受任意可迭代对象，元素先用 `Promise.resolve` 归一化;
- 收集与结算: 结果按任务下标写入数组，与完成先后无关；完成计数达到长度时 resolve，空数组立即成功;
- 短路: 失败立刻 reject，其余不取消仍在跑，结果丢弃;

### 与其它组合方法有什么区别？

- 对照: allSettled 等全部结束，race 取第一个结算，any 取第一个成功;
- 共同点: 组合方法只决定收集与返回时机，都不取消其它 Promise;

## 三种异步方案各自解决什么问题？

| 方案 | 表达方式 | 解决的问题 | 弱点 |
| --- | --- | --- | --- |
| 回调 | 传入函数 | 拿到异步结果 | 嵌套深, 错误处理重复 |
| Promise | 返回 thenable | 链式扁平, 错误集中 | 仍是回调, 无法取消 |
| 生成器 | yield 交出控制权 | 用同步写法表达异步 | 要自己写执行器 |
| async/await | await 等待 | 同步写法加自动执行 | 有传染性, 易写成串行 |

- 机制: 生成器在 yield 处暂停，next(value) 恢复并送回值，throw 送回异常;
- async/await: 引擎内置执行器自动推进，await 后恢复同样经过微任务;
- 代价: 连续 await 会串行化任务，并发要先发起再 Promise.all;

## Promise 有哪些潜在问题？

- 无法取消: 创建后不能从外部中止，只能置标志位忽略结果或配合 AbortController;
- 漏 catch: 未处理 rejection 主流程照常运行，需监听 unhandledrejection 或链尾 catch;
- 结果限制: 只有成功/失败且单值，无进度事件，多值需包装;
- 资源: all/race 提前结束后其余请求仍在消耗资源，大批量要限流;
- 排查信号: 接口未取消、重复请求与内存堆积，先查不可取消的 Promise 与未限流的 all;

## Promise 链上还有哪些坑？

- 异常传播: then 回调抛错会跳过后续 then 直到遇到 catch，catch 里再抛错会继续沿链传递;
- 反模式: new Promise 里再包已有 Promise，易漏传 reject;
- 开销: 每个 then 都创建新 Promise 并排队一个微任务，超长链有额外成本;
- 验证: 用 unhandledrejection 监听漏 catch，别只看主流程不报错;

## 异步任务怎么控制并发？

- 问题: map 后直接 Promise.all 会瞬间发出全部请求，易触发限流;
- 思路: 维护运行中任务数与等待队列，完成一个补一个，任何分支都要释放计数;
- 实现: 可用 p-limit 等库或让 AI 生成队列实现;
- 保序与失败: 按任务下标保序返回，明确单失败中断还是收集错误，超时用 AbortSignal;
- 验证: 用可控模拟任务测峰值并发，覆盖空列表、失败和超时分支;
