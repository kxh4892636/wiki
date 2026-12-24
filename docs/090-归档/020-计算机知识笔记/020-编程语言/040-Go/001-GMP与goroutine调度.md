---
id: 9f5d5de3-e7ab-41dd-bb6f-9d5446ba6c76
anki: true
---

# Go 的 GMP 模型与 goroutine 调度是怎样的？

## 常见问题

- 简单介绍 GMP 模型以及该模型的优点
- 简述 Goroutine 的调度流程
- 协程与进程，线程的区别是什么？协程有什么优势？
- Golang 的一个协程能保证绑定在一个内核线程上吗？
- Golang 的协程可以自己主动让出 CPU 吗？
- 什么是 goroutine 泄漏
- groutinue 什么时候会被挂起？

## 知识点清单

- goroutine：Go 运行时调度的轻量并发单元;
- GMP：G 是任务，M 是内核线程，P 是调度上下文，实现 M:N 调度;
- work stealing：空闲 P 从其它 P 取任务;
- netpoller（网络轮询器）与 handoff：网络等待不占线程，阻塞调用移交 P;
- sysmon（系统监控）：后台线程，负责抢占久跑的 G、检查网络轮询与触发 GC;
- 挂起与泄漏：等不到唤醒的 goroutine 永不退出;

## goroutine 与 GMP 各是什么？

- goroutine: M:N 调度，大量 G 复用少量内核线程，小栈且切换便宜;
- GMP: G 是任务，M 是内核线程，P 是调度上下文；M 须绑定 P;
- P: 持本地队列减少锁竞争；GOMAXPROCS 控制 P 数，即并行上限;
- 代价: 共享内存仍需同步，加 goroutine 不增算力;

## 调度怎样运行、让出与抢占？

- 就绪: 新建或唤醒的 G 进入 P 的本地队列;
- 找活: 空闲 P 查全局队列与 netpoller，再做 work stealing;
- 让出: 等锁、channel、I/O 会挂起，也可主动让出或被抢占;
- sysmon: 后台线程周期检查，运行太久的 G 会被抢占让出 CPU;
- 为什么用它: 不依赖业务主动让出，失控的计算也能被切走;

```mermaid
flowchart LR
  A["G 就绪：新建或唤醒"] --> B["可运行队列"]
  B --> C["M 绑定 P，执行 G"]
  C -->|"阻塞、让出或被抢占"| D["挂起或回到队列"]
  D -->|"就绪后唤醒"| B
  C -.->|"本地无任务"| E["查全局队列、netpoller、work stealing"]
```

- 读图要点: 可运行才排队；挂起不是退出，就绪后重新排队;

## I/O、阻塞与泄漏怎样区分？

- 网络 I/O: G 挂到 netpoller，等就绪再唤醒;
- 阻塞系统调用: 做 handoff 移交 P，让别的 M 继续跑 G;
- 泄漏: goroutine 永久等不到唤醒，内存无法回收;
- 预防: 明确退出路径，用 context 或关闭 channel 通知结束;

```go
func leak() {
    ch := make(chan int)
    go func() { <-ch }() // 没有发送者，永久阻塞
} // 函数已返回，goroutine 仍存活，内存无法回收
```

## 与进程、线程相比，什么时候用 goroutine？

- 进程: 独立地址空间，隔离最强也最重;
- 线程: 共享地址空间，内核调度，比进程轻但仍重;
- goroutine: 运行时调度的小栈任务，适合海量并发 I/O，但不隔离内存;
- 线程绑定: 默认不固定；特殊原生库才需显式锁定与解锁;
