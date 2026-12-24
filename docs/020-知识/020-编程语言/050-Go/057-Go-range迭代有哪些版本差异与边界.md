---
id: 6e3fa220-fc20-429b-b062-0f5dfa998cb2
anki: true
---

# Go 的 range 迭代有哪些版本差异与边界？

## 常见问题

- Go 1.22 的循环变量语义改了什么？
- range 遍历 slice 时改 `v` 为什么没改原元素？
- range 能遍历哪些类型？

## 知识点清单

- 取值: 集合给下标或键与值副本，string 给 rune;
- 版本: Go 1.22 起 `:=` 声明的迭代变量每轮新建;
- 扩展: Go 1.22 可 range 整数，1.23 可 range 函数;

## range 遍历集合时给的是什么？

- slice 与 array: 返回下标与元素副本，改 v 不改原元素;
- 写回: 改元素须用下标，如 `nums[i] = v`;
- 取地址: `&v` 是循环变量的地址，不是元素地址;

```go
nums := []int{10, 20, 30}
for i, v := range nums {
    nums[i] = v * 10 // 通过下标写回原 slice
    v = -1           // 只改副本，对 nums 无影响
}
// nums 现在是 [100 200 300]

for i := range nums { _ = i }    // 只要下标
for _, v := range nums { _ = v } // 只要值
for range nums { }               // 都不要
```

range 还可作用于数组指针 `*[N]T`；遍历的是它指向的数组元素，规则与数组相同。

## map 遍历与 string 解码有哪些边界？

- map 顺序: 遍历顺序未规定，稳定输出先排序键;
- map 增删: 未到达的键被删会跳过，新增条目可能产出也可能漏;
- string: 给字节下标与 rune，非法 UTF-8 得 U+FFFD;

## channel 与整数也能 range 吗？

- channel: 收到关闭耗尽为止，nil 会永久阻塞;
- 整数: Go 1.22 起 range 5 依次得到 0 到 4;
- 边界: `n <= 0` 时零次迭代；Go 1.23 起还可 range 迭代函数;

```go
for i := range 3 { println(i) } // 0 1 2
```

可 range 的迭代器函数有三种签名：`func(func() bool)` 不产出值、`func(func(K) bool)` 产出单值、`func(func(K, V) bool)` 产出键值；每次调用 yield 产生一个迭代值。循环体正常完成并继续下一轮时 yield 返回 true；只有 break、return 或跳出循环的 goto 等提前退出时 yield 才返回 false。正常耗尽由生产者停止调用 yield 并直接返回，不是靠 yield 返回 false。

## Go 1.22 的循环变量到底改了什么？

- 新语义: go.mod 语言版本为 Go 1.22 或更高时生效;
- 旧问题: 旧版迭代共享一个变量，闭包可能都看到最后值;
- 仍注意: `=` 复用已有变量仍是旧行为;

```go
funcs := make([]func(), 0, 3)
for i := 0; i < 3; i++ {
    funcs = append(funcs, func() { print(i) })
}
for _, f := range funcs { f() } // Go 1.22+ 打印 012；旧语义是 222
```

```mermaid
flowchart LR
  subgraph OLD["旧语义：共享一个变量"]
    O1["第 1 轮 i"] --> OS["同一个 i"]
    O2["第 2 轮 i"] --> OS
    OS --> OR["闭包最终都读到末值"]
  end
  subgraph NEW["Go 1.22+：每轮新变量"]
    N1["第 1 轮 i 独立"] --> NR1["闭包保存 0"]
    N2["第 2 轮 i 独立"] --> NR2["闭包保存 1"]
  end
```

读图：闭包捕获的是变量；变量每轮是否新建，决定它看到旧值还是末值。

依据：[Go 1.22 发布说明](https://go.dev/doc/go1.22)、[LoopvarExperiment](https://go.dev/wiki/LoopvarExperiment)、[Go 1.23 发布说明](https://go.dev/doc/go1.23)。

