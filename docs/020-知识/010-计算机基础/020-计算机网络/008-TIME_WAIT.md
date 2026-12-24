---
id: 3d0bf48f-cfe5-4fc2-b121-a479e299c155
anki: true
---

# TIME_WAIT 为什么要等 2MSL，连接太多时该查什么？

## 常见问题

- TIME_WAIT状态的作用？

导语：TIME_WAIT 是主动关闭方发出最后 ACK 后的等待；它是协议保护，不是必然的故障。

## TIME_WAIT 在哪里出现？

- 触发: 主动关闭方收到 FIN 并回最后 ACK 后进入；
- 顺序: 通常只有主动方等待；被动方收到 ACK 即关闭；
- 特例: 双方同时关闭时，两边都可能进入 TIME_WAIT。

状态规则见 [RFC 9293 §3.6（2022）](https://www.rfc-editor.org/rfc/rfc9293.html)。

## 要等多久？

- 规范: 主动关闭方必须等待 2MSL；
- MSL: RFC 取 2 分钟，是工程选择，可修改；
- Linux: 主线内核等待约 60 秒，不是 RFC 的 120 秒；
- 提醒: `tcp_fin_timeout` 管孤儿 FIN_WAIT_2，不是 TIME_WAIT。

Linux 源码见 [include/net/tcp.h](https://github.com/torvalds/linux/blob/master/include/net/tcp.h)，参数含义见[内核文档 ip-sysctl](https://docs.kernel.org/networking/ip-sysctl.html)（2026-12 查阅）。

例：按 RFC 的工程取值 MSL=2 分钟，2MSL 就是 4 分钟；Linux 主线内核则直接等待约 60 秒，所以不要把 120 秒当成所有系统的实际时长。

## 为什么要等 2MSL？

- 保 ACK: 最后 ACK 丢了，对端会重传 FIN，本端还能再回 ACK；
- 防串包: 同一四元组快速复用连接时，旧延迟报文可能混入新连接；
- 两倍: 去程和可能的回程各留一个最大报文寿命，让旧包过期。

```mermaid
sequenceDiagram
    participant A as 主动关闭方 A
    participant B as 被动关闭方 B
    A->>B: ACK=1, ack=w+1（最后 ACK 丢失）
    Note over A: 进入 TIME-WAIT，等待 2MSL
    B->>A: FIN=1, ACK=1（超时重传 FIN）
    A->>B: ACK=1, ack=w+1（再次确认）
    Note over B: 收到 ACK 后 CLOSED
    Note over A: 2MSL 到期后 CLOSED
```
读图：TIME-WAIT 让主动方在最后 ACK 丢失时仍能接住对端重传的 FIN 并再次确认；被动方收到 ACK 就能关闭，不需要陪着等 2MSL。

例：一条短连接刚关闭时，旧连接的延迟报文仍可能在网络中；若立刻用同一四元组建立新连接，旧报文可能被误认成新连接的数据，所以先等旧报文超过最大寿命再复用。

## 它是在等待释放资源吗？

- 不是: TIME_WAIT 期间连接控制块与端口占用仍保留；
- 目的: 等待保护关闭过程与旧报文隔离，不是清理资源的倒计时；
- 误读: 看到 TIME_WAIT 占用上升不等于内存泄漏。

## 连接太多该查什么？

- 归属: 谁先主动关闭谁进入，客户端和服务器都可能；
- 症状: 高并发出向短连接可能耗尽本地临时端口；
- 排查: 先分方向：出向端口被占，还是被动方 CLOSE-WAIT 堆积；
- 纠偏: 大量 TIME_WAIT 本身不是故障，是短连接频繁关闭的代价。

## 工程上怎么减少或复用？

- 首选: 用长连接、连接池或 HTTP 持久连接，减少频繁关闭；
- Linux: `tcp_tw_reuse` 文档默认值为 2，仅回环复用；
- 监听: `SO_REUSEADDR` 主要帮助服务重启后重新绑定，不等于消灭 TIME_WAIT；
- 停用: `tcp_tw_recycle` 在 Linux 4.12 已移除，不要照旧文章开启。

`tcp_tw_reuse` 可在协议安全时把 TIME_WAIT 复用于新的出向连接，内核文档建议未经专家建议不要改；移除提交见 [Linux 4396e46](https://github.com/torvalds/linux/commit/4396e46187ca5070219b81773c4e65088dac50cc)。
