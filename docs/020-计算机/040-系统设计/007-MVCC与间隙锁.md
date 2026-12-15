---
id: 7039d2d3-805f-4944-bfec-88e966086820
anki: true
---

# MySQL 的 MVCC 和间隙锁各解决什么问题？

## 常见问题

- 简述 MySQL MVCC 的实现原理
- 简述 MySQL 的间隙锁

## 隐藏列和版本链怎么组织？

| 列 | 长度 | 作用 |
| --- | --- | --- |
| `DB_TRX_ID` | 6 字节 | 最后修改这一行的事务 ID |
| `DB_ROLL_PTR` | 7 字节 | 指向 undo 段里的一条回滚记录 |
| `DB_ROW_ID` | 6 字节 | 没有主键与非空唯一索引时自动生成的行 ID |

```mermaid
graph LR
    A[数据页里的当前行] --> B[undo: 旧版本 1]
    B --> C[undo: 旧版本 2]
    C --> D[链尾]
```

- 更新: 不原地覆盖历史, 而是把旧值写入 undo log 并用 `DB_ROLL_PTR` 串成版本链, 供事务回滚与 MVCC 快照读;
- 存放: 最新版本在数据页, 旧版本在 undo 表空间;
- 清理: 直到没有任何活跃快照需要旧版本时, purge 线程才回收 undo;

## ReadView 怎么判断可见性？

| 字段 | 含义 |
| --- | --- |
| `m_ids` | 创建视图时所有活跃 (未提交) 事务的 ID 列表 |
| `min_trx_id` | `m_ids` 中的最小事务 ID |
| `max_trx_id` | 即将分配给下一个事务的 ID |
| `creator_trx_id` | 创建该 ReadView 的当前事务 ID |

- 自己写: `trx_id == creator_trx_id`, 自己改的版本永远可见;
- 早提交: `trx_id < min_trx_id`, 说明事务早已提交, 可见;
- 后开始: `trx_id >= max_trx_id`, 说明在快照之后才开启, 不可见;
- 区间内: 落在 `min_trx_id` 与 `max_trx_id` 之间时查 `m_ids`, 在列表里未提交则不可见, 否则可见;
- 回溯: 若当前版本不可见, 沿 `DB_ROLL_PTR` 取上一版本重复判断, 直到可见或到链尾;

## 快照读和当前读差在哪？

| 语句 | 读哪个版本 | 加锁 |
| --- | --- | --- |
| 普通 `SELECT` | ReadView 可见的快照 | 不加锁 |
| `SELECT ... FOR UPDATE` | 最新已提交版本 | 加排他锁 |
| `SELECT ... FOR SHARE` | 最新已提交版本 | 加共享锁 |
| `UPDATE`、`DELETE` | 最新已提交版本 | 加排他锁 |

- 边界: MVCC 只优化读不阻塞写、写不阻塞读, 写写冲突仍然靠锁;
- 隔离差异: 读已提交每条 `SELECT` 新建 ReadView, 可重复读整个事务复用首次生成的 ReadView;
- 现象: 事务内读不到他人刚提交的数据, 多半是因为可重复读下快照早已建立;

## 间隙锁锁的是什么？

- 定义: 间隙锁 (Gap Lock) 锁住两条索引记录之间的开区间 `(a, b)`, 不锁记录本身;
- 临键锁: InnoDB 在可重复读下默认加临键锁 (Next-Key Lock = 记录锁 + 间隙锁), 锁左开右闭区间 `(a, b]`, 用来挡住当前读的幻读;
- 退化规则: 唯一索引等值命中单行时退化为记录锁; 唯一索引等值未命中时退化为间隙锁; 普通索引仍会锁住相邻间隙防同值插入;
- 冲突规则: 间隙锁之间互相兼容, 多个事务可同锁同一间隙, 但都会阻塞插入前申请的插入意向锁;

```sql
-- 会话 A: 锁住 (10, 20) 这段间隙
SELECT * FROM t WHERE id BETWEEN 11 AND 19 FOR UPDATE;
-- 会话 B: 申请插入意向锁被阻塞, 直到 A 提交
INSERT INTO t(id) VALUES (15);
```

## 间隙锁的代价是什么？

- 死锁根因: 两事务因间隙锁兼容而同时锁住同一间隙, 随后各自尝试插入申请插入意向锁, 互相等待形成死锁;
- 锁范围放大: 扫描范围越大锁住的间隙越多, 条件没走索引时会扫全表并锁住全部间隙;
- 规避手段: 更新尽量走主键或唯一索引缩小范围, 缩短事务时长, 必要时评估切读已提交;
- 手册: 机制细节见 [InnoDB 多版本](https://dev.mysql.com/doc/refman/8.0/en/innodb-multi-versioning.html) 与 [InnoDB 锁](https://dev.mysql.com/doc/refman/8.0/en/innodb-locking.html);
