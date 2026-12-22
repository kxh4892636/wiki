---
id: a6da0336-932c-40f2-a528-3caf08f8de8d
anki: true
---

# Kitex 的调用模型、默认行为和治理配置有哪些工程边界？

## 常见问题

- Kitex 里有哪些对象，各管什么？
- 默认超时有哪些，为什么生产必须显式配置？
- 什么条件下才能用流式，流怎么结束？
- 使用框架时还有哪些容易误判的地方？

本篇按调用链理解 Kitex：IDL 生成契约与桩，Client 与 Server 装配选项，治理能力按需接入。默认值以官方文档为准，升级前按锁定版本复核。

## Kitex 里有哪些对象，各管什么？

```mermaid
flowchart TD
  A["IDL：定义服务、方法、消息"] --> B["生成代码：类型、编解码、Client 与 Handler 接口"]
  B --> C["Server：实现 Handler，用 NewServer 装配并 Run"]
  B --> D["Client：进程内建一次，可复用发起调用"]
  C <-->|"约定协议与元信息处理器"| D
```

- 读图：IDL 先生成类型与双端调用桩，Client 与 Server 再按同一契约通信。

- 生成物: `kitex_gen` 放类型、桩与编解码，不手改
- 选项: Server、Client 管生命周期；Call Option 只覆盖单次
- 边界: 中间件管公共逻辑，业务拒绝与系统错误分开

## 默认超时为什么容易踩坑？

- 连接超时默认 50ms，只管建连，不代表请求总耗时
- `RPCTimeout` 默认 0 不限时，生产必须按预算显式设置
- 服务端读写默认 5s，是网络等待，不是 Handler 总超时

依据见 Kitex [超时文档](https://www.cloudwego.io/zh/docs/kitex/tutorials/service-governance/timeout/)。非流式请求从 TTHeader 读到的 deadline 要开启 `WithEnableContextTimeout` 才写入服务端 context（v0.9.0+，官方文档）。

## 重试、熔断、限流默认开启吗？

- 业务重试默认关闭；建连失败因请求未发出默认可重试
- 熔断默认不开启，需注入 `WithCircuitBreaker` 等实现
- 示例默认错误率 50%、最小样本 200、冷却 10 秒，仍要调参

加抖动与总预算的判断见[重试笔记](011-什么情况下可以自动重试服务调用.md)。熔断状态与阈值取舍见[熔断笔记](012-限流熔断与降级如何配合.md)，依据分别见 [Kitex 重试](https://www.cloudwego.io/zh/docs/kitex/tutorials/service-governance/retry/) 与[熔断文档](https://www.cloudwego.io/zh/docs/kitex/tutorials/service-governance/circuitbreaker/)。

## 协议和连接怎样避免联调失败？

- Thrift 自 v0.13.0 默认 Framed，更早默认 PurePayload
- 普通 Protobuf 一元不等于标准 gRPC，互通要显式配置
- `MaxIdlePerAddress` 是空闲连接上限，不是并发硬上限

协议选择见 [Kitex 传输协议文档](https://www.cloudwego.io/zh/docs/kitex/tutorials/basic-feature/protocol/transport_protocol/)；连接池行为见[连接类型文档](https://www.cloudwego.io/zh/docs/kitex/tutorials/basic-feature/connection_type/)。该页对空闲超时默认值的示例与说明曾不一致，建议显式设置并按版本核对。

## 流式调用怎样开始和收尾？

- 生成代码需 `-streamx`；Protobuf 流式只能用 gRPC Streaming
- 客户端关发送方向后仍可接收；服务端读到正常 EOF 才收尾
- 常规 RPC 重试不适用于流式，断流续传要应用层设计

实现时用有限队列、明确取消与超时，结束时回收 goroutine、定时器和连接。选型判断见[流式接口笔记](021-流式接口如何选型与收尾.md)，依据见 [gRPC 核心概念](https://grpc.io/docs/what-is-grpc/core-concepts/)。

## 扩展和排障先查什么？

- 先分错误: 寻址、取连接、超时、熔断与业务状态
- RPCInfo 请求结束会回收复用，异步读取前必须先冻结
- `kitex-contrib` 独立维护，要固定版本矩阵并逐项验证

还有一个并发边界：请求和响应对象按调用独立，不跨 goroutine 共享修改，也不要为了省分配把已交给框架的对象缓存复用；并发写会在数据竞争、串数据与 `FastWrite`/`FastRead` panic 中暴露。
