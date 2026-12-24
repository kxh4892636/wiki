---
id: bbfc3522-f451-4839-b6d8-475f4664d15d
anki: true
---

# Go 的 Once 保证什么，为什么不是重试？

## 常见问题

- sync.Once 保证只执行一次还是成功一次？
- 初始化函数 panic 后还会重试吗？
- 为什么说“最多一次”不等于“成功一次”？

## 知识点清单

- Once.Do: 同一实例上 f 只执行一次，其他调用等待;
- 失败: f panic 也算已返回，后续 Do 不再执行;
- 适用: 一次性初始化，不负责失败重试;

## Once.Do 的并发保证是什么？

- 单次: 同一 Once 首次 Do 执行 f，后续不再执行;
- 等待: f 返回前的其他 Do 会等待，之后可见其写入;
- 边界: 只对同一实例有效，不同 Once 各自执行一次;

```go
var once sync.Once
var config string
func loadConfig() {
    once.Do(func() { config = expensiveLoad() })
}
// 并发调用 loadConfig：expensiveLoad 只执行一次
```

```mermaid
flowchart TB
  N["未执行"] -->|"首个 Do"| R["执行 f"]
  W["并发 Do"] -->|"等待 f 返回"| R
  R -->|"f 返回或 panic"| D["标记已完成"]
  D -->|"后续 Do 直接返回"| X["不再调用 f"]
```

读图：自上而下看，无论 f 正常返回还是 panic，完成标记都会落下，后续 Do 不再调用 f。

## 为什么说“最多一次”不等于“成功一次”？

- 失败不重试: f 内报错或提前返回，Do 下次不再调用;
- panic: f panic 后 Do 视为已返回，后续直接返回;
- 设计: 需要失败重试时改用显式状态、锁或重试逻辑;
- 半成品: f 中途失败未回滚，后续可能看到不完整状态;

Go 1.21 起提供的 OnceFunc、OnceValue 等包装器也延续一次性语义：f panic 时后续调用重放同一 panic，而不是重新尝试。

## 使用 Once 有哪些坑？

- 递归死锁: f 内再次调用同一 Once.Do 会等待自己;
- 不可复制: 使用后不能再按值复制，应通过指针传递;
- 后续修改: 初始化可见不等于只读，再修改仍需同步;
- 失败设计: 需要回滚或重试时，不应把全部工作塞进一次 Do;

依据：[sync.Once](https://pkg.go.dev/sync#Once)。
