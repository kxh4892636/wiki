---
id: f18b0f47-0433-4dfa-b695-70cf7c9e2bc8
anki: true
---

# new 和 make 有什么区别？

## 常见问题

- Go语言中new和make的区别是什么？分别用于什么场景？
- new([]int) 返回的指针能直接当切片用吗？

`new` 面向任意类型，创建一个零值变量并返回它的指针；`make` 只面向切片、map 和 channel，返回已完成类型特定初始化、可以直接使用的值。选择哪一个，取决于你要指针还是就绪对象。

## new 做什么？

- 定义: `new(T)` 创建零值变量，返回 `*T`;
- 例子: `new(int)` 返回 `*int`，指向的值为 0;
- 版本: Go 1.26 起 `new(x)` 可用表达式值初始化新变量;

`new(123)` 返回指向 `int` 值 123 的指针，`new(nil)` 不允许，见 [Go 1.26 发布说明](https://go.dev/doc/go1.26) 与 [规范的 Allocation 一节](https://go.dev/ref/spec#Allocation)。`new(S)` 指向字段全为零值的结构体。

## make 做什么？

- 范围: 只用于切片、map、channel 及对应类型参数;
- 返回: 返回已初始化的类型 `T` 值，不是指针;
- 切片: `make([]T, len, cap)` 设置长度与容量，元素为零值;
- map: `make(map[K]V)` 返回可写入的空 map;
- channel: `make(chan T)` 无缓冲，第二参数指定缓冲大小;

完整签名与限制见 [规范：创建切片、map 与 channel](https://go.dev/ref/spec#Making_slices_maps_and_channels)。对切片，长度不能大于容量；运行期长度或容量为负也会 panic。

```go
p := new(int)             // *int，*p == 0
q := new(42)              // *int，*q == 42（Go 1.26+）
s := make([]int, 2, 4)    // len=2，cap=4，元素全为 0
m := make(map[string]int) // 非 nil 的空 map，可以写入
fmt.Println(*p, *q, len(s), cap(s), m == nil) // 0 42 2 4 false
```

读例要点：new 的结果要解引用才能读到零值或初值；make 直接返回已就绪的切片或 map，可以立刻取长度、索引或写入。

## new 出来的变量一定在堆上吗？

- 误读: `new` 不等于一定分配在堆上;
- 事实: 放栈还是堆由编译器决定，规范只保证存在期;
- 同理: `make` 的结果若不逃逸，也可能放在栈上;

[Go FAQ](https://go.dev/doc/faq) 明确说存储位置由实现决定。理解语义时只需记住返回指针还是值；性能问题交给逃逸分析和基准测试。

## new 能创建切片、map 和 channel 吗？

- 切片: `new([]int)` 返回 `*[]int`，指向的切片是 nil;
- 用法: 可写 `*p = append(*p, 1)`，不能直接索引元素;
- map: 返回指向 nil map 的指针，写入前仍要 `make`;
- channel: 返回指向 nil channel 的指针，通信前仍要 `make`;

所以“`new` 不能用于引用类型”的说法不准确：它可以创建这些类型的指针，只是得到的是零值，不是初始化好的数据结构。

## 为什么 map 和 channel 通常必须 make？

- nil map: 可读、可删、可取长度，但写入会 panic;
- nil channel: 收发永久阻塞，关闭会 panic;
- 结论: 要立即写入或通信，就用 `make` 得到就绪对象;

## nil 切片为什么常常不用 make？

- 方便: nil 切片可 `append` 和 `range`，不必先 make;
- 选择: 需要预设长度或容量，或希望空切片非 nil 时才 make;
- 注意: `make([]int, 0)` 没有元素，`s[0]` 仍 panic;

## 三种引用类零值能否直接用？

| 类型 | nil 零值的行为 | 常见初始化 |
| --- | --- | --- |
| 切片 | 长度容量为 0；`append`、`range` 可用；索引越界 | `var s []T` 或 `make` |
| map | 读返回零值、`delete` 无操作；写入 panic | `make` 或字面量 |
| channel | 收发阻塞；关闭会 panic | `make` |

## 常见场景怎么选？

- 零值指针: 用 `new(T)`，结构体也可写 `&T{}`;
- 可选值指针: Go 1.26+ 用 `new(expr)` 直接包一个值;
- 就绪对象: 切片、map、channel 用 `make`;
- 例外: nil 切片能直接 append，不必多写 make;

## 最容易混淆的地方是什么？

- 误区: `new` 会顺便初始化底层数组或哈希表;
- 误区: `make` 返回指针;
- 误区: 初始化过的空切片可以随意索引;

前两个误区分别把零值和指针搞混了；第三个错在把“非 nil”当成“有元素”。能否索引只看长度是否大于下标，与是否 nil 无关。
