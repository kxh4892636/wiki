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
- 选择依据: 按访问模式选，如范围排名用 zset、近似 UV 用 hyperloglog、位统计用 bitmap;

## 字符串为什么用 SDS？

- C 字符串缺陷: 以 NUL 结尾, 求长度 O(N), 不能存二进制;
- SDS（Simple Dynamic String）: 头部记长度与容量，取长度 O(1) 且二进制安全;
- 性能取舍: 追加时预分配余量，减少频繁扩容拷贝，代价是略多占内存;
- 存储编码: 整数用 `int`, ≤44 字节用 `embstr`, 更长用 `raw`;

## 常见类型分别用什么底层编码？

- 紧凑编码: intset 存整数, listpack 连续紧凑, quicklist 串联多个 listpack;
- 转换权衡: 小规模用紧凑编码省内存，超过阈值转哈希表或跳表，读写变快但内存上涨;
- 验证与调参: 阈值调大省内存但 CPU 略升，改完用 `OBJECT ENCODING key` 确认实际编码;

## Zset 为什么同时用 dict 与 skiplist？

- 两类查询: 按成员查分数 O(1), 按分数区间或排名 O(log N);
- dict: 维护 `member -> score` 映射, `ZSCORE` 一次命中;
- skiplist: 按 score 有序, span 让 `ZRANK` 也能 O(log N);
- 共享对象: 两结构共享同一份成员与分值对象, 不重复拷贝字符串;
- 不用红黑树: 跳表范围扫描无需中序遍历, 实现更短, 也更易维护排名;

## 跳表的取舍是什么？

```text
level 3:  head ------------------------> 9
level 2:  head --------> 5 ------------> 9
level 1:  head -> 2 --> 5 -> 6 --> 7 --> 9
level 0:  1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7 -> 8 -> 9
```

- 结构: 每层是有序链表，上层是下层的稀疏索引，查找从高层向右、过大就下降;
- 随机平衡: 插入时随机定层（每升一层概率约 0.25，最多 32 层），期望查找 O(log N);
- 代价: 依赖概率平衡，极端会退化 O(N)；多层指针与 span 额外占内存;
- 适用: 需要范围或排名且希望实现简单时用跳表，纯点查不必上跳表;

## Redis 序列化有哪几种方式？

- 线协议: 客户端与服务端用 RESP 文本协议，支持 RESP3，但业务值格式另算;
- 值序列化: 存入 value 的字节格式由客户端决定, 服务端不解析业务对象;
- 格式取舍: JSON 可读但体积大; Protobuf、MessagePack 更小更快，代价是可读性差;
- Java 踩坑: `RedisTemplate` 默认 JDK 序列化大且不安全, 改用 String/Jackson;
