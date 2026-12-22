---
id: b3ce3a03-77b0-41a6-8706-a710adbd9bf3
anki: true
---

# Context.Value 适合传什么，有哪些注意事项？

## 常见问题

- Context.Value的使用场景和注意事项是什么？

## 知识点清单

- 用途: 跨 API 或进程边界传请求作用域元数据;
- 反例: 业务必选参数用显式形参，不藏进 Context;
- 键: 必须可比，用自定义类型避免跨包碰撞，通常不导出;
- 注意: 值宜多 G 只读共享，查找随嵌套变慢;

## Context.Value 到底是什么？

- 定位: `WithValue` 派生新上下文附一个键值对，原节点不变;
- 读取: `ctx.Value(key)` 查不到返回 nil，同键结果不变;
- 共享: Go 1.27 [context 文档](https://pkg.go.dev/context)说明 Context 可多 G 同用、Value 随请求只读传播;

## 适合传哪些数据？

- 原则: 只放请求作用域、跨 API 也需要的通用元数据;
- 例子: 链路追踪 ID、请求 ID、认证主体、客户端地址;
- 日志: 各层统一取 trace ID 打日志或注入下游头;
- 判据: 业务缺它无法正确运行，就应作显式参数或字段;

## 为什么不能传业务必选参数？

- 隐蔽: 签名看不出依赖，读代码难知函数需要什么输入;
- 类型弱: 取出是 `any` 要断言，拼错或类型不对运行期才失败;
- 边界: 订单号、连接等业务依赖要显式传，追踪 ID 才是元数据;

## 键应该怎样设计？

- 可比: 键必须可比较，不能用切片、map 或函数作键;
- 防冲突: 别直接用 string 或 int，跨包容易同名覆盖;
- 做法: 自定义类型，常用未导出类型配未导出键变量;
- 依据: 文档建议键不用内置类型，由定义包提供安全访问器;

## 自定义键和访问器怎么写？

- 定义: 常用未导出空结构体类型作键，包外难以构造同名值;
- 封装: 暴露 WithTraceID 与 TraceID，把断言收在函数内;
- 收益: 调用方不接触裸 key，也不必重复写类型断言;

```go
type traceKey struct{}

func WithTraceID(ctx context.Context, id string) context.Context {
    return context.WithValue(ctx, traceKey{}, id)
}

func TraceID(ctx context.Context) string {
    id, _ := ctx.Value(traceKey{}).(string)
    return id
}
```

## 值为什么最好只读？

- 上下文只读: WithValue 不改旧节点，只在当前派生链加一层;
- 值本身: 存入引用或可变对象时，库不会替你深拷贝;
- 风险: 多 G 共享同一 map 或 struct 并修改，会产生数据竞争;
- 做法: 放不可变值或基础类型；可变状态要明确归属并同步;

## 性能和嵌套要注意什么？

- 查找: Go 1.27 [源码](https://go.dev/src/context/context.go)里每层包装父上下文，`Value` 沿父链向上找;
- 成本: 嵌套越深查找越久，别把大量字段逐个塞成长链;
- 做法: 一组相关字段封装成只读结构体存一次，或只留少量键;

```mermaid
flowchart TB
    Cur["ctx.Value(traceKey)"] --> V2["最外层 valueCtx：userKey → alice"]
    V2 -->|"键不匹配，继续向父找"| V1["父 valueCtx：traceKey → t-42"]
    V1 --> Root["Background：没有更多父节点"]
```

读图要点：自上而下看，查找从最外层沿父链逐层回溯到 Background；值随派生链包住父节点，嵌套越深越慢。

## 常见坑还有哪些？

- nil 值: 键不存在返回 nil，存入值也可能是 nil，需区分就带 bool;
- 遮蔽: 子节点给同键设新值只影响该子树，父和兄弟不受影响;
- 安全: 追踪与身份信息会传到下游，别把机密打印进日志;
- 边界: context 不管访问控制、重试或校验，别当全局缓存或配置中心;

## 相关

- [044 Context 怎样取消或超时？](029-Context怎样取消操作或设置超时.md) — 生命周期控制
- [031 Goroutine 之间如何通信？](016-Goroutine之间如何通信.md) — 请求元数据怎样传递