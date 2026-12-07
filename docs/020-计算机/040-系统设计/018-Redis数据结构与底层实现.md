---
id: 3dc3c82f-6963-4df0-ade4-962f3d4d5aa7
anki: true
---

# Redis 有哪几种数据结构, Zset 底层是怎么实现的？

## 常见问题

- Redis 有几种数据结构？Zset 是如何实现的？
- 简述 Redis 中常见类型的底层数据结构
- 简述 Redis 中跳表的应用以及优缺点
- 简述 Redis 字符串的底层结构
- Redis 序列化有哪些方式？

## 概念索引

- 数据结构: 对外暴露的 5 种基础类型与 4 种扩展类型;
- 底层编码: 同一类型在不同数据规模下选用的内部存储结构;
- SDS: 带长度头的动态字节数组, 是字符串的底层实现;
- listpack 与 quicklist: 紧凑连续列表及其串成的双向链表, 替代旧版 ziplist;
- intset: 只存整数的有序紧凑数组;
- skiplist 与 dict: 跳表支撑有序范围与排名, 哈希表支撑 O(1) 查分数;
- RESP 与值序列化: RESP 是线协议, 值的编码格式由客户端自选;

## Redis 对外有哪几种数据结构？

| 类型 | 语义 | 典型命令 |
| --- | --- | --- |
| string | 字节串、整数、位图 | `SET`、`INCR`、`GETRANGE` |
| list | 双端队列 | `LPUSH`、`LRANGE` |
| hash | 字段到值的映射 | `HSET`、`HGETALL` |
| set | 无序不重复集合 | `SADD`、`SINTER` |
| zset | 带分数的有序集合 | `ZADD`、`ZRANGEBYSCORE` |
| stream | 追加日志, 带消费组 | `XADD`、`XREADGROUP` |

- 基础与扩展: 五种核心基础类型是 string、list、hash、set、zset, 另加 bitmap、hyperloglog、geo、stream 四种扩展类型;
- 复用实现: bitmap 与 hyperloglog 是 string 上的命令族, geo 底层复用 zset (用 geohash 编码经纬度当分数);
- 典型用途: 签到打卡用 bitmap, 近似去重 UV 计数用 hyperloglog, 附近的人用 geo, 消息队列用 stream;

## 字符串为什么用 SDS？

- C 字符串缺陷: 以 `\0` 结尾, 求长度需 O(N) 遍历, 且不能存放包含 `\0` 的二进制数据;
- SDS 结构: 头部记录已用长度 `len` 与总容量 `alloc`, 取长度 O(1) 且天然二进制安全;
- 空间预分配: 追加扩容时多留余量, 减少频繁 `realloc` 与内存拷贝;
- 变长头部: 按串长选用 `sdshdr8/16/32/64`, 短字符串用更小头部省内存;
- 三种编码: 整数用 `int`; 不超 44 字节用 `embstr` (对象头与 SDS 一次连续分配, 只读, 修改转 `raw`); 更长用 `raw` (分两次分配);

## 常见类型分别用什么底层编码？

| 类型 | 小规模编码 | 大规模编码 | 7.x 默认阈值 |
| --- | --- | --- | --- |
| string | int、embstr | raw | 44 字节 |
| list | listpack | quicklist | 单节点 8 KB, 即 `-2` |
| hash | listpack | hashtable | 512 个字段、单值 64 字节 |
| set 整数 | intset | hashtable | 512 个元素 |
| set 字符串 | listpack | hashtable | 128 个元素、单值 64 字节 |
| zset | listpack | skiplist 加 dict | 128 个元素、单值 64 字节 |

- 紧凑升级: Redis 7.0 用 listpack 替代旧版 ziplist, 只记当前项长度不再记前驱长度, 彻底消除连锁更新;
- 空间换时间: 小规模编码靠连续内存省掉大量指针开销, 超阈值后自动转成适合大数据量的通用结构;
- 阈值配置: 转换阈值定义在 [redis.conf](https://github.com/redis/redis/blob/7.2/redis.conf), 调大更省内存但单次扫描 CPU 略升;
- 查看编码: 调优前用 `OBJECT ENCODING key` 确认当前真实底层编码;

```text
127.0.0.1:6379> RPUSH q a b c
127.0.0.1:6379> OBJECT ENCODING q
"listpack"
127.0.0.1:6379> SADD s 1 2 3
127.0.0.1:6379> OBJECT ENCODING s
"intset"
```

## Zset 为什么同时用 dict 与 skiplist？

- 两类查询: 按成员查分数需要 O(1), 按分数区间查或算排名需要有序的 O(log N);
- dict 职责: 维护 `member -> score` 映射, 让 `ZSCORE` 一次哈希命中;
- skiplist 职责: 按 score 从小到大排列, 范围查询顺着底层链表顺序扫描;
- span 跨度: 跳表每层指针记录跨过的节点数, 使 `ZRANK` 也能在 O(log N) 内算清名次;
- 共享对象: 两结构通过指针共享同一份成员与分值对象, 不重复拷贝字符串本身, 定义见 [server.h](https://github.com/redis/redis/blob/7.2/src/server.h);
- 不用红黑树: 跳表范围扫描无需中序回溯, 实现更简短且易于按节点跨度维护排名;

## 跳表怎么查询和插入？

```text
level 3:  head ------------------------> 9
level 2:  head --------> 5 ------------> 9
level 1:  head -> 2 --> 5 -> 6 --> 7 --> 9
level 0:  1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7 -> 8 -> 9
```

- 随机层高: 插入节点时随机定层, 每升一层概率乘 0.25, 最多 32 层;
- 查找路径: 从最高层向右推进, 下一步过大或到尾就下降一层, 期望 O(log N);
- 插入与删除: 沿查找路径记下每层前驱节点, 只改局部指针, 无需平衡树式的旋转或分裂;

## 跳表的优缺点是什么？

- 优点一: 增删查期望复杂度均为 O(log N), 代码实现比红黑树与 AVL 树简单得多;
- 优点二: 底层是有序双向链表, 范围查询与按排名检索非常直观高效;
- 缺点一: 性能依赖概率平衡, 极端随机下最坏退化为 O(N) 链表;
- 缺点二: 每个节点需保存多层前向指针与跨度, 内存占用比紧凑的 listpack 更高;

## Redis 序列化有哪几种方式？

- 线协议: 客户端与服务端通信使用 RESP 文本协议, Redis 6/7 支持增强型 RESP3;
- 值序列化: 存入 value 的字节格式由客户端自行决定, Redis 服务端不解析业务对象;
- 文本格式: JSON 可读性好、跨语言通用, 但体积与解析开销偏大;
- 二进制格式: Protobuf、Kryo、MessagePack 体积更小、编解码更快, 适合高吞吐场景;
- Java 踩坑: Spring `RedisTemplate` 默认的 JDK 序列化体积大、不可读且有反序列化安全风险, 生产通常改配 String 或 Jackson;
