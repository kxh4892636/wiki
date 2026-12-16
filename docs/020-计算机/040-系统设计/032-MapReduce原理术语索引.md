---
id: 2f960187-809b-4819-b822-f277553f21dc
anki: true
---

# MapReduce 的原理是什么？

## 常见问题

- 简述 MapReduce 的原理
- MapReduce 为什么慢？和 Spark、Flink 有什么区别？

## MapReduce 与 HDFS

- MapReduce: 把批处理拆成 Map、Combine、Shuffle、Reduce 的分布式模型;
- 定位与取舍: 适合大规模离线批处理，慢时先查 Shuffle、磁盘 IO 与倾斜;
- HDFS: Hadoop 分布式文件系统，按块存储并支撑数据本地性;
- 提问方向: 可问 MapReduce 为何比 Spark 慢、还适合哪些场景;

## 输入分片与 Map

- Split（输入分片）: 输入按块大小切出的分片，split 数决定 map 任务数;
- 并行度调优: 并行度不足或小文件过多时，先调分片大小与合并小文件;
- Map: 把一条输入记录转成若干键值对;
- Reduce: 把一个 key 的值列表聚合成结果;
- 阶段定位: 拆分聚合逻辑先分清落在 Map 还是 Reduce，再定位慢阶段;
- 提问方向: 可问 HDFS 块大小与 Map 并行度的关系;

## Combine 局部合并

- Combine（局部合并）: 在 map 端先对同 key 局部归并，减少 Shuffle 搬运量;
- Combine 前提: 必须满足结合律与交换律，求和可以，求平均不行;
- Combine 时机: 溢写与合并阶段都可能执行 Combine;
- 提问方向: 可问 Combine 能否替代 Reduce、求平均为何不能合并;

## Shuffle 与溢写

- Shuffle（洗牌）: Map 输出按 key 分区、排序、跨节点拉取并分组交给 Reduce;
- 性能瓶颈: Shuffle 涉及网络传输、排序与落盘，通常是主要开销;
- 环形缓冲区与溢写（Spill）: Map 输出先写内存缓冲区，达阈值后排序溢写并合并;
- 调优方向: 增大缓冲区减少溢写次数，多路归并决定合并磁盘开销;
- 提问方向: 可问缓冲区阈值、Combine 执行时机与多路归并;

## 数据本地性

- 数据本地性（Data Locality）: 调度尽量把 Map 放到数据所在节点，减少网络传输;
- 本地性排查: 作业 IO 慢或跨机架流量大时，先看本地性级别与调度倾斜;
- 提问方向: 可问本地性级别有哪些、如何减少跨机架流量;

## 推测执行与幂等

- 推测执行（Speculative Execution）: 对慢任务在另一节点跑副本，先完成者为准;
- 推测执行边界: 有副作用的 Map/Reduce 慎用，否则可能重复写出;
- 任务重跑幂等: 失败重跑时输出必须可覆盖，不能产生重复副作用;
- 写出设计: 输出不能追加写，应可覆盖、可重入，详见[API幂等设计](./035-API幂等设计.md);
- 提问方向: 可问推测执行如何开关、如何设计幂等写出;

## Spark 的 RDD

- RDD（弹性分布式数据集）: Spark 核心数据抽象，用内存血缘避免每个作业落盘;
- 迭代计算差异: MapReduce 每轮迭代读写 HDFS，Spark 靠血缘在内存复用中间结果;
- 容错边界: RDD 丢失分区可按血缘重算，Shuffle 仍是 Spark 主要开销;
- 提问方向: 可问血缘如何支撑容错、RDD 与 Shuffle 的关系;

## 流处理与选型

- 流处理（Stream Processing / Flink）: 按事件持续处理数据，不依赖分片模型;
- 选型对比: 批处理看吞吐与成本，实时计算看延迟与容错;
- 框架差异: Flink 面向事件流，Spark 与 MapReduce 面向批处理或微批;
- 提问方向: 可问 Flink 与 MapReduce/Spark 的延迟、容错区别;
