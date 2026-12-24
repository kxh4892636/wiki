---
id: 32ce4cb1-c87b-4cd6-a46f-96a65a47587d
anki: true
---

# defer 什么时候执行，为什么能修改返回值？

## 常见问题

- Go里 defer 语句的执行顺序是怎样的？
- defer 的作用和使用场景是什么？
- defer 能修改函数的返回值吗？
- 在 for 循环里使用 defer 会有什么问题？怎么解决？

defer 把一次函数或方法调用推迟到外层函数返回前执行。多个 defer 后进先出；实参在注册时就求值；它能改写具名返回值，却不会让循环里的资源每轮自动释放。

## defer 的基本顺序是什么？

- 规则: defer 把调用推迟到外层函数返回前执行;
- 顺序: 多个 defer 按后进先出执行，像栈一样;
- 时机: 正常返回、到达函数末尾或本 goroutine panic 时触发;

```go
for i := 0; i < 3; i++ { defer fmt.Print(i) }
fmt.Print("end|") // 输出 end|210
```

规范见 [Go 规范的 Defer statements](https://go.dev/ref/spec#Defer_statements)。它们发生在外层函数把结果交还调用方之前。

```mermaid
flowchart TB
  D0["注册 defer 0"] --> D1["注册 defer 1"]
  D1 --> D2["注册 defer 2"]
  D2 -->|函数返回前开始弹出| E2["执行 defer 2"]
  E2 --> E1["执行 defer 1"]
  E1 --> E0["执行 defer 0"]
```

读图要点：注册顺序与执行顺序相反，所以循环里依次注册 0、1、2，最终打印 2、1、0。

## 实参在什么时候求值？

- 注册时: defer 执行时，函数值和实参已求值并保存;
- 例子: `x := 1; defer fmt.Println(x); x = 2` 打印 1;
- 接收者: 方法接收者也在这时确定，不是返回时才查找;

## 为什么 defer 能修改具名返回值？

- 过程: return 先给结果赋值，再执行 defer，最后返回;
- 具名: defer 闭包能访问并修改这个名字，结果会跟着变;
- 匿名: 返回表达式已复制到临时结果，改局部变量不影响它;

```go
func triple() (r int) {
    defer func() { r *= 7 }()
    return 6 // 返回 42
}
func plain() int {
    r := 1
    defer func() { r = 99 }()
    return r // 返回 1
}
```

```mermaid
sequenceDiagram
    participant C as 调用方
    participant F as 函数 triple
    participant R as 具名结果 r
    participant D as defer 闭包
    C->>F: 调用 triple()
    F->>R: return 6，先把 r 赋为 6
    F->>D: 返回前执行已注册的 defer
    D->>R: r *= 7，得到 42
    F-->>C: 返回最终值 42
```

读图要点：defer 插在结果赋值与真正返回之间，因此它能改写具名结果 r；匿名返回值没有这个名字可供修改。

## defer 为什么能保证资源释放？

- 场景: 打开文件后 `defer f.Close()`，加锁后 `defer mu.Unlock()`;
- 收益: 正常返回和 panic 展开都执行 defer，减少漏释放;
- 边界: defer 只在所属函数退出时运行，不是进程退出时;

## 为什么循环里直接 defer 有风险？

- 作用域: defer 属于外层函数，不属于某次循环迭代;
- 后果: 每轮都注册新调用，资源要到函数返回才释放;
- 风险: 循环很大时可能耗尽文件描述符、连接或让锁迟迟不释放;

## 循环中应该怎么写？

- 拆函数: 每轮资源操作交给独立函数，让它的 defer 每轮执行;
- 显式关闭: 也可每轮手动关闭并查错，不把 defer 留给循环;
- 收益: 提前返回时，本轮资源也能被释放;

```go
for _, name := range files {
    if err := handle(name); err != nil { return err }
}
func handle(name string) error {
    f, err := os.Open(name)
    if err != nil { return err }
    defer f.Close()
    // 使用 f
    return nil
}
```

## Go 1.22 对循环里的变量改了什么？

- 旧版: 循环变量只有一份，闭包捕获它时可能都读到末值;
- 新版: 该包所在模块的 go 行 ≥ 1.22 时，由 for/range 自身用 `:=` 声明的循环变量每轮都是新变量;
- 例外: 循环外先声明、循环头用 `=` 赋值的变量仍只有一份，闭包会共享末值;
- 不变: defer 仍等到外层函数返回，实参快照也不变;

见 [Go 1.22 发布说明](https://go.dev/doc/go1.22) 与 [loopvar 说明](https://go.dev/wiki/LoopvarExperiment)。想让闭包在不同版本都捕获当轮的值，可显式把值作为参数传给匿名函数：`defer func(v T) { ... }(v)`。

## 哪些情况不会执行 defer？

- os.Exit: 立即终止进程，未运行的 defer 不执行;
- 提醒: `os.Exit` 前要先释放资源，别指望 defer;

[os.Exit 文档](https://pkg.go.dev/os#Exit) 明确说明程序立即终止且不运行 deferred functions。遇到直接退出的库调用时要先核对它是否最终调用了 `os.Exit`。

## 常见误读有哪些？

- 误读: defer 在 return 之后; 实际在结果赋值后、返回前;
- 误读: 实参等到执行时才求值; 实际注册时就求值;
- 误读: Go 1.22 后循环里的 defer 每轮执行; 实际仍累积到返回;
