---
id: 027b79ce-a72a-4a81-9f3a-2cb025024d62
anki: true
---

# Go 的 defer 执行顺序是什么？

## 常见问题

- 简述 defer 的执行顺序

## 知识点清单

- 延迟栈与 LIFO：defer 后注册先执行;
- 参数求值：实参在注册时求值并保存;
- 返回值：defer 在返回前可修改具名结果;
- panic 与 recover：展开时执行 defer 并清理;

## defer 按什么顺序执行？

- 是什么: defer 把函数调用压入延迟栈;
- 为什么用: 后进先出，适合按相反顺序释放资源;
- 什么时候用: 获取资源后立刻 defer，并保持短小;
- 边界: defer 绑定函数，循环中会累积;

```go
func f() {
    for i := 0; i < 2; i++ {
        defer fmt.Println(i)
    }
} // 输出: 1 → 0
```

## defer 的参数什么时候求值？

- 实参: 在 defer 语句执行时求值并保存;
- 闭包: 捕获外部变量，退出时读取最新值;
- 接收者: 值接收者复制，指针接收者共享状态;
- 怎么选: 要快照就传值，要最新状态用闭包;

```go
func f() {
    x := 1
    defer fmt.Println(x)              // 注册时求值，打印 1
    x = 2
    defer func() { fmt.Println(x) }() // 闭包读最新值，打印 2
}
// 输出: 2 → 1（后注册先执行）
```

## defer 如何影响返回值？

```mermaid
flowchart LR
  A["1. 给返回值赋值"] --> B["2. 逆序执行 defer"]
  B --> C["3. 返回结果给调用方"]
```

- 返回顺序: 先写入返回值，再执行 defer;
- 具名返回值: defer 可读取并修改它;
- 非具名返回值: 改局部变量不影响返回结果;
- 什么时候谨慎: 隐式改写会隐藏控制流;

```go
func f() (n int) {
    defer func() { n++ }()
    return 1 // 实际返回 2
}
```

## panic 时 defer 怎么执行？

- 栈展开: panic 时已注册的 defer 逆序执行;
- recover: 仅在 defer 中直接调用有效，未恢复则传播;
- 用途: recover 适合请求最外层兜底;
- 什么时候不用: 可预期失败返回 error;

```go
func f() {
    defer fmt.Println("first")
    defer func() { fmt.Println("recover:", recover()) }()
    panic("boom")
}
// 输出: recover: boom → first，panic 被捕获后正常返回
```
