---
id: 9c4e704e-34c9-4613-9df7-36f5e1ecc52a
anki: true
---

# Go 的包变量与 init 按什么顺序初始化？

## 常见问题

- 同一个包被导入多次，init 会执行几次？
- 包变量初始化一定按源码书写顺序吗？
- init 中启动的 goroutine 会被等待吗？

## 知识点清单

- 顺序: 先被导入包，再本包变量，最后 init;
- init: 可多个、无参数无返回值、不能显式调用;
- 次数: 每个包只初始化一次，init 不等待 goroutine。

## 包变量按什么顺序初始化？

- 依赖优先: 先初始化初始化表达式依赖的变量;
- 声明顺序: 无依赖时按声明顺序，多文件顺序取决于呈现顺序;
- 组初始化: `var a, b = f()` 中 a、b 同步初始化;

依赖按词法引用传递：初始化表达式调用的函数体里引用了另一个包变量，也算依赖它；变量互相依赖成环则程序无效。

```go
var Limit = base + 1 // 依赖 base，先初始化 base
var base = 2
func init() { println(Limit) } // init 在变量之后运行，打印 3
```

```mermaid
flowchart LR
  A["初始化被导入的包"] --> B["按依赖初始化本包变量"]
  B --> C["按顺序执行所有 init"]
  C --> D["进入 main"]
```

读图：init 在包变量全部初始化之后执行，每个包只走一次。

## init 函数有哪些规则？

- 声明: `func init()` 无参无返回，可写多个;
- 调用: 不能显式调用或当作函数值，由运行时自动调用;
- 次数: 每个被导入的包只初始化一次，多包依赖它也不会重复;

## 跨文件顺序和 goroutine 有什么坑？

- 文件顺序: 规范按呈现顺序，词典序只是建议;
- go 工具: 通常按文件名字典序，别依赖文件名;
- goroutine: init 启动的 goroutine 不被等待;
- 建议: 复杂初始化放显式函数，便于返回错误;

依据：[Go 规范 · Package initialization](https://go.dev/ref/spec#Package_initialization)。
