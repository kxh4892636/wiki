---
id: 6649bce9-6df9-45dd-9af9-d7ac2276c604
anki: true
---

# redo log、undo log 与 binlog 各解决什么问题？

## 常见问题

- 简述 MySQL 三种日志的使用场景
- 简述 undo log 和 redo log 的作用
- redo log 和 binlog 如何通过两阶段提交保证数据一致？

## 概念索引

- redo log: 记录数据页改动的物理日志, 保证崩溃可恢复;
- undo log: 记录行的旧版本, 支撑事务回滚与 MVCC 快照读;
- binlog: Server 层逻辑变更日志, 用于主从复制与按时间点恢复;
- WAL: 先顺序写日志再异步刷数据页;
- 两阶段提交: 让 redo log 与 binlog 的提交状态保持一致;
- 崩溃恢复: 用 redo 补已提交的页, 用 undo 撤未提交的事务;

## 三种日志分别记什么？

| 日志 | 归属 | 内容 | 核心用途 |
| --- | --- | --- | --- |
| redo log | InnoDB | 数据页的物理改动 (某页偏移量改了什么) | 崩溃恢复、WAL 保障持久性 |
| undo log | InnoDB | 行的旧版本与反向逻辑操作 | 事务回滚、MVCC 版本链 |
| binlog | Server 层 | 语句或行级逻辑变更事件 | 主从复制、时间点恢复 (PITR)、订阅审计 |

- 归属差异: redo 与 undo 属于 InnoDB 引擎, binlog 属于 Server 层, 所有引擎共用;
- 写入特点: redo 循环写、空间固定复用, binlog 追加写、写满切新文件;
- 分工口诀: redo 保已提交不丢, undo 保未提交可撤, binlog 保历史变更可重放;

## redo log 为什么能保证持久性？

- WAL 机制: 修改缓冲池脏页前先顺序追加 redo, 把随机写盘转成顺序写盘;
- 循环复用: 日志文件环形写入, 脏页刷盘后推进检查点 (checkpoint), 之前日志即可覆盖;
- 刷盘策略: `innodb_flush_log_at_trx_commit` 设为 1 每次提交刷盘最安全, 0 或 2 用吞吐换可能丢 1 秒;
- 崩溃恢复: 实例重启时重放检查点之后的 redo 记录, 把已提交但未刷盘的数据页补齐;
- 版本与手册: 8.0.30 起改由 `innodb_redo_log_capacity` 统一管理容量, 详见 [redo 日志](https://dev.mysql.com/doc/refman/8.0/en/innodb-redo-log.html);

## undo log 有什么用？

- 原子回滚: 事务失败或执行 `ROLLBACK` 时, 按 undo 记录执行逆操作恢复原值;
- 版本链: 每行隐藏指针 `DB_ROLL_PTR` 串联历史 undo, 供 MVCC 快照读重建可见版本;
- 延迟清理: 事务提交后不能立刻删 undo, 要等不再有活跃 ReadView 依赖时由 purge 线程回收;
- 长事务风险: 长事务滞留旧快照会阻止 purge 回收, 导致 undo 表空间持续膨胀, 详见 [undo 日志](https://dev.mysql.com/doc/refman/8.0/en/innodb-undo-logs.html);

## binlog 记什么，有哪几种格式？

- 记录粒度: 以事务为边界在提交时整体写入, 未提交事务不进 binlog;
- 三种格式: `STATEMENT` 记 SQL 体积小但 `NOW()`/`UUID()` 可能主从不一致; `ROW` 记行前后镜像最安全但体积大; `MIXED` 自动切换;
- 刷盘控制: `sync_binlog=1` 每次提交强制同步落盘, 与 `innodb_flush_log_at_trx_commit=1` 并称双 1 最安全配置;
- 使用场景: 主从复制数据同步、备份加 binlog 按时间点恢复 (PITR)、Canal 订阅同步缓存或搜索, 见 [二进制日志](https://dev.mysql.com/doc/refman/8.0/en/binary-log.html);

## 两阶段提交怎么走？

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as MySQL Server
    participant E as InnoDB
    C->>S: COMMIT
    S->>E: prepare, 写 redo 并标记 prepared
    S->>S: 写 binlog 并刷盘
    S->>E: commit, redo 标记 committed
    S-->>C: 返回成功
```

- 为什么需要: redo 属引擎层、binlog 属 Server 层, 若分开写且中途崩溃, 主库数据与 binlog 就会错位;
- 崩在写 binlog 前: 重启见 redo 处于 `prepared` 且 binlog 缺失该事务, 直接用 undo 回滚;
- 崩在写 binlog 后: 重启见 redo 处于 `prepared` 且 binlog 完整包含该事务, 直接补提交;
- 最终效果: 无论崩溃发生在哪一步, 主库恢复结果与从库按 binlog 重放的结果完全一致;
