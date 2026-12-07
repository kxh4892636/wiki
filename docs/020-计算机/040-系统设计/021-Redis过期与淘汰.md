---
id: eb7f11f3-fd77-491d-9f1d-b4ae3f943952
anki: true
---

# Redis 的过期删除与内存淘汰是怎么做的？

## 常见问题

- 简述 Redis 的过期机制和内存淘汰策略
- Redis的缓存淘汰策略有哪些？

## 概念索引

- 过期字典: 单独存 key 到到期毫秒时间戳的映射;
- 惰性删除: 访问到该 key 时才检查是否过期并删除;
- 定期删除: 后台周期性抽样清理已过期键;
- maxmemory: 触发内存淘汰的内存上限阈值;
- 淘汰策略: 按候选 key 范围与挑选算法组合出的 8 种策略;
- 近似 LRU: 随机抽样比较最近访问时间, 不维护全局链表;
- LFU: 与近似 LRU 不同, 用带衰减的访问频率计数判断热点;

## 过期时间存在哪里？

- 设置命令: `EXPIRE` 与 `PEXPIRE` 设相对时长, `EXPIREAT` 设绝对时间戳;
- 存储结构: 主字典存键值, 独立的过期字典存键到毫秒级到期时间戳;
- 主从一致: 从库不主动删除过期键, 等主库删除后同步 `DEL` 命令过来, 防止主从数据不一致;
- 逻辑过滤: 从库读到已过期的键时直接返回空值 (逻辑隐藏), 待主库同步 `DEL` 后才释放内存;
- 持久化加载: 加载 RDB 时主库直接跳过已过期键, 从库全部载入等主库同步清理;

## 惰性删除与定期删除怎么配合？

| 方式 | 触发时机 | 优点 | 缺点 |
| --- | --- | --- | --- |
| 惰性删除 | 读写访问该 key 时 | 对 CPU 最友好, 不做多余扫描 | 不再访问的过期键永远占内存 |
| 定期删除 | 后台定时任务抽样 | 主动回收无人访问的过期键 | 只能抽样, 不能保证即时删净 |

- 抽样循环: 每轮对每个库随机抽 20 个带过期时间的键, 删掉其中已过期的;
- 继续条件: 若本轮过期占比高于 25% 则继续抽样, 直到低于阈值或超时退出;
- CPU 上限: 快循环限 1ms 内避免阻塞命令, 慢循环最多占 25% CPU, 可用 `active-expire-effort` 调力度, 常量见 [expire.c](https://github.com/redis/redis/blob/7.2/src/expire.c);
- 淘汰兜底: 若大量冷门过期键既未被访问也未被抽中导致内存触顶, 最终靠内存淘汰策略兜底防止 OOM;

```text
# 每轮每库抽样基数 20, 1ms 上限, 25% CPU 上限
#define ACTIVE_EXPIRE_CYCLE_KEYS_PER_LOOP 20
#define ACTIVE_EXPIRE_CYCLE_FAST_DURATION 1000
#define ACTIVE_EXPIRE_CYCLE_SLOW_TIME_PERC 25
```

## 内存不够时有哪些淘汰策略？

| 策略 | 候选范围 | 挑选方式 |
| --- | --- | --- |
| `noeviction` | 不淘汰 (默认) | 写命令直接报错 |
| `allkeys-lru` | 全部键 | 近似最久未使用 |
| `allkeys-lfu` | 全部键 | 近似访问频率最低 |
| `allkeys-random` | 全部键 | 随机 |
| `volatile-lru` | 设了 TTL 的键 | 近似最久未使用 |
| `volatile-lfu` | 设了 TTL 的键 | 近似访问频率最低 |
| `volatile-random` | 设了 TTL 的键 | 随机 |
| `volatile-ttl` | 设了 TTL 的键 | 剩余 TTL 最短 |

- 退化规则: `volatile-*` 策略在没有任何带 TTL 的键时, 会退化成 `noeviction` 直接报错;
- 报错触发: 淘汰只在需要分配新内存的写路径触发, `noeviction` 下报 `OOM command not allowed when used memory > maxmemory`;
- 官方文档: 策略细节与行为见 [Redis 淘汰文档](https://redis.io/docs/latest/develop/reference/eviction/);

## 近似 LRU 与 LFU 差在哪？

- 真实 LRU 代价: 维护全局双向链表每次访问都要移动指针, 内存与并发开销都大;
- 近似 LRU 做法: 随机抽 `maxmemory-samples` (默认 5, 调到 10 极接近真实 LRU) 个键, 淘汰最久未访问者;
- 对象头复用: 每个 `redisObject` 用 24 位字段记时间或频率, 不增加额外链表指针;
- LFU 机制: 24 位拆为 16 位衰减时间戳与 8 位对数访问计数, 计满后增长变慢且随时间衰减, 让过气热点自然退场;

```text
maxmemory 4gb
maxmemory-policy allkeys-lru
maxmemory-samples 5
```

## 缓存场景该怎么选？

- 纯缓存: 优先 `allkeys-lru` 或 `allkeys-lfu`, 即使部分键忘了设 TTL 也能稳住内存;
- 热点长尾明显: 选 `allkeys-lfu`, 避免偶发批量扫描把高频热点挤出缓存;
- 缓存与持久数据混存: 选 `volatile-lru` / `volatile-lfu`, 保护未设 TTL 的持久键不被误删;
- 强优先过期: 选 `volatile-ttl`, 优先淘汰快到期的键;
- 关键业务数据: 保持 `noeviction` 并配内存告警, 宁可写失败也绝不悄悄丢数据;
- 概念边界: 过期删除管数据时效性 (新鲜度), 内存淘汰管容量上限 (防 OOM), 二者互补;
