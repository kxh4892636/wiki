---
id: aa224f4d-e57a-4a3f-b7d1-2dd910004beb
anki: true
---

# 读写 nil Channel 会发生什么，有什么用途？

## 常见问题

- 对值为nil的channel读取会发生什么？

## 知识点清单

- 是什么: channel 的零值，声明后未初始化就是 nil;
- 收发: 发送和接收都永久阻塞，永远不会就绪;
- 关闭: 关闭 nil 通道会触发 panic，不是阻塞;
- 用途: 在 select 中置 nil 可动态禁用分支;

## nil Channel 到底是什么？

- 定义: `var ch chan int` 零值未初始化就是 nil;
- 状态: nil 没有缓冲区，也没有可交接的对象;
- 边界: 它和已关闭通道不同，两者行为不能混用;

## 读写 nil Channel 会怎样？

- 接收: `<-ch` 永久阻塞，不会返回零值或 false;
- 发送: `ch <- v` 同样永久阻塞，不会 panic;
- 关闭: `close(ch)` panic，见 [Go 规范](https://go.dev/ref/spec);
- 范围: 其他 G 能跑时只是滞留，全部睡死才报全局死锁;

## 和已关闭的 Channel 有什么区别？

- 已关闭接收: 取完存量后立即返回零值和 false，不阻塞;
- nil 接收: 永远不会就绪，没有值可取也没有结束标志;
- 发送与关闭: 已关闭通道发送 panic；nil 发送阻塞，关 nil 也 panic;

```mermaid
flowchart LR
    A["channel 状态"] --> B["nil：未初始化"]
    A --> C["已初始化：未关闭"]
    A --> D["已关闭"]
    B --> B1["发送或接收：永久阻塞"]
    B --> B2["close：panic"]
    D --> D1["发送或再 close：panic"]
    D --> D2["接收：先取存量，耗尽后得零值和 false"]
    C --> C1["按容量与双方就绪情况交接或阻塞"]
```

读图要点：nil 的收发永不就绪，已关闭通道的接收却会立即返回；同样是没数据，行为完全不同。

## 为什么设计成永久阻塞？

- 零值可用: 未初始化通道有明确语义，不必为零值特判;
- 动态分支: 永不就绪可禁用，让 select 增减等待对象;
- 一致性: 阻塞而不是报错，是语言规范定义的收发规则;

## 怎样用 nil 禁用 select 分支？

- 做法: 某个输入已读完时，把本地通道变量设为 nil;
- 效果: 后续 select 不再等它，其他就绪分支照常选中;
- 收尾: 全为 nil 且无 default 时会永久阻塞，要留退出路径;

```go
for ch1 != nil || ch2 != nil {
    select {
    case v, ok := <-ch1:
        if !ok { ch1 = nil; continue }
        use(v)
    case v, ok := <-ch2:
        if !ok { ch2 = nil; continue }
        use(v)
    }
}
```

## default 分支和 nil 是什么关系？

- default: 无 case 就绪时立刻执行，nil 分支也算未就绪;
- 忙等: 循环里对 nil 用 default 会不停空转烧 CPU;
- 误判: default 只说明通信此刻未就绪，不能判断是否 nil;

## 怎样避免误用？

- 初始化: 需要通信用 `make` 创建，别把零值当已建通道传;
- 检查: 先判 `ch != nil` 能防误用，但不保证不会久等;
- 设计: 长期等待配取消或超时，只想试一次可用 default;

## 相关

- [037 Channel 关闭后会怎样？](022-Channel关闭后会怎样.md) — 已关闭通道的行为
- [040 Select 怎样选择？](025-Select怎样选择就绪的Channel.md) — nil 分支与多路等待