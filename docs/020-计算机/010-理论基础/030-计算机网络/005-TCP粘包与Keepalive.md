---
id: de5a44d1-0242-4c24-8333-54e7776b8388
anki: true
---

# TCP 粘包、拆包与 Keepalive 是什么？

## 常见问题

- 什么是 TCP 粘包和拆包？
- 如何解决 TCP 粘包和拆包？
- TCP 的 keepalive 了解吗？说一说它和 HTTP 的 keepalive 的区别？

## 概念索引

- 粘包: 多条应用消息被合并读出或合并成一个 TCP 段;
- 拆包: 一条应用消息被拆成多个 TCP 段分次读出;
- 字节流: TCP 只保证字节顺序，不保留应用消息边界;
- 长度前缀: 报文头先写消息体长度，再按长度读取载荷;
- TCP keepalive: 运输层内核探测空闲对端是否存活;
- HTTP keepalive: 应用层复用同一条 TCP 连接收发多次请求;

## 粘包与拆包如何产生？

```text
应用写入: "hello" + "world"
TCP 读到: "helloworld"        ← 粘包
应用写入: "hello world"
TCP 读到: "hello" + " world"  ← 拆包
```

- 根本原因: TCP 面向字节流，只保证字节有序到达，不记录每次 `write` 的边界;
- 发送合并: Nagle 算法或发送缓冲区积压会把多次小写入拼进同一个 TCP 段;
- 发送拆分: 单条消息大于 MSS 或剩余发送窗口时会被切分成多个 TCP 段;
- 接收不定长: 接收方一次 `read` 只返回当前缓冲区已有字节，可能是半条、一条或多条消息;
- 问题归属: 粘包与拆包不是 TCP 缺陷，而是应用层未定义消息边界导致的解析问题;

## 如何解决粘包与拆包？

| 方案 | 做法 | 适用场景 |
| --- | --- | --- |
| 长度前缀 | 固定字节头写消息体长度，先读长度再读 payload | 二进制协议、RPC、自定义长连接 |
| 分隔符 | 用换行符或特定字符切分消息（如 `\r\n`） | 文本协议、Redis RESP、日志流 |
| 固定长度 | 每条消息定长，不足补齐 | 简单定长二进制记录 |
| 自描述边界 | 协议本身带完整边界（如 HTTP `Content-Length` / `chunked`） | 通用 Web API |

```text
长度前缀协议:
+--------+------------------+
| length |      payload     |
+--------+------------------+
读流程: 先读 4 字节 length → 循环读满 length 字节 payload
```

- 长度前缀要点: 需约定字节序（通常大端）并校验最大包长，防止恶意大包打爆内存;
- 分隔符要点: 若消息正文可能含分隔符，必须设计转义机制;
- 编码原则: 接收端永远用循环缓冲拼包，不能假设一次 `read` 就是完整一条消息;

## TCP keepalive 是什么？

- 机制: 连接长期空闲时，内核定时向对端发探测包以确认连接是否仍存活;
- 开启方式: 默认关闭，需在 socket 上设置 `SO_KEEPALIVE` 开启;
- Linux 默认参数: 空闲 7200 秒后发起探测，每隔 75 秒探一次，连续 9 次无响应判定断开;
- 核心作用: 清理因断电、拔网线或进程僵死残留的半开死连接，释放内核句柄;
- 局限与调参: 默认 2 小时过长，可通过 `tcp_keepalive_time`、`tcp_keepalive_intvl`、`tcp_keepalive_probes` 缩短;

```text
空闲 7200s → 探测 1 → 75s → 探测 2 → ... → 9 次失败 → 关闭连接
```

## HTTP keepalive 是什么？

- 机制: 在同一条 TCP 连接上串行发送多次 HTTP 请求与响应，避免反复建连;
- 版本差异: HTTP/1.0 需显式带 `Connection: keep-alive`，HTTP/1.1 默认开启持久连接;
- 关闭与超时: 任一方带 `Connection: close` 关闭，服务端可用 `Keep-Alive: timeout=5, max=100` 告知保活策略;
- 收益与权衡: 省去重复三次握手与慢启动延迟，但服务端需设空闲超时防止连接堆积;

```http
GET /a HTTP/1.1
Host: example.com
Connection: keep-alive

HTTP/1.1 200 OK
Content-Length: 2

ok
```

## 两者有什么区别？

| 项 | TCP keepalive | HTTP keepalive |
| --- | --- | --- |
| 所在层次 | 运输层（操作系统内核） | 应用层（HTTP 协议） |
| 核心目的 | 探测死连接、保活与清理 | 复用连接、减少握手开销 |
| 默认状态 | 默认关闭，需 `SO_KEEPALIVE` | HTTP/1.1 默认开启 |
| 控制方式 | 内核参数与 socket 选项 | `Connection` / `Keep-Alive` 报文头 |
| 能否互替 | 不能替代 HTTP 复用 | 不能替代存活探测 |

- 一句话区分: TCP keepalive 管“这条连接是不是已经死了”，HTTP keepalive 管“这条连接能不能继续发下一个请求”;
- 生产实践: 业务长连接需靠应用层心跳快速判活，不能只依赖默认周期过长的 TCP keepalive;
