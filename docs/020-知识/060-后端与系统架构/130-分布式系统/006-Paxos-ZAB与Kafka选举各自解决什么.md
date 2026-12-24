---
id: 23acf2d5-d8ea-4acc-8fd6-b69c2cdbf645
anki: true
---

# Paxos、ZAB 与 Kafka 的选举各自解决什么问题？

## 常见问题

- ZooKeeper 的 ZAB 算法与 Paxos 的区别是什么？
- 简述 Kafka 的选举过程
- 简述 ZooKeeper 选举机制

共识算法让多个副本安全地接受同一个决定；ZAB 和 Raft 把它用于有序日志复制。Kafka 里则要区分两类“选举”：控制器与分区 leader 影响元数据和副本可用性，消费组 leader 只负责分配消费分区。

## 共识是什么，为什么需要多数派？

- 是什么: 多个节点就同一个值达成一致，而且事后不能反悔;
- 多数派: 任意两个多数派必有交集，新决定绕不开旧决定;
- 代价: 每个决定要等多数回应，失去多数派就无法继续;

例如 5 个节点里两个多数派各有 3 人，至少重叠 3+3-5=1 人，所以旧决定不会被绕过。协调服务、元数据存储和选主常靠它保安全。

## Paxos 如何让一个值被安全选定？

- 角色: 提议者用递增提案号发起，接受者承诺后回应;
- 两轮: 先准备并取回可能已被接受的值，再请多数派接受;
- 安全: 已被接受的值会被更高编号提案沿用，不会选出两个值;

[Paxos Made Simple](https://doi.org/10.1145/568425.568398)（Lamport，2001）描述了这个过程。多个提议者争抢会拖慢进展，工程上常用稳定 leader 连续提议，即 Multi-Paxos 的思路；Raft 则把选主和日志复制写成更易理解的完整算法，见 [Ongaro 与 Ousterhout 的论文](https://www.usenix.org/conference/atc14/technical-sessions/presentation/ongaro)。

## ZAB 与 Paxos 有什么区别？

- 目标: ZAB 是原子广播协议，副本按同一顺序应用事务;
- 恢复: 选历史最新的候选当 leader，补齐日志后才服务;
- 广播: leader 排序写，多数副本确认提交，用 zxid 标顺序;

[ZooKeeper 内部说明](https://zookeeper.apache.org/doc/r3.9.5/zookeeperInternals.html)指出，ZAB 强调主备之间的有序广播与恢复同步。Paxos 常从“选定一个值”讲起，ZAB 则面向“按同一顺序复制一串事务”；两者都依赖多数派交接已确认的历史。细节可查 [ZAB 论文](https://doi.org/10.1109/DSN.2011.5958223)（2011）。

## ZooKeeper 和 Raft 的选举怎么进行？

- ZooKeeper: 多数票当选，zxid 最新者优先，其余跟随;
- Raft: 每任任期选一个 leader，日志更完整者优先获票;
- 共同前提: 当选者掌握最新已提交历史，否则可能丢决定;

[ZooKeeper Internals](https://zookeeper.apache.org/doc/r3.9.5/zookeeperInternals.html)要求 leader 见过所有 follower 中最高的 zxid，并获得多数服务器支持。Raft 用任期号区分新旧 leader，避免旧 leader 的过期消息被当成新决定。

## Kafka 有哪几类选举？

- 控制器: 管 broker 与副本状态，并分配分区 leader;
- 分区 leader: 负责分区读写，follower 向它拉取复制;
- 消费组 leader: 组内一个消费者负责分配消费分区;

消费组协调者是 broker 上的组件，负责管理组成员和提交位点，不参与数据复制。消费组 leader 也不是分区 leader，它只是协调消费者的分工，别把两套 leader 混为一谈。

## 分区 leader 失效后怎样安全换主？

- ISR: 与 leader 保持同步的副本，相当于接班资格名单;
- 流程: 控制器发现 leader 失联，从存活 ISR 选新 leader;
- 代价: 只从 ISR 选能保住已确认消息；放宽可能丢数据;

```mermaid
sequenceDiagram
  participant C as 控制器
  participant M as 元数据
  participant L as 原 leader
  participant F as ISR 副本
  Note over L: 失联或宕机
  C->>M: 查分区 ISR
  M-->>C: 存活同步副本
  C->>F: 指定新 leader
  C->>M: 记录新 leader
  Note over F: 新 leader 开始读写
```

读图要点：控制器只从存活 ISR 里挑接班人，并先查元数据再记录切换。

[Kafka 4.x 配置文档](https://kafka.apache.org/44/generated/topic_config.html)中，允许非 ISR 副本当选的 `unclean.leader.election.enable` 默认是 false，因为那等于拿可能丢失已确认消息来换可用。同步副本长期不足时，系统应拒写或告警，而不是假装成功。

## KRaft 怎样取代 ZooKeeper？

- 是什么: controller 用 Raft 复制元数据，并选出 leader;
- 不变: 业务数据仍由 broker 按 leader 与 follower 复制;
- 版本边界: Kafka 4.0 起仅支持 KRaft 模式;

[Kafka 4.x 升级文档](https://kafka.apache.org/44/getting-started/upgrade/)写明，ZooKeeper 模式已被移除，旧集群升级前必须先迁移到 KRaft。旧版“控制器靠 ZooKeeper 选”的说法只适用于解释历史系统，不能套到当前主版本上。
