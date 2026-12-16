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

## Redis 对外有哪几种数据结构？

- 核心五类: string、list、hash、set、zset (带分数有序集合);
- 扩展类型: bitmap、hyperloglog、geo 复用现有类型, stream 是追加日志;
- 用途: bitmap 位统计、hyperloglog 近似 UV、geo 附近、stream 消息流;

## 字符串为什么用 SDS？

- C 字符串缺陷: 以 NUL 结尾, 求长度 O(N), 不能存二进制;
- SDS 结构: 头部记 `len` 与 `alloc`, 取长度 O(1) 且二进制安全;
- 空间预分配: 追加扩容时多留余量, 减少频繁 `realloc` 与拷贝;
- 变长头部: 按串长选 `sdshdr8/16/32/64`, 短串用更小头部省内存;
- 存储编码: 整数用 `int`, ≤44 字节用 `embstr`, 更长用 `raw`;

## 常见类型分别用什么底层编码？

- 紧凑编码: intset 存整数, listpack 连续紧凑, quicklist 串联多个 listpack;
- 大小切换: 小规模用紧凑编码, 变大后转 hashtable 或 skiplist 加 dict;
- 升级收益: Redis 7.0 用 listpack 替代 ziplist, 消除连锁更新;
- 阈值权衡: 调大转换阈值更省内存, 但读写 CPU 略升, 见 [redis.conf](https://github.com/redis/redis/blob/7.2/redis.conf);
- 查看方法: `OBJECT ENCODING key` 确认编码, 别按默认值臆测;

## Zset 为什么同时用 dict 与 skiplist？

- 两类查询: 按成员查分数 O(1), 按分数区间或排名 O(log N);
- dict: 维护 `member -> score` 映射, `ZSCORE` 一次命中;
- skiplist: 按 score 有序, span 让 `ZRANK` 也能 O(log N);
- 共享对象: 两结构共享同一份成员与分值对象, 不重复拷贝字符串;
- 不用红黑树: 跳表范围扫描无需中序遍历, 实现更短, 也更易维护排名;

## 跳表怎么查询和插入？

```text
level 3:  head ------------------------> 9
level 2:  head --------> 5 ------------> 9
level 1:  head -> 2 --> 5 -> 6 --> 7 --> 9
level 0:  1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7 -> 8 -> 9
```

- 随机层高: 插入时随机定层, 每升一层概率约 0.25, 最多 32 层;
- 查找路径: 从最高层向右, 过大或到尾下降一层, 期望 O(log N);
- 插入删除: 沿查找路径记各层前驱, 只改局部指针, 无需旋转或分裂;

## 跳表的优缺点是什么？

- 优点: 增删查期望 O(log N), 代码比红黑树简单, 适合范围与排名;
- 缺点: 依赖概率平衡, 极端退化 O(N); 多层指针与 span 占内存;

## Redis 序列化有哪几种方式？

- 线协议: 客户端与服务端用 RESP 文本协议, Redis 6/7 支持 RESP3;
- 值序列化: 存入 value 的字节格式由客户端决定, 服务端不解析业务对象;
- 格式取舍: JSON 可读但体积大; Protobuf、MessagePack 更小更快;
- Java 踩坑: `RedisTemplate` 默认 JDK 序列化大且不安全, 改用 String/Jackson;
