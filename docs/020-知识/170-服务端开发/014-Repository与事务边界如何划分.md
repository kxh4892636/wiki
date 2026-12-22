---
id: bc768804-5c22-4540-8fe6-3555cdc1de3c
anki: true
---

# Repository 与事务的边界应该怎样划分？

## 常见问题

- Repository 的存储边界划在哪？
- Repository 接口与实现长什么样？
- 事务边界怎么划，有哪些硬规则？

本篇讲 Repository 职责、接口归属、事务边界、远程调用禁忌与隔离造成的读不到。


## Repository 的存储边界划在哪？

- 接口: 业务侧只暴露需要的查找、保存与删除
- 实现: SQL、ORM 放基础设施层，返回领域对象或集合
- 不泄漏: 不把游标、查询构造器或连接句柄交给业务

## Repository 接口与实现长什么样？

```go
type OrderRepository interface {
	Find(ctx context.Context, id int64) (*Order, error)
	Save(ctx context.Context, o *Order) error
}
type PayService struct {
	repo OrderRepository
	tx   Transactor // 由外层注入事务管理抽象
}
```

- 消费方定义: 业务只声明 `Find`、`Save` 等所需操作
- 实现外层: 适配器把唯一约束、断连翻译成领域失败
- 好处: 单测可传真实现覆盖未找到、冲突等分支

## 事务边界应该放在哪？

```mermaid
sequenceDiagram
  participant S as 支付 Service
  participant T as 事务
  participant R as Repository
  S->>T: 开始支付用例事务
  S->>R: 扣减账户 A
  S->>R: 增加账户 B
  alt 两步都成功
    S->>T: 提交
  else 任一步失败
    S->>T: 回滚，A 与 B 都不改变
  end
```

- 读图：两个仓储写入共用同一事务，全部成功才提交，任一步失败整体回滚。

- 归属: 一个用例多次写入须同时成功，由 Service 开事务
- 反例: 两仓储各自提交，第一步后崩溃会只完成一半
- 传递: 事务内读写共用同一句柄，重试只在事务外层做

## 事务里为什么不能做远程调用？

- 持锁: 等 RPC、MQ 或用户输入会拉长持锁与占用连接
- 不一致: 远程调用成功而本地回滚，消息已发也收不回
- 替代: 可靠事件写本地发件箱，与业务更新同事务提交

## 事务隔离还会带来哪些误判？

- 读写不同连接: 连接 A 未提交，连接 B 自然查不到
- 忘提交: 显式事务没 commit，连接归还时回滚
- 快照与从库: 读快照太旧或主从延迟会造成短暂查不到

## 代码形态示例

```ts
// 伪代码：事务抽象由外层注入，业务用例只陈述边界。
await tx.within(async (db) => {
  await accounts.debit(db, from, amount);
  await accounts.credit(db, to, amount);
});
```

- 伪代码：两个仓储操作共享同一个 `db` 事务句柄
- 抛错即整体回滚，因此远程调用与通知尽量移到事务外

## 什么情况下不必包事务？

- 单条语句: 数据库已保证原子性，不必再套事务包装
- 纯读: 单次查询通常不用，但多次查询要同一快照时例外
- 判据: 只保护必须一起成功或失败的状态变化

