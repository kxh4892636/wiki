---
id: 94375053-9c21-4c7e-ac60-cc9266cc601c
anki: true
---

# TCP Keepalive 和 HTTP Keep-Alive 有什么区别？

## 常见问题

- TCPKeepalive和HTTPKeep-Alive的区别？

导语：名字相近，职责不同：TCP Keepalive 查空闲连接是否还活着，HTTP 持久连接负责复用连接。

## TCP Keepalive 解决什么问题？

- 定位: TCP 层的可选探测机制，用于发现空闲连接是否失效；
- 方式: 空闲到阈值后发不带应用数据的探测段，期待对端响应；
- 边界: 它不复用请求；探测没有响应也不必然说明应用已宕机。

[RFC 9293 §3.8.4（2022）](https://www.rfc-editor.org/rfc/rfc9293.html) 规定：实现可选，但默认必须关闭，空闲间隔默认不得少于两小时。

## HTTP Keep-Alive 解决什么问题？

- 定位: 复用同一条 TCP 连接发送多次 HTTP 请求响应；
- 收益: 省去重复 TCP 握手与慢启动，有 TLS 也省握手；
- 关闭: 可用 `Connection: close` 或空闲超时等策略；

HTTP/1.1 默认持久连接，HTTP/1.0 默认关闭；规范称持久连接，Keep-Alive 是历史头值。见 [RFC 9112 §9.3（2022）](https://www.rfc-editor.org/rfc/rfc9112.html)。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器
    Note over C,S: 已建立 TCP（以及可选 TLS）
    C->>S: HTTP 请求 1
    S->>C: HTTP 响应 1
    C->>S: HTTP 请求 2（复用同一连接）
    S->>C: HTTP 响应 2
    Note over C,S: 空闲达到 TCP Keepalive 阈值
    C->>S: TCP 探测段（无新的 HTTP 请求）
    S->>C: TCP ACK
```
读图：前两组请求响应是 HTTP 持久连接在复用同一条 TCP 连接；最下面的探测段才是 TCP Keepalive，它不携带新的 HTTP 请求，只确认空闲连接还活着。

## 两者核心区别是什么？

| 维度 | TCP Keepalive | HTTP 持久连接 |
| --- | --- | --- |
| 层次 | 传输层 TCP | 应用层 HTTP |
| 目的 | 探测空闲连接是否存活 | 复用连接减少握手开销 |
| 触发 | 空闲达到阈值后由内核探测 | 请求响应完成后决定继续复用 |
| 管理 | socket 选项与内核参数 | 客户端、服务器或代理配置 |
| 时长 | RFC 默认不少于两小时 | 无统一值，由应用或代理配置 |


## 默认值有哪些容易记错？

- RFC: Keepalive 默认关闭，空闲间隔默认至少两小时；
- Linux: 开启后空闲 7200 秒探测，每 75 秒一次、最多 9 次；
- 提醒: 数值可被应用覆盖，不是协议保证的故障发现时间。

Linux 默认值见[内核文档 ip-sysctl](https://docs.kernel.org/networking/ip-sysctl.html)（2026-12 查阅）；socket 需开启 `SO_KEEPALIVE` 才会发送探测。

调小探测间隔或次数并不能缩短约两小时的空闲等待；要更快发现失联，应调小空闲阈值或加应用层心跳。

## 它们怎么协同？

- 依赖: HTTP 复用要求底层 TCP 连接仍然存在；
- 空闲: 页面久无请求时，TCP 看它只是一条空闲连接；
- 顺序: 通常 HTTP 超时先关，TCP Keepalive 是慢兜底；
- 中间设备: NAT 或代理可能提前回收空闲映射；

## 容易踩哪些坑？

- 误区: HTTP Keep-Alive 不会定期发探测包；
- 排障: 连接偶发重置，先查空闲超时、代理与对端关闭策略；
- 重试: 断开后自动重试只对幂等请求安全，POST 要幂等键；
- 调参: 缩短 `tcp_keepalive_*` 更快发现失联，也增流量；
