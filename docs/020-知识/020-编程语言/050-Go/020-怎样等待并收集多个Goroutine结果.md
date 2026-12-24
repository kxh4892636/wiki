---
id: b76b19f0-afb6-4735-b2d5-15457cfb135f
anki: true
---

# 怎样等待并收集多个 Goroutine 的结果，并对应回任务？

## 常见问题

- 如何等待并收集多个并发goroutine的执行结果？

## 知识点清单

- 三件事: 等全部完成、收集结果、把结果认回任务，还要处理错误;
- 切片: 预分配后按下标各写一格，等待后可保序;
- 通道: 结果带任务 ID 发送，支持乱序完成与流式收集;
- errgroup: 汇总首个错误并联动取消，不自动限并发;

## 先确定需要什么保证？

- 完成方式: 要全部完成才继续，还是按完成先后流式处理;
- 归属: 结果靠任务 ID 或固定下标对应，不能靠返回先后猜;
- 错误: 要先收集所有错误，还是首个失败就取消其余任务;

## WaitGroup 加预分配切片怎么做？

- 分配: 先创建长度等于任务数的切片，每个结果有固定槽位;
- 写入: 每个 G 只写自己的下标，槽位互不重叠，无需加锁;
- 读取: `Wait` 返回后统一遍历，结果顺序与输入顺序一致;
- 禁忌: 多 G 同时 `append` 同一片或写 map 仍需同步;

```go
results := make([]int, len(tasks))
var wg sync.WaitGroup
for i := range tasks {
    wg.Add(1)
    go func(i int) {
        defer wg.Done()
        results[i] = run(tasks[i])
    }(i)
}
wg.Wait()
```

## 用通道收集结果怎么做？

- 信封: 把任务 ID、值、错误放进结构体一起发送;
- 启动: 先 Add(n) 再启动 worker；另起协程 Wait 后 close(ch);
- 并行: range 与发送、Wait 并行；全部发送结束后再 close;
- 缓冲: 只暂缓阻塞；无缓冲或缓冲满时，发送必须等接收，否则卡住无法 Done;
- 结束: 所有发送者 Done 后 close，range 排空缓冲才退出;
- 顺序: 交付的是发送交接顺序，不是计算完成顺序；先算完可能晚发送，要保序按 ID 重排;

```mermaid
sequenceDiagram
    participant M as 主 Goroutine
    participant W as worker 组
    participant Ch as 结果通道
    participant C as 关闭协程
    M->>W: 先 Add(n)，再启动全部 worker
    M->>C: 同时启动：Wait 返回后 close(ch)
    Note over C: 阻塞等待所有 worker Done
    par 主流程立刻接收
        M->>Ch: range 持续等待结果
    and worker 发送后报告完成
        W->>Ch: 发送信封：任务 ID、结果、错误
        Note over W,Ch: 无接收者且无空位时阻塞在此
        Ch-->>W: 被接收或入缓冲后，发送返回
        W->>C: wg.Done() 记一次完成
    end
    C->>Ch: 全部 Done 后 close(ch)
    Ch-->>M: 已缓冲结果排空后，range 退出
```

读图要点：先 Add 再启动；主流程的 range 与 worker 发送、关闭协程的 Wait 必须并行，缓冲只暂缓阻塞，全部 Done 后 close，range 排空才退出。

## 需要按任务 ID 写进 map 怎么办？

- 普通 map: 无同步并发写是数据竞争，可能 fatal 也可能漏检，见 [067](038-并发访问普通map为什么会崩溃如何保证安全.md);
- 锁: 用互斥锁包住写操作，或让单个收集者从结果通道写 map;
- 简化: 任务数固定且编号稠密时优先切片，避开锁与哈希开销;

## errgroup 适合什么场景？

- 用途: 任一子任务失败就通知其余停止，用 errgroup.WithContext 联动取消;
- 边界: 取消需任务检查 ctx；不自动限并发或强杀慢任务，Wait 等全部返回;
- 依据: 行为见 [errgroup 文档](https://pkg.go.dev/golang.org/x/sync/errgroup)，2026-12-23 核对;

## 错误和取消还有哪些坑？

- 错误归属: 各结果带自己的错误；只取首错用 errgroup，否则自行汇总;
- panic: G 内未恢复的 panic 会终止进程，需隔离时在任务边界恢复并转为错误;
- 取消: 发取消只通知；结果发送也要感知取消，避免晚到阻塞;

## 相关

- [033 协程池怎样限额？](018-协程池怎样限制并发数.md) — worker 与队列的设计
- [044 Context 怎样取消？](029-Context怎样取消操作或设置超时.md) — 取消如何传播