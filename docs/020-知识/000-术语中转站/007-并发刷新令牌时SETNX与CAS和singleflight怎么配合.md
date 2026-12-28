---
id: 6b336020-3f07-4daa-afc2-4289658a8b44
anki: true
slug: /知识/术语中转站/6b336020-3f07-4daa-afc2-4289658a8b44
---

# 并发刷新令牌时 SETNX、generation CAS、singleflight 与 owner 安全怎么配合？

## 常见问题

- SetNX generation CAS的含义
- 并发刷新为什么会重复换新？
- singleflight 解决什么问题？
- 锁过期后怎样避免误删或写回？

## 知识点清单

- SETNX: 键不存在时才占位成功;
- owner token: 锁值写唯一标识，只删自己的锁;
- generation CAS: 版本匹配才写回;
- singleflight: 同进程并发请求合并一次;
- 边界: 租约锁会过期，需 CAS 与幂等.

## 为什么并发刷新需要协调？

- 场景: 多个请求同时刷新同一令牌;
- 后果: 重复换新消耗轮换链;
- 目标: 只让一个执行者刷新.

## SETNX 与 owner 安全怎么用？

- 加锁: `SET key token NX PX ttl` 原子占位;
- owner: 比较锁值再删除，避免误删;
- 租约: 锁可能提前过期，缩小临界区.

## generation CAS 防什么？

- 版本: 每次刷新生成新 generation;
- 写回: 带旧版本条件，仍是最新才写;
- 防旧写: 旧请求晚到会失败并重读.

## singleflight 解决什么？

- 同进程: 相同 key 合并为一次调用;
- 跨进程: 不共享，跨实例仍要锁与 CAS;
- 注意: 设置等待超时与错误返回.

## 三者怎样配合，失败看什么信号？

- 顺序: singleflight → SETNX → 刷新 → CAS → 释放;
- 失败: CAS 挡住旧写回，重复刷新要告警;
- 例子: Web 授权码客户端加共享 KV 存 generation.
