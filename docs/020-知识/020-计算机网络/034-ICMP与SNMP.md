---
id: 1bd9071d-af9e-478d-a667-0e38ba826f14
anki: true
---

# ICMP 与 SNMP 分别在网络诊断和管理中做什么？

## 常见问题

- ICMP
- SNMP 与网络管理框架
- SNMP 如何传递管理信息？

导语：ICMP 让主机和路由器报告转发异常、做连通探测；SNMP 让管理站读取或设置设备状态。一个偏网络层反馈，一个偏运维管理，不能互相替代。

## ICMP 报告哪些情况？

- 定位: 网络层控制报文，封装在 IP 中，本身不保证送达；
- 差错: 目的不可达、TTL 到期等，通知源主机转发失败；
- 查询: 回显请求与应答用于 ping；差错可被过滤或限速。

ICMPv4 原始报文见 [RFC 792](https://www.rfc-editor.org/rfc/rfc792.html)。ICMPv6 还支撑邻居发现与路径 MTU 发现，见 [RFC 4443](https://www.rfc-editor.org/rfc/rfc4443.html)。ping 不通不等于主机宕机。源抑制报文已正式弃用，见 [RFC 6633](https://www.rfc-editor.org/rfc/rfc6633.html)，不是现行拥塞控制手段。

## traceroute 怎样看到路径？

- 原理: 逐次增大跳数限制，让途中每跳回 ICMP 超时；
- 解读: 每行是相应跳与往返样本，最终到达目标；
- 假象: 星号可能是过滤或限速，尖峰可能来自控制面。

往返路径可不相同，负载分担也可能让各行不属于同一条流，因此不能把每次样本都当同一路径的精确延迟。

## SNMP 的管理框架由什么组成？

- 组成: 管理站、设备上的代理与管理信息库 MIB 分工；
- 对象: MIB 用层次化标识组织可查询或可设置的状态；
- 操作: Get 读、Set 写、Response 应答，设备可用 Trap 主动上报。

PDU 类型与处理规则见标准 [RFC 3416](https://www.rfc-editor.org/rfc/rfc3416.html)。轮询便于定期采集，Trap 异常时及时通知但可能丢失；Inform 类通知需要确认。

## SNMP 的安全边界在哪？

- SNMPv3: 可启用报文鉴别与加密保护管理通信；
- 旧版: v1、v2c 团体名不是强认证，别暴露到不可信网络；
- 实践: 限制管理来源、只读优先、日志审计并对接告警。

SNMPv3 鉴别与隐私机制见 [RFC 3414](https://www.rfc-editor.org/rfc/rfc3414.html)。高频率抓大表可能压垮管理面，采集周期要按设备能力定。

```mermaid
sequenceDiagram
    participant S as 源主机
    participant R1 as 路由器R1
    participant R2 as 路由器R2
    participant D as 目的主机
    S->>R1: 探测包 TTL=1
    R1-->>S: TTL 到期，回 ICMP 超时
    S->>R2: 探测包 TTL=2，经 R1 转发
    R2-->>S: TTL 到期，回 ICMP 超时
    S->>D: 探测包 TTL=3
    D-->>S: 到达目标，返回结束信号
    Note over S: 依次增大跳数限制并收集每跳来源
```

读图要点：中途路由器因跳数耗尽暴露身份，目标主机用端口不可达或回显等方式结束探测；不返回 ICMP 的节点会显示星号。
