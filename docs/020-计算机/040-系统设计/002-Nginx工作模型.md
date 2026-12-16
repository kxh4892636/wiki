---
id: 4d736a83-2f3b-4312-8565-727641843990
anki: true
---

# Nginx 的工作模型是什么, 为什么它性能高?

## 常见问题

- 简述 Nginx 的工作模型，为什么 Nginx 性能如此高？
- Nginx 影响并发性能的关键参数如何配置与估算？

## 进程模型是怎样的?

```mermaid
flowchart LR
  M[master] --> W1[worker 1]
  M --> W2[worker 2]
  M --> WN[worker N]
  M --> CM[cache manager]
  M --> CL[cache loader]
```

- master: 不处理请求, 只解析配置、fork worker、转发信号;
- worker 数: 与 CPU 核数对齐, `worker_processes auto` 即按核数;
- reload: 新 worker 接管新连接，老 worker 处理完存量再退出;
- 共享内存: 连接数、限流计数与缓存元数据放 shared zone;

## 一个 worker 怎么扛上万连接?

- 单线程事件循环: 每 worker 一线程，无线程切换与锁;
- 网络异步: 连接放进 epoll，`epoll_wait` 只返回就绪 fd;
- 状态机: 每个连接是可中断步骤的状态机，如读头、回源、回写;
- 每连接成本: 一个 fd 加少量内存，上限由 fd 与内存决定;
- 空闲时: 无就绪事件时 `epoll_wait` 挂起，几乎不占 CPU;

## 这套模型的边界在哪?

- 单核: 一个事件循环只吃一核，多核靠多 worker 加 SO_REUSEPORT;
- 阻塞: 同步 DNS、磁盘读或 sleep 会拖住该 worker 的全部连接;
- 密集计算: TLS 握手、压缩、序列化要交给线程池;
- 惊群: 用 EPOLLEXCLUSIVE 或 reuseport 缓解多 worker 争抢;
- 内核上限: somaxconn、fd 上限或 socket 内存不够时改配置无效;

## 高性能还来自哪些设计?

- 内存池: 按连接与请求分配，减少 malloc 与 free;
- 连接复用: upstream 配 keepalive，省掉反复握手与慢启动;
- 零拷贝: `sendfile on` 让静态文件从页缓存直接进网卡;
- 模块裁剪: 编译期只留需要的模块，减少分支与内存;

## 关键参数怎么配?

| 参数 | 作用 | 经验值 |
| --- | --- | --- |
| worker_processes | worker 数 | auto, 等于核数 |
| worker_connections | 单 worker 连接数 | 1024 到 4096 |
| worker_rlimit_nofile | 进程 fd 上限 | 不低于连接数的两倍 |
| keepalive_timeout | 空闲长连接回收 | 30 到 75 秒 |

- 最大并发: worker 数乘以 worker_connections;
- 反向代理折算: 每条客户端连接还占一条后端连接，按除以 2 估算;
- 系统层: 同时调 `ulimit -n` 与 `net.core.somaxconn`，否则配置无效;
- 瓶颈判断: 只做静态资源时通常先撞带宽，不是连接数;
