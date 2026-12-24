---
id: 0f48a497-925b-47bc-9329-16bc28114527
anki: true
---

# InnoDB、MyISAM、MEMORY 与 ARCHIVE 怎么选？

## 常见问题

- MySQL中 InnoDB 和 MyISAM 的区别是什么？
- MySQL 有哪些常见的存储引擎？它们的区别是什么？
- MySQL的执行引擎有哪些？

存储引擎决定表怎样存、怎样加锁、能否回滚。MySQL 的 Server 层负责解析与优化，具体读写交给可插拔的引擎；多数在线业务只需要默认的 InnoDB。

## 存储引擎是什么，为什么能按表选？

- 职责: 引擎负责表的存储、索引组织、锁与事务能力;
- 分层: Server 层解析与优化 SQL，引擎负责取数写入;
- 选择: MySQL 可插拔，建表时用 ENGINE 指定，默认 InnoDB;

```mermaid
flowchart LR
  C[客户端 SQL] --> S[Server 层解析优化]
  S --> I[InnoDB 引擎]
  S --> M[MyISAM 引擎]
  S --> O[其他引擎]
  I --> F[表空间与日志文件]
  M --> F
```

读图要点: SQL 层共用，表数据与事务能力由所选引擎决定；并非所有发行版都编译同样的引擎。

## InnoDB 与 MyISAM 的核心区别是什么？

| 维度 | InnoDB | MyISAM |
| --- | --- | --- |
| 事务与恢复 | 支持 ACID、回滚与崩溃恢复 | 不支持事务 |
| 并发与锁 | 行级锁配 MVCC，读写较少互斥 | 表级锁，写会阻塞同表访问 |
| 索引组织 | 聚簇索引，叶子存整行 | 非聚簇，叶子存行地址 |
| 外键 | 支持 | 不支持 |

- 事务: InnoDB 支持提交回滚与崩溃恢复，MyISAM 不支持;
- 并发: InnoDB 行锁加 MVCC，MyISAM 表锁读写容易互等;
- 索引: InnoDB 主键聚簇，MyISAM 非聚簇存行地址;

## InnoDB 为什么适合大多数在线业务？

- 一致性: 支持事务与外键，能保护多语句业务规则;
- 并发: 行锁配合多版本读，普通 SELECT 少阻塞写;
- 代价: 缓冲池、undo 与日志占内存磁盘，仍有锁与死锁;

MyISAM 的小表读取看似简单，但缺少事务和行锁的收益通常抵不过数据一致性与并发写的风险；新在线业务默认选 InnoDB。

## MEMORY 与 ARCHIVE 各适合什么特殊场景？

- MEMORY: 数据驻内存，重启即丢，支持哈希或 B 树，表锁无事务;
- MEMORY 用途: 临时工作表，或可从别处重建的小型只读缓存;
- ARCHIVE: 高压缩、无索引，只适合写入后很少查询的归档;

ARCHIVE 支持 INSERT、REPLACE 与 SELECT，不支持 DELETE 与 UPDATE；MEMORY 也不适合当作可靠缓存，因为实例重启就清空。

## 为什么不再推荐 MyISAM？

- 无事务: 写入中途失败，多语句或多表修改难回滚;
- 表锁: 并发写严重排队，读也可能被写阻塞;
- 遗留: 只在只读、可重建或维护旧系统时考虑;

## 选引擎还要看哪些因素？

- 事务与外键: 需要业务一致性优先 InnoDB;
- 存储与查询模式: 归档压缩看 ARCHIVE，临时数据才看 MEMORY;
- 备份恢复与运维: 工具支持、恢复方式与迁移成本一起算;

核对：MySQL 8.4 手册的 [存储引擎概览](https://dev.mysql.com/doc/refman/8.4/en/storage-engines.html)、[InnoDB 聚簇索引](https://dev.mysql.com/doc/refman/8.4/en/innodb-index-types.html)、[MyISAM](https://dev.mysql.com/doc/refman/8.4/en/myisam-storage-engine.html)、[MEMORY](https://dev.mysql.com/doc/refman/8.4/en/memory-storage-engine.html)与 [ARCHIVE](https://dev.mysql.com/doc/refman/8.4/en/archive-storage-engine.html)列出了各引擎的事务、锁与索引能力。
