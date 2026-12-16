---
id: 6649bce9-6df9-45dd-9af9-d7ac2276c604
anki: true
---

# redo log、undo log 与 binlog 各解决什么问题？

## 常见问题

- 简述 MySQL 三种日志的使用场景
- 简述 undo log 和 redo log 的作用
- redo log 和 binlog 如何通过两阶段提交保证数据一致？

## 三种日志分别记什么？

| 日志 | 归属 | 内容 | 核心用途 |
| --- | --- | --- | --- |
| redo log | InnoDB | 数据页的物理改动 (某页偏移量改了什么) | 崩溃恢复、WAL 保障持久性 |
| undo log | InnoDB | 行的旧版本与反向逻辑操作 | 事务回滚、MVCC 版本链 |
| binlog | Server 层 | 语句或行级逻辑变更事件 | 主从复制、时间点恢复 (PITR)、订阅审计 |

- 归属: redo、undo 属 InnoDB, binlog 属 Server 层供所有引擎共用;
- 写入特点: redo 循环写固定复用, binlog 追加写满切新文件;
- 分工: redo 保已提交, undo 保未提交, binlog 保变更可重放;

## redo log 为什么能保证持久性？

- WAL 机制: 先顺序追加 redo 再异步刷脏页, 把随机写转成顺序写;
- 循环复用: 环形写入, 脏页刷盘后推进检查点, 旧日志可覆盖;
- 刷盘策略: `innodb_flush_log_at_trx_commit=1` 最安全, 0 或 2 换吞吐;
- 崩溃恢复: 重启重放检查点后的 redo, 补齐已提交未刷盘的数据页;
- 手册: 详见 [redo 日志](https://dev.mysql.com/doc/refman/8.0/en/innodb-redo-log.html);

## undo log 有什么用？

- 原子回滚: 事务失败或 `ROLLBACK` 时按 undo 逆操作恢复原值;
- 版本链: `DB_ROLL_PTR` 串联历史 undo, 供 MVCC 重建可见版本;
- 延迟清理: 提交后等无活跃 ReadView 时由 purge 线程回收;
- 长事务风险: 滞留旧快照阻止 purge, 导致 undo 表空间膨胀, 见 [文档](https://dev.mysql.com/doc/refman/8.0/en/innodb-undo-logs.html);

## binlog 记什么，有哪几种格式？

- 记录粒度: 以事务为边界在提交时整体写入, 未提交事务不进 binlog;
- 格式: `STATEMENT` 体积小但可能主从不一致, `ROW` 安全但大, `MIXED` 自动切;
- 刷盘控制: `sync_binlog=1` 提交即落盘, 与 redo 双 1 最安全;
- 使用场景: 主从复制、时间点恢复、Canal 订阅, 见 [二进制日志](https://dev.mysql.com/doc/refman/8.0/en/binary-log.html);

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

- 为什么需要: 让 redo 与 binlog 状态一致, 分开写崩溃会主从错位;
- 写 binlog 前崩溃: redo `prepared` 且 binlog 缺失, 用 undo 回滚;
- 写 binlog 后崩溃: redo `prepared` 且 binlog 完整, 直接补提交;
- 最终效果: 主库恢复结果与从库按 binlog 重放结果一致;
