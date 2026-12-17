---
id: 2f960187-809b-4819-b822-f277553f21dc
anki: true
---

# MapReduce 的原理是什么？

## 常见问题

- 简述 MapReduce 的原理
- MapReduce 为什么慢？和 Spark、Flink 有什么区别？

## 核心模型术语

- MapReduce: 把批处理拆成 Map（映射）与 Reduce（归约）两阶段的编程模型; 流程与示例见 [MapReduce Tutorial](https://hadoop.apache.org/docs/stable/hadoop-mapreduce-client/hadoop-mapreduce-client-core/MapReduceTutorial.html);
- HDFS（Hadoop Distributed File System）: Hadoop 的分布式文件系统，按块存储并支撑计算的数据本地性; 设计见 [HDFS Architecture](https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html);
- Map 与 Reduce: Map 把输入记录转成键值对，Reduce 按键聚合结果; 先分清逻辑落在哪个阶段，再谈调优;
- Combine（局部合并）: Map 端对同键做局部合并的优化，只适用于满足结合律与交换律的操作; 求平均要同时带计数，不能只合并均值;
- Shuffle（洗牌）: Map 与 Reduce 之间按 key 重组数据的阶段，也是网络、排序与落盘开销的主要来源;
- 提问方向: 可问某段聚合逻辑应放 Map 还是 Reduce、Combine 会不会改变结果;

## 瓶颈与调优术语

- Input Split（输入分片）: 输入切分单元，分片数决定 Map 任务数; 小文件过多会放大任务与调度开销;
- Spill（溢写）: Map 输出缓冲区写满后排序落盘的中间文件; 缓冲区过小或归并路数过多都会放大磁盘开销;
- Data Locality（数据本地性）: 调度尽量把 Map 放到数据所在节点，减少跨节点传输; 跨机架流量大时先查本地性级别;
- Speculative Execution（推测执行）: 对慢任务另起副本，先完成者为准; 有副作用的输出必须可覆盖且可重入;
- Data Skew（数据倾斜）: 少数 key 的数据量远大于其他 key，拖慢个别 Reduce; 先看任务耗时分布再调分区;
- 幂等写出: 失败重跑与推测执行都要求写出可覆盖，不能追加写; 见[API 幂等设计](./035-API幂等设计.md);

## Spark 与 Flink 对照术语

- RDD（Resilient Distributed Dataset，弹性分布式数据集）: Spark 的核心数据抽象，用血缘记录变换并尽量在内存复用中间结果; 见 [RDD Programming Guide](https://spark.apache.org/docs/latest/rdd-programming-guide.html);
- DAG（Directed Acyclic Graph，有向无环图）: Spark 把一组变换组织成图后再统一调度，减少迭代计算中的中间落盘;
- Lineage（血缘）: RDD 记录自己由哪些数据经过哪些变换得到，分区丢失时按血缘重算; 长血缘重算慢，关键处要检查点;
- Stream Processing（流处理）: 按事件持续处理的模型，Flink 以它为核心，延迟低于批处理; 见 [Apache Flink 文档](https://nightlies.apache.org/flink/flink-docs-stable/);
- Micro-batch（微批）: 把流切成小批处理的折中模型，Spark Structured Streaming 常用，延迟与状态语义介于批处理与事件流之间;
- 选型判断: 离线大规模批处理看吞吐与成本，多轮迭代优先 Spark，持续低延迟与事件时间语义优先 Flink;

## 怎么用术语提问和查证?

- 权威入口: 原理与参数先查 Hadoop、Spark、Flink 官方文档，再对照当前版本与默认值;
- 提问方向: 问「为什么慢」时带上阶段、数据量、倾斜与落盘量，比只问原理更容易得到可验证的答案;
- 事实边界: 配置项默认值与版本特性变化快，需要时查官方文档或让 AI 生成，不背参数表;
