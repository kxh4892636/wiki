---
id: 39d5230b-5e17-45e2-bb81-9e42efb37766
anki: true
---

# Go 的 WaitGroup 怎样等待任务，边界在哪？

## 常见问题

- Add、Done、Wait 怎样配合？
- 计数为 0 时，为什么 Add 必须抢在 Wait 前？
- WaitGroup 能收集子任务错误吗？

## 知识点清单

- 作用: 等待一组 goroutine 或任务完成;
- 计数: Add 加一，Done 减一，归零唤醒 Wait;
- 边界: 只等完成，不保护共享写入，也不收集错误。

## Add、Done 与 Wait 怎样配合？

- 顺序: 启动前 `Add(1)`，结束后 `Done()`;
- 等待: `Wait()` 阻塞到计数归零，再读结果;
- 归零: Done 次数须匹配 Add，计数变负会 panic;

```go
var wg sync.WaitGroup
for i := 0; i < 2; i++ {
    wg.Add(1)
    go func(id int) {
        defer wg.Done() // 退出时减计数
        work(id)
    }(i)
}
wg.Wait()
```

Wait 返回时能看到被等待任务在 Done 之前完成的写入；这种可见性由同步关系保证，但不表示任务之间其他共享数据自动互斥。

```mermaid
sequenceDiagram
  participant M as 主 goroutine
  participant W as WaitGroup
  participant G as 子 goroutine
  M->>W: Add(1)
  M->>G: go 启动任务
  M->>W: Wait() 阻塞
  G->>W: Done() 计数减一
  W-->>M: 计数归零，Wait 返回
```

读图：Add 在启动之前，Done 在任务退出路径上，Wait 等的是计数归零。

## 为什么 Add 不能放到 goroutine 里？

- 竞态: 先启动再等它 Add，Wait 可能见 0 提前返回;
- 规则: 计数为 0 时的正 Add 必须在 Wait 前;

## WaitGroup 不负责什么？

- 不保护数据: 只等完成，不保护任务间共享写入;
- 不收集错误: 返回值与错误不会自动回到启动者;
- 不可复制: 使用后不能按值复制，应通过指针传递;
- 复用: 上一组 Wait 全部返回后才能开始下一组;

需要返回值或错误时，另用结果 channel、任务结果结构或 error 组把结果传回。
