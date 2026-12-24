---
id: 04162a79-8408-4010-8c97-8dd263ac9a0a
anki: true
---

# Go 的周期定时器 Ticker 有哪些边界？

## 常见问题

- `time.NewTicker` 怎样接收和停止心跳？
- 调用 Stop 后 ticker.C 会关闭吗？
- 接收方处理慢时会补发漏掉的 tick 吗？

## 知识点清单

- Ticker: 按周期发送时间，周期须大于 0;
- Stop: 停止后续 tick，但不关闭 channel;
- 丢 tick: 接收太慢时会调整间隔或丢 tick，不保证送达;

## Ticker 怎样创建、消费与停止？

- 创建: `NewTicker` 的周期须大于 0，否则 panic;
- 消费: 从 `t.C` 收到时间值，循环要有自己的退出条件;
- 停止: 不用时调 `t.Stop()`，但它不关闭 t.C;

```go
ticker := time.NewTicker(time.Second)
defer ticker.Stop()
for i := 0; i < 2; i++ {
    t := <-ticker.C
    println(t.String())
}
```

```mermaid
flowchart TB
  T["NewTicker(d)"] -->|"每隔 d 发送"| C["t.C 收到时间"]
  C --> W["处理任务"]
  T -->|"调用 Stop()"| S["停止后续 tick"]
  S -.->|"不关闭 channel"| N["t.C 仍等待，range 会阻塞"]
```

读图：自上而下看，Stop 只停发送，不关通道；要退出循环还得靠 select 或 break。

## 为什么 range ticker.C 可能永远不结束？

- 原因: Stop 不关闭 channel，range 会一直等;
- 退出: 用 select 监听退出信号，或计数后 break;
- 补充: 当前 Go 中不再引用的 Timer 或 Ticker 可被回收，但仍应在不需要时 Stop;

## 处理慢时会发生什么？

- 调整: 接收太慢时，ticker 调整间隔或丢 tick;
- 不补发: tick 不是可靠队列，丢的任务要另补偿;
- 解释: tick 只表示周期时刻已到，不保证每次处理都恰好一次;

## Ticker、Timer 与 time.After 怎么选？

- Ticker: 周期性触发，如心跳与状态轮询;
- After 与 Timer: 一次触发，配合 select 做单次超时;
- 语义: time 的定时器 channel 当前为无缓冲，不应靠 len 轮询判断就绪;
- 超时: select 超时不会自动取消后台任务，须显式 cancel;

```go
select {
case v := <-work:
    println(v)
case <-time.After(time.Second):
    cancel() // 超时后主动取消后台任务
}
```

依据：[time.Ticker](https://pkg.go.dev/time#Ticker)、[time.After](https://pkg.go.dev/time#After)。
