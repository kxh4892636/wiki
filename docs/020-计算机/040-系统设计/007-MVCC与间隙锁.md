---
id: 7039d2d3-805f-4944-bfec-88e966086820
anki: true
---

# MySQL 的 MVCC 和间隙锁各解决什么问题？

## 常见问题

- 简述 MySQL MVCC 的实现原理
- 简述 MySQL 的间隙锁

## 隐藏列和版本链怎么组织？

- 三个隐藏列: `DB_TRX_ID` 记最后修改事务，`DB_ROLL_PTR` 指向 undo 记录;
- 行 ID: 没有主键与非空唯一索引时，用 `DB_ROW_ID` 作行 ID;
- 更新: 不原地覆盖，旧值写 undo log 并用 `DB_ROLL_PTR` 串成版本链;
- 存放: 最新版本在数据页，旧版本在 undo，无活跃快照才由 purge 回收;

```mermaid
graph LR
    A[数据页里的当前行] --> B[undo: 旧版本 1]
    B --> C[undo: 旧版本 2]
    C --> D[链尾]
```

## ReadView 怎么判断可见性？

| 字段 | 含义 |
| --- | --- |
| `m_ids` | 创建视图时所有活跃 (未提交) 事务的 ID 列表 |
| `min_trx_id` | `m_ids` 中的最小事务 ID |
| `max_trx_id` | 即将分配给下一个事务的 ID |
| `creator_trx_id` | 创建该 ReadView 的当前事务 ID |

- 自己写: `trx_id == creator_trx_id`，自己改的版本永远可见;
- 早提交: `trx_id < min_trx_id`，事务早已提交，可见;
- 后开始: `trx_id >= max_trx_id`，快照之后才开启，不可见;
- 区间内: 落在 min 与 max 之间查 `m_ids`，在列表不可见否则可见;
- 回溯: 当前版本不可见就沿 `DB_ROLL_PTR` 取上一版本继续判断;

## 快照读和当前读差在哪？

| 语句 | 读哪个版本 | 加锁 |
| --- | --- | --- |
| 普通 `SELECT` | ReadView 可见的快照 | 不加锁 |
| `SELECT ... FOR UPDATE` | 最新已提交版本 | 加排他锁 |
| `SELECT ... FOR SHARE` | 最新已提交版本 | 加共享锁 |
| `UPDATE`、`DELETE` | 最新已提交版本 | 加排他锁 |

- 边界: MVCC 只让读不阻塞写、写不阻塞读，写写冲突仍靠锁;
- 隔离差异: 读已提交每条 SELECT 新建 ReadView，可重复读复用首个;
- 现象: 事务内读不到他人刚提交的数据，多半是可重复读快照已建立;

## 间隙锁锁的是什么？

- 定义: 间隙锁锁两条索引记录之间的开区间 `(a, b)`，不锁记录;
- 临键锁: 可重复读下默认加临键锁，锁 `(a, b]`，挡当前读幻读;
- 退化规则: 唯一索引等值命中退化为记录锁，未命中退化为间隙锁;
- 普通索引: 等值查询也会锁相邻间隙，防同值插入;
- 冲突规则: 间隙锁之间兼容，但都会阻塞插入意向锁;

```sql
-- 会话 A: 锁住 (10, 20) 这段间隙
SELECT * FROM t WHERE id BETWEEN 11 AND 19 FOR UPDATE;
-- 会话 B: 申请插入意向锁被阻塞, 直到 A 提交
INSERT INTO t(id) VALUES (15);
```

## 间隙锁的代价是什么？

- 死锁根因: 两事务同锁一间隙，各自插入申请意向锁互相等待;
- 锁范围放大: 扫描范围越大锁越多，没走索引会扫全表锁全部间隙;
- 规避手段: 更新走主键或唯一索引，缩短事务，必要时切读已提交;
- 手册: 机制细节见 [InnoDB 多版本](https://dev.mysql.com/doc/refman/8.0/en/innodb-multi-versioning.html) 与 [InnoDB 锁](https://dev.mysql.com/doc/refman/8.0/en/innodb-locking.html);
