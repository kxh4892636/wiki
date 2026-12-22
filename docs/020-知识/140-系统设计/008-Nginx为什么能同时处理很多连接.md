---
id: f8c6c6b8-bdc4-403d-86dc-c90bc6aed7c8
anki: true
---

# Nginx 为什么能同时处理很多连接，上限由什么决定？

## 常见问题

- 简述 Nginx 的工作模型，为什么 Nginx 性能如此高？
- Nginx 影响并发性能的关键参数如何配置与估算？

## 知识点清单

- 进程模型: master 管 worker，worker 接连接;
- 事件驱动: 非阻塞 I/O 加事件通知，少进程管多连接;
- 阻塞边界: worker 内同步阻塞会拖住全部连接;
- 并发上限: worker 数 × 每 worker 连接数；代理请求占两份;

## master 与 worker 如何分工？

- master: 读配置、管 worker，不直接处理请求;
- worker: 接收并处理连接，多 worker 分摊 CPU;
- 收益: 管理面稳定，worker 可多核扩展并平滑重载;

```mermaid
flowchart TB
 M[master：读配置、管 worker] -.->|管理| W1[worker 1]
M -.->|管理| W2[worker 2]
 C[客户端连接] --> W1
 C --> W2
 W1 --> E[epoll 只返回就绪事件]
 W2 --> E
 E --> U[非阻塞处理读写与上游]
```
读图：master 不接业务，worker 靠事件通知复用连接；某个 worker 一旦同步阻塞，它管理的其他连接也停等。

## worker_processes 设多少？

- 默认: [worker_processes](https://nginx.org/en/docs/ngx_core_module.html#worker_processes) 为 1，并非自动;
- 推荐: 拿不准时从 CPU 核数起步，`auto` 可探测;
- 实践: 核越多不必然越好，I/O 或锁竞争可能先成瓶颈;

## 一个 worker 为什么能管很多连接？

- 事件通知: Linux 用 epoll，只返回已就绪连接;
- 非阻塞: 暂不可读写就先处理别的连接，不必每连接一个线程;
- 参考: [Nginx 事件模型](https://nginx.org/en/docs/events.html)会按平台自动选择高效方法;

## 什么会拖住整个 worker？

- 阻塞来源: 同步 DNS、慢磁盘、长时间计算或阻塞式读写;
- 后果: 该 worker 内其他连接也等不到处理，尾延迟升高;
- 出路: 异步化、线程池或拆走 CPU 密集任务;

## 连接上限怎么估算？

- 粗算: 4×1024=4096 连接；每条代理请求占两连接，约 2048 并发;
- 系统限制: 放开开文件数上限，并核对内存与带宽;

- 连接上限: [Nginx 文档](https://nginx.org/en/docs/ngx_core_module.html#worker_connections)称默认 512，含上游连接;
## 除了事件循环还有哪些优化？

- 内存池: 批量管理小块内存，减少分配次数与碎片;
- 连接复用: keepalive 复用上游连接，省去反复握手;
- 零拷贝: sendfile 由内核发送文件，减少内存复制;

## 并发估算为何不等于压测结果？

- 公式: 理论上限只说明连接数，不说明业务 QPS;
- 实测: 逐步加压看吞吐、P99、错误率和 CPU、带宽拐点;
- 核对: worker 数、连接数、文件描述符与上游容量一致;
