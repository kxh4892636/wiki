---
id: 19106d62-a849-44a4-836c-5a31997e97b1
anki: true
---

# RDB 与 AOF 各有什么优缺点, 生产上该怎么配？

## 常见问题

- 简述 Redis 持久化中 RDB 以及 AOF 方案的优缺点
- 生产环境如何搭配 RDB、AOF 与混合持久化？

## 概念索引

- RDB: 某一时刻全量内存数据的二进制快照;
- 写时复制: fork 后父子共享内存页, 主线程改写时才复制该页;
- AOF: 按 RESP 格式追加记录每条写命令, 重启时重放恢复;
- fsync 策略: 控制 AOF 刷盘频率的 always、everysec、no 三档;
- AOF 重写: 遍历当前内存生成等价最小命令集以压缩体积;
- 混合持久化: 重写时前半段存 RDB 快照、后半段追加增量 AOF;
- 多部分 AOF: Redis 7.0 起把 AOF 拆成 base 与 incr 文件加清单管理;

## RDB 怎么做快照？

```text
SAVE      主线程直接写盘, 期间完全阻塞不服务
BGSAVE    fork 子进程写临时文件, 完成后原子替换旧文件
```

- fork 与 COW: 子进程共享父进程内存视图写快照, 主线程修改页时触发写时复制 (COW), 写多时内存峰值可能逼近翻倍;
- 触发时机: 满足 `save` 规则、主从全量同步或正常 `shutdown` 时都会自动触发;
- 恢复效率: 重启时直接把紧凑二进制快照加载进内存, 速度远快于逐条重放命令;
- 兼容注意: 高版本 RDB 通常不向低版本 Redis 兼容;

## AOF 怎么写？

- 先写后刷: 写命令先执行再追加进 `aof_buf`, 避免语法错误命令污染日志且不阻塞当前执行;
- 三档 fsync: `always` 每条刷盘最安全但慢; `everysec` 后台每秒刷盘兼顾性能 (磁盘卡顿时最多丢约 2 秒); `no` 交由 OS 决定最不安全;
- AOF 重写: 文件膨胀到阈值时由子进程扫描当前键值生成最小命令集, 抵消历史覆盖与删除命令;
- 重写缓冲: 重写期间的新写入同时写进旧 AOF 与重写缓冲, 完成后合并避免丢写;

```text
appendonly yes
appendfsync everysec
aof-use-rdb-preamble yes
```

## 7.0 的多部分 AOF 长什么样？

```text
appendonlydir/
  appendonly.aof.1.base.rdb     基准快照, RDB 或 AOF 格式
  appendonly.aof.1.incr.aof     增量命令
  appendonly.aof.manifest       清单, 决定加载顺序
```

- 拆分价值: 重写不再维护庞大的重写缓冲区与单文件覆盖, 显著降低内存与磁盘 IO 波动;
- 混合持久化: 配合 `aof-use-rdb-preamble yes`, 基准文件直接用 RDB 格式存储, 兼得 RDB 加载快与 AOF 丢数据少;
- 清单加载: 重启按 manifest 记录顺序先载入 base 再重放 incr, 详见 [Redis 持久化文档](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/);

## RDB 与 AOF 怎么对比？

| 项 | RDB | AOF |
| --- | --- | --- |
| 存储内容 | 某时刻全量压缩快照 | 顺序追加的写命令流 |
| 文件体积 | 紧凑, 体积小 | 偏大, 重写后仍通常大于 RDB |
| 恢复速度 | 快, 直接载入内存 | 慢, 需逐条重放命令 |
| 数据安全性 | 丢两次快照之间的数据 (分钟级) | `everysec` 通常最多丢 1~2 秒 |
| 性能影响 | 大实例 fork 与 COW 有毛刺 | fsync 与重写有持续磁盘 IO |
| 可读性 | 二进制, 不可读 | 文本协议, 可人工审计与修复 |
| 适用场景 | 灾备备份、主从全量同步 | 要求尽量少丢数据的核心实例 |

## 生产上怎么配？

- 推荐组合: 核心实例开启混合持久化 (AOF `everysec` + RDB preamble), 再定时把 RDB 备份到异地对象存储;
- 主从分工: 对延迟敏感时主库可只开必要持久化或控制单机内存防 fork 抖动, 从库承担定时 RDB 备份;
- 加载优先级: 同时存在 RDB 与 AOF 时, Redis 重启默认优先加载数据更完整的 AOF;
- 容量预留: 单机内存留足 COW 余量, 磁盘为 AOF 重写与 RDB 临时文件预留双倍空间;
