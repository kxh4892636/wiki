---
id: 7f846420-a960-453b-b8c2-c4fea5cc0390
anki: true
---

# 怎样用 Context 取消操作或设置超时？

## 常见问题

- Go语言中如何用context实现请求的超时或取消控制？

## 知识点清单

- 作用: 跨 API 边界传截止时间、取消信号与请求元数据;
- 派生: WithCancel 手动取消，Timeout/Deadline 设期限;
- 义务: defer cancel 释放资源，超时也要调;
- 边界: 取消是协作通知，不强杀也不回滚;

## Context 是什么？

- 定义: Go 1.27 [context 文档](https://pkg.go.dev/context)中的不变树节点，传取消与期限;
- 取消: `Done()` 返回通道，工作应停时该通道关闭;
- 查询: `Err()` 区分主动取消与超时两种原因;

## 该选哪个派生函数？

- 手动: `WithCancel(parent)` 返回子上下文和取消函数;
- 超时: `WithTimeout(parent, d)` 等价于 now+d 的截止;
- 截止: `WithDeadline(parent, t)` 取两者更早的期限;

## 为什么必须调用 cancel？

- 资源: cancel 释放子节点并停止定时器；不调可能留到自身期限或父取消;
- 例子: 父为 Background、子超时 1 秒时，子到期会自行取消；但提前结束仍应及时 cancel;
- 行为: CancelFunc 可并发调且幂等，但不等任务停;
- 异步: Done 关闭可能晚于 cancel 返回，清理未必已完成;

## 取消怎样沿树传播？

- 树: 子上下文挂在父下，父取消会取消全部后代;
- 子集: 取消某个子只影响它和后代，不影响父与兄弟;
- 时限: 父期限更早时继承；子先超时只结束该分支;
- 错误: Done 关闭后 Err 固定返回同一原因，未关时 nil;

```mermaid
flowchart TD
    P["父 Context"] --> A["子 A：WithTimeout"]
    P --> B["子 B：WithCancel"]
    A --> A1["查询数据库：接收 ctx"]
    A --> A2["调用下游 RPC：接收 ctx"]
    A -.->|"超时或 cancel：Done 关闭"| A1
    A -.-> A2
    B -.->|"单独取消只影响自己这一支"| B1["子 B 的后代结束"]
```

读图要点：取消沿父子树向下传播，父取消会关闭全部后代的 Done；某个子先超时或单独取消，只结束它那一支。

## 怎样让操作真正可取消？

- 向下传: 把 ctx 作首参传给支持它的网络与数据库调用;
- 显式等待: 阻塞逻辑在循环里监听 `ctx.Done()`;
- 返回原因: 选中取消分支就返回 `ctx.Err()`;

```go
ctx, cancel := context.WithTimeout(parent, 2*time.Second)
defer cancel()
select {
case res := <-work:
    return res, nil
case <-ctx.Done():
    return zero, ctx.Err()
}
```

## 最容易犯哪些错？

- 假中断: 新 G 跑慢活，select 只让调用方不等，G 还在跑;
- 修正: 让操作接受 ctx；不能中断就缓冲结果通道防泄漏;
- 远端: 超时只说明本端不等，不证明服务端停止，写操作要幂等;
- 忘记调用: 业务成功返回也要 defer cancel;

## 错误和重试怎么判断？

- 区分: `Canceled` 多来自上游取消，通常不重试;
- 超时: `DeadlineExceeded` 可预算内重试，但要幂等;
- 包装: 保留错误原因链，便于日志与判断;

## 相关

- [045 Context.Value](030-Context.Value适合传什么.md) — 只读请求元数据
- [039 Channel 死锁](024-Channel死锁怎样发生和避免.md) — 等待配上取消或超时