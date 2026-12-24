---
id: e0ca713b-0c65-432a-9e61-851b3739997b
anki: true
---

# redo、undo、binlog 各自保证什么？

## 常见问题

- 简述 MySQL 三种日志的使用场景
- 简述 undo log 和 redo log 的作用
- redo log 和 binlog 如何通过两阶段提交保证数据一致？
- MySQL 日志文件有哪几种？
- Redo Log 和 Binlog 有什么区别？

日志记的东西不同，解决的问题也不同：redo 保证已提交修改可恢复，undo 让失败能撤销并供旧版本读，binlog 为复制与时间点恢复保留事务变更。

## MySQL 的日志分为哪几类？

| 日志 | 归属 | 记什么、做什么 |
| --- | --- | --- |
| 错误日志 | Server | 启动、关闭、错误、警告等诊断信息 |
| 二进制日志 binlog | Server | 变更事件，用于复制与时间点恢复 |
| 慢查询日志 | Server | 超过时间阈值的 SQL，用于查找优化对象 |
| 中继日志 relay log | 从库 | 接收自源库的事件，供回放线程执行 |
| 重做日志 redo log | InnoDB | 数据页改动，崩溃恢复已提交事务 |
| 回滚日志 undo log | InnoDB | 修改前旧版本，回滚与一致性读 |

- 归属: 前四类是 MySQL Server 层日志，redo/undo 属 InnoDB;
- 用途: 复制与备份靠 binlog，实例崩溃恢复靠 redo;

## redo log 与 WAL 怎样保证持久性？

- WAL: 先顺序写 redo，再看时机把脏数据页刷回磁盘;
- 收益: 顺序追加比随机写页便宜，崩溃后重放已提交改动;
- 提交确认前按持久性配置刷日志，放宽可换性能但有丢失风险;

```text
示例：账户余额从 100 改为 80 并提交；redo 已按提交刷盘，但对应数据页还在内存。
此时断电重启，InnoDB 重放 redo 中已提交的页改动，余额仍是 80。
若事务尚未提交就崩溃，则不会按已提交事务重放，由 undo 或恢复逻辑撤销。
```

读例要点: 提交返回与数据页落盘是两件事；先持久化日志，把随机写数据页推迟到稍后，才能既快又不丢已提交修改。

WAL 即预写日志。redo 文件按 LSN 追加并在检查点前进后回收旧空间；它不是 binlog，也不记录 SQL 文本供从库重放。

## undo log 为什么既回滚又支撑快照？

- 回滚: 记录旧值，事务失败按 undo 撤销已做修改;
- 多版本: 更新 undo 留在版本链，供一致性读重建旧版;
- 清理: 没有快照再需要旧版后才可 purge;

插入 undo 只在回滚时需要，提交后可较快丢弃；更新 undo 还支撑一致性读，长事务会拖住它清理并撑大表空间。

## binlog 记什么，格式怎么取舍？

- 内容: Server 层变更事件，用于复制与时间点恢复;
- 格式: 行格式按行记变更更可靠但通常更大；语句格式更小但有主从不一致风险;
- 边界: 不记普通 SELECT 等不改数据的语句;

MySQL 8.4 默认采用行格式，提交时如何刷盘由持久性设置决定。两种日志职责不能混同：崩溃恢复引擎页用 redo，重放逻辑变更用 binlog。

## 错误日志与中继日志各管什么？

- 错误日志: 启动、关闭、运行期错误警告与诊断;
- 中继日志: 从库接收线程写入，再由回放线程执行;
- 归属: 两者都在 Server 层，中继日志只出现在从库;

## 两阶段提交为什么能把 redo 与 binlog 对齐？

- 问题: 两份日志分开写，中途崩溃可能一个有一笔另一个没有;
- 过程: redo 先进入准备，写并刷盘 binlog，再提交引擎事务;
- 恢复: 扫描 binlog，能匹配的完整事务补提交，缺失则回滚;

```mermaid
sequenceDiagram
    participant S as Server 层
    participant I as InnoDB
    participant B as binlog
    S->>I: 写入事务的 redo 并进入准备状态
    S->>B: 写入该事务的 binlog 并刷盘
    B-->>S: binlog 已完整落盘
    S->>I: 提交事务
    Note over S,I: 崩溃恢复按 binlog 是否完整，决定补提交或回滚
```

读图要点: 真正的提交分两步完成；binlog 完整是恢复时判定这笔事务能否保留的依据，从而让引擎与从库看到同一结果。

| 崩溃时点 | binlog 状态 | 重启后动作 |
| --- | --- | --- |
| binlog 未写完 | 缺这笔或不完整 | InnoDB 回滚，从库也没收到 |
| binlog 已落盘、引擎未提交 | 完整 | 依据 binlog 的 XID 补提交 |

InnoDB 内部两阶段提交默认启用。它只对齐引擎数据与 binlog，不等于主从强一致。

## 慢查询日志记录什么，边界在哪？

- 默认需显式开启；非管理语句执行时间达到阈值才会进入常规记录;
- 无索引查询若慢到阈值仍会记；额外开关才让未超时的无索引查询也有机会入日志;
- 还要满足检查行数门槛与限流；计时不含初始等锁，语句执行并释放锁后才写入;

核对：MySQL 8.4 手册的 [redo log](https://dev.mysql.com/doc/refman/8.4/en/innodb-redo-log.html)、[undo log](https://dev.mysql.com/doc/refman/8.4/en/innodb-undo-logs.html)、[二进制日志](https://dev.mysql.com/doc/refman/8.4/en/binary-log.html)、[日志格式](https://dev.mysql.com/doc/refman/8.4/en/binary-log-formats.html)、[错误日志](https://dev.mysql.com/doc/refman/8.4/en/error-log.html)、[慢查询日志](https://dev.mysql.com/doc/refman/8.4/en/slow-query-log.html)与[复制线程](https://dev.mysql.com/doc/refman/8.4/en/replication-threads.html)说明了具体机制。
