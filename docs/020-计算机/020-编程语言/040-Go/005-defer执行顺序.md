---
id: 027b79ce-a72a-4a81-9f3a-2cb025024d62
anki: true
---

# Go 的 defer 执行顺序是什么？

## 常见问题

- 简述 defer 的执行顺序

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

- 作用域: defer 绑定整个函数, 循环内注册会堆到返回时执行;
- 条件注册: 未执行分支的 defer 不入栈, 返回也不跑;
- 陷阱: 循环里 defer 关文件推迟到函数结束, 会耗尽句柄;
- 性能: Go 1.14+ 确定次数 defer 用开放编码, 多数场景近零开销;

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

- 普通参数: 注册时立即计算实参值并拷贝保存;
- 接收者: 值接收者注册时拷贝, 指针接收者拷贝指针本身;
- 闭包: 按引用捕获外层变量, 弹出执行时才读当前值;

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

- 返回拆分: return expr 按赋值 → defer → 返回三步走;
- 具名: 返回变量在作用域内, defer 可读取并改写它;
- 匿名: 编译器生成临时返回槽, defer 改局部变量影响不到;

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

- 逆序: panic 时当前函数已注册的 defer 仍按 LIFO 执行;
- 未注册: panic 之后的语句和 defer 不执行;
- recover: 必须在 defer 函数体内直接调用才有效, 捕获后恢复返回;
