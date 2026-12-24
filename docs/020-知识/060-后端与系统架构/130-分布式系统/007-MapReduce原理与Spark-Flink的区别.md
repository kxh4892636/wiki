---
id: 69c1cd1d-b21d-4c73-8a03-151103886daa
anki: true
---

# MapReduce 的原理是什么？和 Spark、Flink 有什么区别？

## 常见问题

- 简述 MapReduce 的原理
- MapReduce 为什么慢？和 Spark、Flink 有什么区别？

MapReduce 用 Map 和 Reduce 两个阶段把批处理拆给多台机器；Shuffle 负责按 key 归拢数据，也是最贵的一步。Spark 用 RDD、DAG 和内存缓存减少多轮计算的重复落盘，Flink 则从流处理出发，适合低延迟和复杂状态。

## MapReduce 的核心模型是什么？

- 模型: 把批处理拆成 Map 映射与 Reduce 归约两阶段;
- 输入: 数据分块存在 HDFS，计算尽量调度到数据所在节点;
- 分工: 用户只写函数，框架负责并行、分发与失败重试;

```mermaid
flowchart TB
  I["输入分块"] --> M["Map：逐条变换"]
  M --> C["Combine：本地预聚合"]
  C --> S["Shuffle：按 key 分组"]
  S --> R["Reduce：按键汇总"]
  R --> O["输出结果"]
```

读图要点：自上而下看数据流，Map 负责拆分打标，Shuffle 把同键数据汇到一起，Reduce 再汇总。以词频统计为例，输入 `a b a`，Map 输出 (a,1)、(b,1)、(a,1)，Combine 得 (a,2)、(b,1)，Reduce 得 a=2、b=1。参见 [Hadoop 3.3.5 MapReduce 教程](https://hadoop.apache.org/docs/stable/hadoop-mapreduce-client/hadoop-mapreduce-client-core/MapReduceTutorial.html)。

## Shuffle 与 Combine 起什么作用？

- Shuffle: 把 Map 输出按 key 重新分组，发给对应 Reduce;
- 为什么贵: 同键数据要跨网络汇集，过程中常常还要落盘;
- Combine: Map 端先做本地预聚合，减少需要传输的数据量;
- 前提: 聚合要满足结合律与交换律，求和可以，直接求平均不行;

```text
组一 [2,4]：均值 3、个数 2；组二 [6]：均值 6、个数 1
直接合并均值 (3+6)/2 = 4.5（错）
真实总平均 (2+4+6)/3 = 4
```

所以求平均值时 Combine 不能只传均值，还要带上个数；否则局部汇总会改变结果。

## 为什么说 MapReduce 慢，什么时候仍合适？

- 磁盘与网络: 阶段间中间结果落盘，再跨节点 Shuffle;
- 长尾: 个别 key 数据倾斜或慢节点拖长整体时间;
- 容错收益: 中间落盘让失败只重跑局部任务，内存压力也更低;
- 适用: 一次性超大规模离线统计，或已有 Hadoop 集群;

慢不是缺陷而是取舍：它用更多落盘换取大规模吞吐与较低内存压力。交互查询和频繁迭代不匹配这种延迟，但对几小时级别的离线汇总仍然划算。

## Spark 相比 MapReduce 改进了什么？

- RDD: 不可变、分区的分布式数据集，变换会产生新 RDD;
- DAG: 把多步变换串成有向无环图统一调度，减少中间落盘;
- 缓存: 中间结果可留在内存，供多轮迭代复用;
- 边界: Shuffle、缓存溢出和故障恢复时仍会读写磁盘;

```text
lines = 读入日志文件
words = lines.flatMap(按空格拆行)
pairs = words.map(每个词记 1)
counts = pairs.reduceByKey(相同词相加)
若某个 words 分区丢失，Spark 沿血缘只重算该分区；Shuffle 边界仍可能落盘
```

读例要点：血缘是“每个 RDD 从哪些父 RDD 怎么算来”的账本，丢了分区就按账本重算，不必重跑整条作业。

[Spark RDD 论文](https://www.usenix.org/conference/nsdi12/technical-sessions/presentation/zaharia)（NSDI 2012）把 RDD 描述为可并行操作的只读分区集合；[RDD 编程指南](https://spark.apache.org/docs/latest/rdd-programming-guide.html)说明它靠血缘记录来源，分区丢失时重算。它并没有消灭 Shuffle 和磁盘。

## 批处理和流处理差在哪？

- 批处理: 数据有界，可以等整批到齐再算，通常追求吞吐;
- 流处理: 数据无界、持续到达，不等结束就持续处理;
- 时间语义: 事件时间看事件何时发生，处理时间看机器何时收到;

流数据可能乱序或迟到，系统通常用事件时间与水位线来判断窗口何时算完整。[Flink 架构文档](https://flink.apache.org/zh/what-is-flink/flink-architecture/)把无界流定义为没有结束的数据流，并指出有界流处理通常叫批处理。

## Structured Streaming 为什么默认用微批？

- 默认: Spark Structured Streaming 把流切成一系列小批作业处理;
- 收益: 复用批处理引擎，默认微批可提供恰好一次容错，延迟约百毫秒级;
- 连续模式: Continuous Processing 是实验特性，延迟更低但只保证至少一次;

[Spark Structured Streaming 文档](https://spark.apache.org/docs/latest/streaming/index.html)说明默认走微批引擎；[性能与容错说明](https://spark.apache.org/docs/latest/streaming/performance-tips.html)把连续处理标为 experimental。它是可选实验路线，不应写成 Spark 的默认能力或生产保证。

## Flink 靠什么做实时流处理？

- 模型: 以事件流为基本模型，支持无界流与有界流;
- 状态: 算子保存跨事件的状态，定期做检查点快照;
- 容错: 故障时恢复状态并重放检查点之后的记录，维持状态一致;

对无界流，Flink 持续按事件处理，不必等整批到齐，也不依赖把流切成微批；这换来更低延迟，但状态与检查点调优更重。[Flink 有状态流处理文档](https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/stateful-stream-processing/)说明，从检查点恢复状态并重放记录可维持 exactly-once 的处理语义；检查点间隔是在容错开销与恢复时间之间取取舍。代价是状态规模、快照存储与调优带来更高运维要求。

## 三者怎么选？

- 离线批处理: 超大规模、成本敏感且已有 Hadoop 时可用 MapReduce;
- 迭代与 SQL: 多步转换、迭代分析和数据仓库常选 Spark;
- 低延迟流: 需要持续处理事件和更低延迟时选 Flink，并接受更高运维成本;

Spark 也能做流处理，只是默认用微批；Flink 也支持有界数据。别把三者说成互相替代的绝对阵营，先看数据是否有界、延迟要求、状态复杂度和现有集群。
