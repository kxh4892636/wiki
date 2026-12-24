---
id: b3662792-a647-4a15-b8b0-d65efdbfb01d
anki: true
---

# Kysely 与 Node 内置 SQLite 一起用时，类型、迁移和并发有哪些边界？

## 常见问题

- Kysely 的类型安全能保证运行时正确吗？
- 迁移、事务与 upsert 有哪些易错点？
- SQLite 在 Node 服务里有哪些并发与资源边界？

Kysely 是 TypeScript 的 SQL 查询构建器，只负责构造 SQL 与推导类型，执行交给驱动。示例面向 SQLite，换数据库或主版本前重查对应方言与官方文档。

## Kysely 的类型来自哪里，能保证什么？

```mermaid
flowchart TD
  D["Database 接口：手写或生成"] --> Q["查询构建器：列名与结果类型"]
  Q --> S["编译成带占位符的 SQL"]
  S --> R["驱动执行：运行时数据库说了算"]
```

- 读图：类型接口只帮助编译期检查，SQL 编译后仍由运行时数据库决定结果。

- 表结构漂移不会报类型错；先迁移再用 codegen
- 列比列用 `whereRef`，值用 `where`，表达式要命名

概念见 [Kysely Introduction](https://kysely.dev/docs/intro)；类型只描述列、不描述关系，联表与嵌套聚合需自行保证形状。

## 迁移为什么必须冻结？

- 已执行迁移不会重跑，事后修改会让新老环境不一致
- 只追加新迁移，用可按字典序排序的 ISO 时间戳前缀
- 迁移不依赖当前业务模型；失败让进程非零退出，别带病接流量

官方[迁移文档](https://kysely.dev/docs/migrations)要求迁移冻结在时间里；迁移应只包含当时已确定的结构与数据步骤，回滚脚本不等于无损恢复，生产环境还要验证回滚依赖与锁竞争。

## 事务、写入与 upsert 有哪些陷阱？

- 回调式事务抛错回滚、正常返回提交，内部读写都用 `trx`
- 事务内混用外层 `db` 会逃出事务，甚至等锁超时
- 漏 `execute` 无操作；改删漏 `where` 会作用全表

upsert：冲突目标列必须有唯一约束；`.returning()` 与影响行数通常二选一。

嵌套保存点只在受控事务对象可用，回调式事务里拿不到；事务中做 RPC、发消息或等用户输入会持锁放大小概率故障。迁移与事务 API 见 [Kysely Migrations](https://kysely.dev/docs/migrations)。

## SQLite 在 Node 服务里有哪些并发边界？

```mermaid
sequenceDiagram
  participant W as 写事务
  participant D as SQLite WAL
  participant R as 读事务
  W->>D: 开始写入并持有写锁
  R->>D: 读旧快照，通常不阻塞
  W->>D: COMMIT 追加 WAL
  R->>D: 同一旧事务仍看旧快照；新事务才见提交
```

- 读图：写事务独占写锁追加 WAL，读者读旧快照；WAL 不适用网络文件系统。

- 同步驱动长查询会阻塞事件循环，重查询交给 worker
- 锁冲突要缩短事务、设 busy timeout、开 WAL

依据见 [SQLite WAL 文档](https://www.sqlite.org/wal.html)与 [better-sqlite3 文档](https://github.com/WiseLibs/better-sqlite3)。

## 参数上限和排障先看什么？

- 参数上限旧版 999，3.32.0 起 32766，可下调
- 批量按列数乘行数切批，并整批放进一个事务
- 先 `.compile()` 看 SQL，再用执行计划查全表扫描

上限见 [SQLite Limits](https://www.sqlite.org/limits.html)；不要硬编码 32766 到所有环境，驱动或编译选项可能下调。
