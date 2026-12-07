---
id: 5cfdd006-7b84-49c7-b287-2b46bbf52fa7
anki: true
---

# Go 的 channel 与并发安全如何保证？

## 常见问题

- 有缓存的管道和没有缓存的管道区别是什么？
- Channels 怎么保证线程安全？
- Maps 是线程安全的吗？怎么解决它的并发安全问题？
- Golang 的协程通信方式有哪些？

## 概念索引

- channel: goroutine 间传递值与同步信号的通信管道;
- hchan: channel 底层结构，包含环形缓冲、等待队列与互斥锁;
- 缓冲语义: 无缓冲同步交接，有缓冲借助环形队列解耦收发;
- 线程安全: 多 goroutine 并发访问时不发生数据竞争;
- map 并发方案: 互斥锁、`sync.Map` 与分片锁;
- 同步原语: channel、mutex、RWMutex、atomic、context、WaitGroup;

## 有缓冲与无缓冲 channel 有什么区别？

| 类型 | 创建 | 发送完成条件 | 同步语义 |
| --- | --- | --- | --- |
| 无缓冲 | `make(chan T)` | 有接收者同时就绪 | 强同步交接，不存数据 |
| 有缓冲 | `make(chan T, n)` | 缓冲区未满 | 先入环形缓冲，异步解耦 |
| nil channel | `var ch chan T` | 永远阻塞 | 收发永久阻塞，关闭 panic |

```go
unbuffered := make(chan int)
buffered := make(chan int, 2)

buffered <- 1 // 缓冲未满，直接写入环形队列不阻塞
buffered <- 2
fmt.Println(<-buffered, <-buffered)
```

- 交接机制: 无缓冲 channel 缓冲区长度为 0，发送者直接把值拷给接收者或挂起;
- 阻塞条件: 有缓冲 channel 满时发送阻塞、空时接收阻塞;
- 关闭行为: 关闭后仍可读出残余缓冲值，读完返回零值与 `ok == false`，再发或重复关会 panic;

## channel 如何保证线程安全？

| 内部机制 | 作用 |
| --- | --- |
| `hchan.lock` 互斥锁 | 保护环形缓冲区、元素计数与收发等待队列 |
| `sendq` / `recvq` 队列 | 阻塞的 goroutine 在锁保护下入队休眠与唤醒 |
| happens-before 语义 | 发送完成先于对应接收完成，保证内存可见性 |
| 直接拷贝优化 | 接收者已在等待时，持锁直接写入目标栈跳过缓冲 |

```go
ch := make(chan int)
go func() { ch <- 1 }()
fmt.Println(<-ch) // 内部加锁并建立 happens-before 同步
```

- 实现原理: channel 底层 `hchan` 自带一把互斥锁，所有发送、接收与关闭都先加锁再改队列;
- 安全边界: channel 只保证“传递值”这一步并发安全，多发多收不会丢值或重复消费;
- 指针风险: 传递指针后若发送方继续修改同一对象，仍会与接收方产生数据竞争;
- 关闭约定: 应由发送方或统一协调者关闭，避免与并发发送冲突触发 panic;

## map 是线程安全的吗？

- 并发风险: 原生 map 非线程安全，并发读写会触发运行时 `fatal error` 且无法用 `recover` 捕获;
- 方案一: 用 `sync.Mutex` 或 `sync.RWMutex` 保护整张 map，通用且实现简单;
- 方案二: 用 `sync.Map`，内部以只读 `read` 表加可写 `dirty` 表分离，适合读多写少或键稳定场景;
- 方案三: 分片锁按 key 哈希拆成多张子 map 各自加锁，适合高并发写入降低锁竞争;
- 竞态检测: `go test -race ./...` 可在测试期捕获已执行路径上的数据竞争;

```go
var (
    mu sync.RWMutex
    m  = map[string]int{}
)

func Get(k string) int {
    mu.RLock()
    defer mu.RUnlock()
    return m[k]
}
```

## goroutine 之间有哪些通信方式？

| 方式 | 核心用途 | 典型场景 |
| --- | --- | --- |
| channel | 传递数据、事件与完成信号 | 生产者-消费者、任务分发 |
| Mutex / RWMutex | 互斥保护共享可变状态 | 内存缓存、复杂数据结构 |
| atomic | 无锁原子读写简单变量 | 计数器、状态标志位 |
| context | 跨调用链传递取消与超时 | 请求超时、级联退出 |
| WaitGroup | 等待一组 goroutine 结束 | 并发子任务汇聚 |

- 设计原则: 优先用 channel 传递数据所有权（通过通信共享内存），而非裸共享变量;
- 选型边界: 高频读写纯共享状态时，Mutex 或 atomic 比 channel 更直接且开销更低;
