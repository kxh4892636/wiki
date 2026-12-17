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

## GMP 各角色负责什么？

| 角色 | 含义 | 作用 |
| --- | --- | --- |
| G | goroutine | 保存栈、状态与待执行函数 |
| M | OS 线程 | 真正被内核调度的执行线程 |
| P | 处理器上下文 | 持有本地运行队列、分配缓存等 |
| 全局队列 | 所有 P 共享 | 存放暂时没有归属的 G |

- 并行度: GOMAXPROCS 决定 P 数量, 默认等于 CPU 核数;
- 绑定: M 须绑 P 才能执行 Go 代码, P 承担调度与内存分配;
- 复用: G 在 channel 或锁上阻塞时只挂起 G, M 留着 P 跑下一个;
- 释放: M 陷入系统调用时才 handoff, 把 P 交给其它 M;
- 线程上限: M 按需创建、默认上限 10000, 阻塞 syscall 过多会先耗尽线程;

## 为什么要有 P？

- 目的: 把调度与内存分配争用拆到 P 本地, 降低锁竞争;
- 本地队列: 绝大多数 G 的入队出队只在本地队列完成;
- 缓存: P 自带 mcache, 小对象分配不抢全局锁;
- 切换便宜: G 切换只改用户态栈与寄存器, 不陷入内核;
- 并行度: 真并行由 P 数决定, 避免线程数随 goroutine 爆炸;

## 一次调度如何发生？

```mermaid
flowchart LR
  A["go f() 创建 G"] --> B["放本 P 的 runnext / 本地队列"]
  B --> C["M 绑定 P 取 G 执行"]
  C --> D["阻塞 / syscall / 抢占时切出"]
  D --> E["本地空: 查全局队列 / netpoller / 窃取"]
```

- 取任务: 优先 runnext, 再本地, 最后全局;
- 全局队列: 每调度 61 次查一次, 防 G 饥饿;
- 窃取: 本地与全局都空时, 随机偷其它 P 一半 G;
- 阻塞与 IO: channel/锁阻塞挂起 G, 保留 P 跑下一个; 网络 IO 挂 netpoller;

## 系统调用阻塞时发生了什么？

- 阻塞: 文件、cgo 等同步调用让线程陷入内核, 跑不了 Go 代码, 不该占 P;
- handoff: sysmon 发现 syscall 超过约 20µs, 把 P 交给空闲或新建的 M;
- 恢复: syscall 返回后找空闲 P, 找不到就把 G 放全局队列并休眠;
- 判断: 网络 IO 走 netpoller 不占线程, 写成同步文件 IO 才吃线程;

```go
go func() { os.Read(fd, buf) }() // 同步文件 IO 卡住线程，触发 handoff
go func() { conn.Read(buf) }()   // 网络 IO 走 netpoller，线程不卡
```

## 长循环不让出会怎样？

- 异步抢占: Go 1.14+: sysmon 对连续跑超 10ms 的 G 发 SIGURG;
- 切换: 信号把 G 停在安全点放回全局队列, 换下一个上 P;
- 协作: 有函数调用时在序言查抢占标记, 不必等信号;

```go
for { sum += i }        // 无调用，等 10ms 由异步抢占打断
for { sum += f(i) }     // 有调用，函数序言处即可检查抢占标记
```

## goroutine 与进程、线程有什么区别？

| 项 | 进程 | 线程 | goroutine |
| --- | --- | --- | --- |
| 地址空间 | 独立 | 共享 | 共享 |
| 栈大小 | 较大 | 通常 MB 级 | 初始约 2KB，按需扩缩 |
| 切换成本 | 高 | 中 | 低，用户态调度 |
| 调度者 | 内核 | 内核 | Go runtime |
| 数量级 | 少 | 千级 | 可达十万级 |

- 优势: 创建切换开销小、内存低, 适合高并发 IO;
- 使用代价: 共享内存仍需同步原语, 泄漏需管理生命周期;
- 适用边界: CPU 密集靠 GOMAXPROCS 并行, 大量阻塞 syscall 仍会消耗线程;

## goroutine 会绑定内核线程吗？

- 默认不绑定: G 与 M 是 M:N 调度, 同一 G 恢复后可能在别的 M 跑;
- 显式绑定: runtime.LockOSThread 可把当前 G 固定在当前 OS 线程;
- 场景: cgo 回调、图形库、依赖线程局部存储的调用;
- 释放: 用完必须 UnlockOSThread, 否则线程无法被其它 G 复用;

## goroutine 能主动让出 CPU 吗？

- 主动: runtime.Gosched() 让出当前 P, 把 G 放回全局队列;
- 隐式: channel 阻塞、锁等待、time.Sleep 与 IO 都会让出;
- 被动: 长占 CPU 时由 sysmon 异步抢占切出;

## 什么时候会挂起或泄漏？

| 场景 | 行为 |
| --- | --- |
| 无缓冲 channel 等配对 | G 挂起到等待队列，M 切去跑其他 G |
| 互斥锁或条件变量等待 | G 挂起，直到持有者释放锁后唤醒 |
| 网络 IO 或定时器等待 | G 挂到 netpoller 或计时器堆，就绪后唤醒 |
| 永久等待无唤醒方 | 没人发送、关闭或取消，形成 goroutine 泄漏 |

```go
func leak() {
    ch := make(chan int)
    go func() {
        <-ch // 永远等不到发送者，G 永久滞留内存
    }()
}
```

- 泄漏定义: goroutine 永久阻塞无法退出, 栈与引用对象无法被 GC 回收;
- 排障: NumGoroutine() 持续增长, 或 pprof 大量同一栈帧;
- 预防: 定好退出路径, 用 context、超时或关闭信号;
