---
id: af498e3c-eb6a-472e-b8fb-34f459fe3a4d
anki: true
---

# Hertz 项目中代码生成、HTTP/2、优雅退出和客户端超时有哪些门槛？

## 常见问题

- `hz` 生成物哪些能改？
- HTTP/2 与优雅退出有哪些门槛？
- Hertz Client 的超时和重试怎么判断？
- 哪些扩展能力不应过早引入？

本篇聚焦工程接入的门槛与易错时序，不罗列全部注解和选项。版本行为以官方文档为准，升级时复核发布说明。

## hz 怎样管理生成物？

- `api.*` 注解声明方法、路径与字段参数来源
- 可改 Handler 与 `main.go`；model、router、router_gen 不手写
- 自定义路由写 `router.go`，重生成后审查 diff 并跑测试

注解写错可能生成错误绑定而不报错。用生成路由表加进程内请求测试验证，参考 [hz 使用文档](https://www.cloudwego.io/zh/docs/hertz/tutorials/toolkit/usage/)与[路由文档](https://www.cloudwego.io/zh/docs/hertz/tutorials/basic-feature/route/)。

## HTTP/2 为什么只开开关不生效？

- h2: TLS 开 ALPN，并向 Engine 注册 `h2` 工厂
- h2c: 明文开 `WithH2C(true)`，同样要注册协议工厂
- 不注册工厂会回退 HTTP/1.1；h2c 仅限受控内网

官方示例与工厂用法见 [Hertz HTTP2 文档](https://www.cloudwego.io/zh/docs/hertz/tutorials/third-party/protocol/http2/)。

## 优雅退出要注意哪些时序？

- v0.9.6 起 SIGTERM 等信号默认优雅退出，先摘流再关闭
- `OnShutdown` 并发且早于在途结束，只通知不要先关资源
- `Spin` 返回后再关数据库；退出等待默认 5s，要小于平台宽限期

依据见 [Hertz 优雅退出](https://www.cloudwego.io/zh/docs/hertz/tutorials/basic-feature/graceful-shutdown/)与 [Hooks 文档](https://www.cloudwego.io/zh/docs/hertz/tutorials/basic-feature/hooks/)。

## Hertz Client 的超时与重试怎么判断？

- `Acquire/Release` 必须配对，Client 进程内复用
- 只传 `ctx` 不等于配超时；官方文档读超时默认 0 不限
- 现行支持 `WithRetryConfig` 但默认关闭；对外 HTTP 可用，内部 RPC 优先 Kitex

超时、重试用例与默认值表见 [Hertz 客户端文档](https://www.cloudwego.io/zh/docs/hertz/tutorials/basic-feature/client/)。

## 扩展中间件怎样选得克制？

- JWT、sessions、cors、secure、监控等按需引入
- 中间件顺序会改变错误响应、跨域与压缩行为
- 每加一个依赖都要验证失败响应、响应头与退出
