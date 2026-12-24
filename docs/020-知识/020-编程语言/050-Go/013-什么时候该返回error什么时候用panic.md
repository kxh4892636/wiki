---
id: 5d43f75a-883d-40a8-93c9-790885487e0a
anki: true
---

# 什么时候该返回 error，什么时候才该用 panic？

## 常见问题

- Go语言中panic和recover的作用及使用场景是什么？
- panic 和 error 的区别是什么？
- 如何正确使用 recover？

把 error 当作可预期的失败结果，把 panic 当作程序出错的警报。前者交还调用方决定怎么处理，后者表示当前流程已无法按正常路径继续；recover 只在边界兜底，不应当作日常错误处理。

```mermaid
flowchart TD
  A["遇到一次失败"] --> B{"属于预期内、调用方可处理的失败?"}
  B -->|是| C["返回 error：调用方可重试、降级或包装"]
  B -->|否| D{"程序状态已不可信或无法继续?"}
  D -->|是| E["panic 暴露缺陷；边界 recover 记录并转成错误响应"]
  D -->|否| C
```

读图要点：先问调用方能不能把它当普通失败处理，再问继续运行是否危险；只有第二个问题也指向危险时，才让 panic 发生。

## error 和 panic 的本质区别是什么？

- error: 表示可预期的失败，nil 表示没有错误;
- 接口: error 是带 `Error() string` 方法的接口，可携带类型信息;
- 机制: error 是返回值，调用方决定处理、重试或上抛;
- panic: 终止正常控制流并展开栈，不是普通返回值;

规范对 error 的定义见 [Errors 一节](https://go.dev/ref/spec#Errors)。error 是接口，所以既能返回简单字符串错误，也能返回带类型和上下文的错误值。

## 哪些情况应该返回 error？

- 可预期失败: 文件不存在、网络超时、参数校验失败;
- 方式: 返回 error，让调用方重试、降级或提示用户;
- 包装: 用 `fmt.Errorf("...: %w", err)` 添加上下文;
- 检查: 用 `errors.Is` 判特定错误，`errors.As` 取类型;

官方 [Error Handling and Go](https://go.dev/blog/error-handling-and-go) 展示了把错误作为返回值逐层处理的写法。包装与判断是 Go 1.13 起的推荐用法，查错误时别只比较字符串。

```go
base := fs.ErrNotExist
wrapped := fmt.Errorf("load config: %w", base)
fmt.Println(errors.Is(wrapped, fs.ErrNotExist)) // true
fmt.Println(wrapped) // load config: file does not exist
```

读例要点：用 %w 包装后，原有错误仍留在链上，errors.Is 能穿过上下文找到它，而不是把整个错误压成一段字符串。

## 哪些情况适合 panic？

- 程序 bug: 不可能状态被触发、内部不变量被破坏;
- 启动前提: 包初始化缺少必需前提，无法继续可尽早失败;
- 运行时错误: 越界、空指针自动 panic，是缺陷信号;

## 为什么文件不存在、超时不该 panic？

- 误读: 把它们归为 panic，会逼调用方写 recover;
- 后果: 普通业务失败变成崩溃风险，难以重试与分层处理;
- 判据: 错误在预期内且调用方能处理时，就返回 error;

## 什么情况适合用 recover？

- 边界兜底: HTTP 请求或任务入口捕获意外 panic;
- 转换: API 边界把 panic 转成错误响应并记堆栈;
- 清理: defer 释放资源、解锁，无论是否 recover 都执行;
- 克制: 不要每层都 recover，吞掉 panic 会掩盖 bug;

## 怎样正确地 recover？

- 直接: 在 deferred 函数里直接调用 recover 并检查返回值;
- 记录: 至少记录 panic 值和堆栈，方便定位;
- 重抛: 处理不了的 bug，记录后重抛或返回错误;
- 范围: recover 只管当前 goroutine，其他 goroutine 要自己兜底;

## 为什么不能用 panic/recover 当 try-catch？

- 控制流: 正常失败用 panic 会绕过返回值，容易漏处理;
- 可读性: 错误路径藏在调用栈里，更难推理和测试;
- 官方取向: Go FAQ 认为不应把普通错误当异常;

[Go FAQ](https://go.dev/doc/faq) 说明 Go 用多返回值表达普通错误。异常机制只适合处理真正的意外情况，不该承担文件打不开这类常规分支。

## 库和框架的 API 应该怎么选？

- 库函数: 对可预期失败返回 error，不把 panic 当错误协议;
- 惯例: 标准库内部可用 panic，对外 API 仍返回显式 error;
- Must 约定: 构造或初始化函数遇到错误时 panic，把配置错误尽早暴露;

[Defer, Panic, and Recover](https://go.dev/blog/defer-panic-and-recover) 总结：Go 标准库的惯例是内部可使用 panic，但对外 API 仍给出显式 error 返回值。例如 [regexp.MustCompile](https://pkg.go.dev/regexp#MustCompile) 只在正则表达式语法无效、无法解析时 panic，并不判断某次匹配是否失败；对应的 `regexp.Compile` 返回解析错误。

## error 的 nil 判断有什么陷阱？

- 陷阱: error 是接口，返回空的 `*MyError` 会让 `err != nil` 为真;
- 做法: 没有错误时直接返回 nil，不返回类型化空指针;
- 检查: 用 `errors.Is` 判断包装错误，不靠字符串;

## 怎样判断该用哪一种？

- 问预期: 调用方能按普通失败处理吗？能就返回 error;
- 问继续: 状态已不可信、继续更危险吗？是才 panic;
- 问边界: 意外 panic 应在边界记录并兜底，不让它消失;
