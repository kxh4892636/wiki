---
id: 027b79ce-a72a-4a81-9f3a-2cb025024d62
anki: true
---

# Go 的 defer 执行顺序是什么？

## 常见问题

- 简述 defer 的执行顺序

## 概念索引

- 延迟栈: 当前函数注册的 defer 按后进先出（LIFO）顺序执行;
- 求值时机: defer 参数与接收者在注册时求值，闭包外层变量在执行时读取;
- 返回三步: `return` 拆为返回值赋值、执行 defer、函数真正返回三步;
- 具名返回值: 属于函数作用域变量，可被 defer 读取并修改;
- panic 展开: 触发 panic 后逆序执行已注册 defer，`recover` 仅在 defer 内生效;

## defer 按什么顺序执行？

```go
func order() {
    defer fmt.Println("first registered")
    defer fmt.Println("second registered")
    defer fmt.Println("third registered")
    fmt.Println("body")
}
// 输出: body → third registered → second registered → first registered
```

| 步骤 | 行为 |
| --- | --- |
| 注册 | 执行到 defer 时压入当前函数的延迟栈 |
| 函数返回前 | 正常 return 或 panic 时从栈顶依次弹出执行 |
| 执行顺序 | LIFO，后注册先执行 |

- 作用域绑定: defer 绑定整个函数而非代码块，循环内注册会堆到函数返回时才逐一执行;
- 条件注册: 未执行到的分支里的 defer 不会入栈，返回时也不会运行;
- 性能实现: Go 1.14 起对确定次数的 defer 采用开放编码（open-coded），多数场景近零开销;

## 参数在什么时候求值？

```go
func main() {
    n := 1
    defer fmt.Println(n)          // 注册时立刻求值为 1
    defer func() { fmt.Println(n) }() // 执行时读取闭包的最新值 2
    n = 2
}
// 依次输出: 2、1
```

- 普通参数: 注册 defer 时立即计算实参值并拷贝保存;
- 方法接收者: 值接收者在注册时拷贝，指针接收者拷贝指针本身;
- 闭包捕获: 闭包按引用捕获外层变量，真正弹出执行时才读取当前值;

## defer 如何影响返回值？

```go
func unnamed() int {
    n := 5
    defer func() { n++ }()
    return n // 返回值已先拷贝为 5，修改局部变量 n 不影响结果 → 返回 5
}

func named() (n int) {
    defer func() { n++ }()
    return 5 // 先给具名返回值 n 赋 5，再执行 defer 令 n++ → 返回 6
}
```

```mermaid
flowchart LR
  A["1. 给返回值赋值"] --> B["2. 逆序执行 defer 栈"]
  B --> C["3. RET 返回调用方"]
```

- 返回拆分: Go 的 `return expr` 不是原子操作，固定按“赋值 → defer → 返回”三步走;
- 具名返回值: 返回变量有名字且在函数作用域内，defer 可直接读取并改写它;
- 匿名返回值: 编译器生成临时返回槽，赋值完成后 defer 改局部变量已影响不到返回槽;

## panic 时 defer 按什么顺序执行？

```go
func safe() {
    defer fmt.Println("1: 外层后执行")
    defer func() {
        if r := recover(); r != nil {
            fmt.Println("2: 先捕获", r)
        }
    }()
    panic("boom")
}
// 输出: 2: 先捕获 boom → 1: 外层后执行
```

- 逆序触发: 发生 panic 时，当前函数已注册的 defer 仍按 LIFO 顺序依次执行;
- 未注册不跑: panic 之后的语句（含其后的 defer）不会执行;
- recover 规则: `recover()` 必须在 defer 函数体内直接调用才有效，捕获后恢复正常返回流程;
