---
id: c5161e3b-1982-4335-adb7-2f5f065b051b
anki: true
---

# NULL 为什么会让查询少返回行？

## 常见问题

- NULL 表示哪几种含义？
- NULL 参与运算会得到什么结果？
- 三值逻辑是什么？
- NULL 在分组和聚合中怎样处理？

NULL 不是 0，也不是空字符串，而是“没有值”或“不知道”。一旦比较出现 NULL，结果就可能既非真也非假，过滤就会丢掉这一行。

## NULL 和空字符串、0 有什么区别？

- NULL 表示未知、不适用或尚未填写，不是具体值;
- 空字符串和 0 都是实际值，可以存入 NOT NULL 列;
- 可空列用 NULL；禁止缺失就加 NOT NULL;

例如“电话未知”可存 NULL，“确定没有电话”可存空字符串，两者业务含义不同。

## 为什么与 NULL 比较得不到真假？

- 三值: TRUE、FALSE、UNKNOWN;
- 比较: NULL 与任何值比较都得 UNKNOWN;
- 过滤: WHERE 只保留 TRUE，其余都丢弃;

所以判空必须用 `IS NULL` 或 `IS NOT NULL`，不能写 `= NULL`。`NULL = NULL` 也是 UNKNOWN；任何含 NULL 的算术表达式通常也为 NULL。

## NOT IN 遇到 NULL 为什么会返回空？

- 展开: `x NOT IN (a,b)` 等于两次 `<>` 的 AND;
- 遇 NULL: 子查询含 NULL 时，某次比较为 UNKNOWN;
- 后果: AND 得不到 TRUE，WHERE 会滤掉;

```text
判断 1 NOT IN (2, NULL)：
1 NOT IN (2, NULL) = (1 <> 2) AND (1 <> NULL)
                  = TRUE AND UNKNOWN
                  = UNKNOWN
WHERE 只接收 TRUE，所以这一行被过滤。
```

读例要点: 子查询结果里只要混入一个 NULL，NOT IN 就可能既不能证实真、也不能证实假；这就是它比 NOT EXISTS 更易踩坑的原因。

想表达“不存在任何匹配”，可改用 `NOT EXISTS`，或让子查询显式加 `WHERE 列 IS NOT NULL`。这是 SQL 三值逻辑，不是某个数据库的怪癖。

## NULL 在聚合、分组与排序中怎样处理？

- 聚合忽略 NULL；`COUNT(*)` 数所有行;
- 无匹配行: COUNT 返回 0，SUM 等返回 NULL;
- GROUP BY、DISTINCT 把 NULL 归为一组;

```text
某列三行取值：100、NULL、300
COUNT(*) = 3       COUNT(列) = 2
SUM(列) = 400       AVG(列) = 400 / 2 = 200
```

读例要点: 忽略 NULL 后平均的分母是 2 而不是 3；若把 NULL 当 0，平均数会被错算成约 133。

`COUNT(列)` 只数非空值，`SUM`、`AVG` 也跳过 NULL。MySQL 的 `ORDER BY` 中 NULL 升序在前、降序在后；展示时可用 `COALESCE` 换成默认文案。

## 怎么避免 NULL 带来的误判？

- 设计: 真未知才可空，否则加 NOT NULL 与默认值;
- 唯一: 唯一索引允许多个 NULL，不保证有值;
- 查询: 可空否条件或 NOT IN 要显式排 NULL;

核对：MySQL 8.4 手册的 [NULL 值处理](https://dev.mysql.com/doc/refman/8.4/en/working-with-null.html)、[聚合函数说明](https://dev.mysql.com/doc/refman/8.4/en/aggregate-functions.html)与 PostgreSQL 的 [IN/NOT IN 说明](https://www.postgresql.org/docs/18/functions-comparisons.html)都体现了 NULL 比较产生 UNKNOWN 的规则。
