---
id: b4a0fe24-b6c9-472b-91c6-d14d10a6058f
anki: true
---

# panic 和 recover 怎样传播与恢复？

## 常见问题

- 多层defer中发生panic时，defer还会执行吗？
- Go语言中panic和recover的作用及使用场景是什么？
- recover 为什么只能在 defer 函数中使用？
- panic 会跨 goroutine 传播吗？

panic 终止正常流程并沿调用栈展开，途中逆序执行已注册的 defer。recover 只能在发生 panic 的同一个 goroutine 里、由 deferred 函数直接调用，才能停止传播并让所在函数返回给调用方。

## panic 发生后执行流程是什么？

- 触发: `panic(v)` 或运行时错误停止当前函数正常执行;
- 展开: 逆序执行已注册 defer，沿调用栈向外传播;
- 结果: 无人 recover 则程序终止并打印堆栈;

官方说明见 [Go 规范的 Handling panics](https://go.dev/ref/spec#Handling_panics) 与 [Defer, Panic, and Recover](https://go.dev/blog/defer-panic-and-recover)。panic 的值可以是任意类型，不要求实现 error。

```mermaid
sequenceDiagram
    participant C as 调用方
    participant F as 函数 f
    participant D as defer 函数
    C->>F: 调用 f()
    F->>F: panic boom，停止正常执行
    F->>D: 栈展开，逆序执行已注册 defer
    D-->>F: recover() 取回 boom，停止传播
    Note over F: panic 后的语句不再执行，更早的 defer 仍会运行
    F-->>C: 正常返回，具名结果可被改写
```

读图要点：panic 先把控制权交给栈上的 defer，直接调用 recover 才能截住它，恢复后返回的是调用方而不是 panic 的下一行。

## 多层 defer 在 panic 时还会执行吗？

- 会: 栈展开时，已注册的 defer 按后进先出执行;
- 例子: 先后 defer A、B、C，panic 后执行 C、B、A;
- 边界: 只执行已注册的 defer，尚未执行到的语句不算;

## 如果某个 defer 又发生 panic 会怎样？

- 同层传播: B 未被内部恢复时，在剩余 defer 间传播;
- 内部恢复: B 被该 defer 内部 recover，原 A 继续展开;
- 外层恢复: B 未被内部恢复，外层 recover 得 B;

按注册顺序先写负责 recover 的 defer，再写会在执行时 panic B 的 defer。由于后进先出，后写者先运行并抛出 B；若 B 未被它自己的 defer 恢复，随后先写的 defer 才调用 recover，取到 B。规范说明：只有 deferred 函数正常返回、不再引发新 panic 时，recover 才能停止传播。

```mermaid
flowchart TD
  A["panic A 开始展开"] --> B["后注册的 defer 先执行"]
  B --> C["它又 panic B，先判断能否被内部恢复"]
  C --> D{"B 被该 defer 内部 recover?"}
  D -->|是，B 停止| E["原 panic A 继续展开"]
  D -->|否| F{"更早注册的 defer recover?"}
  F -->|是| G["recover 得到 B，停止传播"]
  F -->|否| H["程序终止，最终报告 B"]
  E --> I{"更早注册的 defer recover?"}
  I -->|是| J["recover 得到 A，停止传播"]
  I -->|否| K["程序终止，报告 A"]
```

读图要点：后注册者先执行并抛出 B；B 未被它自己的 defer 恢复时，更早注册的外层 defer 随后 recover 才看到 B。若 B 在内部已被恢复，原 panic A 仍会继续展开，外层 recover 看到的是 A。

## recover 为什么必须直接写在 defer 函数里？

- 作用: 停止本 goroutine 的 panicking，并取回 panic 值;
- 条件: 由当前 deferred 函数直接调用才有效;
- 间接: 经 helper 调用 recover 返回 nil，抓不到 panic;
- 正常: 没有 panic 时 recover 返回 nil;

```go
defer func() {
    if r := recover(); r != nil { // 直接调用才有效
        log.Println("recovered:", r)
    }
}()
```

裸写 `defer recover()` 只是延迟调用 recover，抓不到这次 panic；要像上面那样在延迟函数体内调用。

## recover 之后程序从哪里继续？

- 停止: deferred 函数中 recover 返回非 nil，panic 序列停止;
- 返回: 发生 panic 的函数不再复活，而是返回调用方;
- 结果: 未具名结果通常为零值，defer 可改具名返回值;
- 剩余: 该函数更早的 defer 继续执行，然后返回;

```go
func safe() (r int) {
    defer func() { if recover() != nil { r = 7 } }()
    panic("boom")
    r = 99
    return r // 实际返回 7
}
```

## panic(nil) 时 recover 会返回什么？

- 现行: Go 1.21 起 `panic(nil)` 转为 `*runtime.PanicNilError`;
- 结果: 由 deferred 函数直接调用时，recover 保证返回非 nil;
- 兼容: 旧 go 行模块或显式的兼容开关才会保留返回 nil 的旧行为;

见 [Go 1.21 发布说明](https://go.dev/doc/go1.21)。因此判断是否发生 panic 可看 `recover() != nil`，但旧代码在恢复后用 `r == nil` 判断可能误读。

## panic 会跨 goroutine 传播吗？

- 不跨: panic 只在所属 goroutine 的调用链展开;
- 兜底: 子 goroutine 要自行 recover;
- 后果: 任一 goroutine 的 panic 未恢复，进程终止;

```go
go func() {
    defer func() { if r := recover(); r != nil { log.Println(r) } }()
    work()
}()
```

每个子 goroutine 都必须像这样在自己的延迟函数体内直接调用 recover；裸写 `defer recover()` 不会截住它。

## 哪些错误不该靠 recover 兜底？

- 可预期失败: 文件不存在、超时、参数错误应返回 error;
- 适用: recover 在请求或任务边界兜底，防进程崩溃;
- 限制: recover 只处理 panic，不掩盖越界等 bug;

## 常见误读有哪些？

- 误读: 任意函数调用 recover 都能捕获; 只有 defer 直接调用有效;
- 误读: recover 后从 panic 下一行继续; 实际返回调用方;
- 误读: 本 goroutine 的 recover 能保护其他 goroutine;
