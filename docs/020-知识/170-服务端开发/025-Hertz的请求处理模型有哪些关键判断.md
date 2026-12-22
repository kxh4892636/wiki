---
id: 814b4c83-6f10-462e-b3de-f01edf86020b
anki: true
---

# Hertz 如何分发请求、复用上下文，并在绑定校验时避免误判？

## 常见问题

- Hertz 的 Engine 和 Handler 如何运作？
- `server.Default` 和 `server.New` 差在哪？
- 路由和绑定校验有哪些容易误判的地方？
- `RequestContext` 为什么不能带到后台协程？

本篇只留使用 Hertz 时影响判断的模型与默认行为；具体选项名和完整 API 以[官方文档](https://www.cloudwego.io/zh/docs/hertz/tutorials/basic-feature/engine/)与锁定版本为准。

## Hertz 的请求处理模型是什么？

```mermaid
flowchart TD
  R["请求到达 Engine"] --> M["全局中间件：可 c.Next 进入后续"]
  M --> G["组或路由中间件"]
  G --> H["Handler：取输入、调 Service、映射响应"]
  H --> O["响应写出：状态码与内容类型不再可变"]
```

- 读图：请求自上而下经过 Engine、中间件到 Handler，再写出响应。

- Hertz Engine 管路由、中间件与生命周期
- `hz` 读 IDL 的 HTTP 注解生成模型、路由与骨架
- Handler 只做协议翻译，业务规则与事务放 Service

## Default 与 New、路由有哪些默认行为？

- `Default` 自带 Recovery；`New` 无默认中间件，要自己挂
- 静态路由优先于命名参数，命名参数优先于通配
- 方法不匹配默认 404，需开启选项才返回 405

官方[配置参考](https://www.cloudwego.io/zh/docs/hertz/reference/config/)列出请求体默认上限 4MB、读与空闲超时默认 3min、`WithWriteTimeout` 默认不限。默认值较宽，应按接口设业务 deadline 与合理的大小边界。`Default` 的 Recovery 只保证 panic 恢复后返回 500，不承诺业务错误的 JSON 形状；要统一错误体，需自定义 Recovery 或错误处理中间件。

## RequestContext 为什么不能跨请求保留？

- 它来自对象池，请求结束会回收并重置
- 后台 goroutine 持有可能撞上别的请求，污染数据
- 后台用 `Copy()` 取副本，或改用标准 `context.Context`

并发共享还要看字段是否协程安全；官方[请求上下文文档](https://www.cloudwego.io/zh/docs/hertz/tutorials/basic-feature/context/)提醒多数 RequestContext 方法并非并发安全。

## 绑定与校验容易误判什么？

- `BindAndValidate` 先按标签绑定，再执行校验
- Go 的 `len` 对字符串按字节计，中文字符限长要转 rune
- 格式必填放绑定层，状态机与跨字段规则放 Service

具体标签优先级与自定义 binder 见[绑定与校验文档](https://www.cloudwego.io/zh/docs/hertz/tutorials/basic-feature/binding-and-validate/)。

## 中间件与响应有哪些坑？

- 洋葱顺序: 先注册先进入、后退出，`Next` 后读最终状态
- `Abort()` 只阻止后续 Handler，当前函数仍要 `return`
- 响应一旦写出不能再改状态，流式接口尤其如此
