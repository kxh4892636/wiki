---
id: 5cfdd006-7b84-49c7-b287-2b46bbf52fa7
anki: true
---

# Go 的 channel 如何用于并发，共享数据又该如何保护？

## 常见问题

- 有缓存的管道和没有缓存的管道区别是什么？
- Channels 怎么保证线程安全？
- Maps 是线程安全的吗？怎么解决它的并发安全问题？
- Golang 的协程通信方式有哪些？

## 知识点清单

- 无缓冲 channel：发送与接收必须会合;
- 有缓冲 channel：队列解耦快慢，满时形成背压（backpressure）;
- happens-before：发送先于对应接收完成;
- 关闭规则：发送方关闭，接收完返回 ok=false;
- map 并发：普通 map 不安全，用锁或 sync.Map;
- 协作：channel、锁、atomic、context、WaitGroup;

## 有缓冲和无缓冲 channel 有什么区别？

- 无缓冲: 发送等到有人收，接收等到有人发;
- 有缓冲: 未满即可发送完成，非空即可接收;
- 背压: 满时发送阻塞，空时接收阻塞;
- 容量: 只是暂存上限，不是并发上限;

## channel 怎样保证线程安全，边界在哪？

- 是什么: 内部同步保护队列，并发收发不会损坏数据;
- happens-before: 发送方的写入对接收方可见;
- 边界: 传指针后继续改原对象，照样数据竞争;

```go
p := &User{Name: "a"}
ch <- p      // 只传指针
p.Name = "b" // 接收方同时读写同一对象，仍是数据竞争
```

## channel 由谁关闭，关闭后怎样？

- 规则: 发送方关闭；重复关闭或关后发送会 panic;
- 之后: 缓冲值仍可读完，随后返回零值与 ok=false;
- nil channel: 收发永久阻塞，关闭会 panic;
- 何时关闭: 发送方用它广播结束，并非每个都要关闭;

```go
ch := make(chan int, 1)
ch <- 1
close(ch)
v, ok := <-ch // v=1, ok=true
v, ok = <-ch  // v=0, ok=false
```

## map 是线程安全的吗？怎么保护？

- 默认: 并发读写普通 map 会 fatal error，不能 recover;
- 互斥锁: sync.Mutex 最通用，读多写少可用 RWMutex;
- sync.Map: 适合读多写少或键集不相交，不是默认替代;
- 分片锁: 按 key 拆锁降竞争，但遍历与扩容更复杂;

## goroutine 之间有哪些通信协作方式？

| 方式 | 干什么的 | 什么时候用、注意什么 |
| --- | --- | --- |
| channel | 传值、事件与背压 | 生产者消费者、流水线；管好排队与生命周期 |
| Mutex/RWMutex | 保护共享可变状态 | 多 goroutine 改同一 map；注意锁竞争 |
| sync/atomic | 简单变量的原子读写 | 计数器与标志位；复合不变量仍需锁 |
| context | 传播取消与截止时间 | 请求超时与级联退出；不传普通业务参数 |
| sync.WaitGroup | 等待一组 goroutine 结束 | 汇聚子任务；不负责取消与收集错误 |

- 怎么选: 传数据用 channel，护共享状态用锁或原子操作;
- 原则: channel 内部也要同步，不会让并发变免费;
