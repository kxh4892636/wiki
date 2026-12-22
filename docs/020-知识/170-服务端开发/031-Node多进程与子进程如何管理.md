---
id: c35c2ccc-0e9e-47d6-8182-6395921bcc75
anki: true
---

# Node 的 child_process 与 cluster 如何选型、通信并在失败时收尾？

## 常见问题

- `exec`、`execFile`、`spawn`、`fork` 怎么选？
- 子进程有哪些退出、输出与清理边界？
- cluster 如何共享端口并守护 worker？

Node 的单进程适合 I/O 并发，但独立进程仍用于执行外部程序、隔离崩溃风险与利用多核。child_process 管理任意子进程，cluster 在此之上专门管理共享监听端口的 Node worker 进程。

## exec、execFile、spawn、fork 怎么选？

```mermaid
flowchart TD
  A["要运行什么？"] -->|"外部可执行文件，参数为数组"| B["execFile 或 spawn"]
  A -->|"shell 管道、重定向等命令字符串"| C["exec：经 shell，输出进内存"]
  A -->|"Node 模块且要 IPC 消息"| D["fork：spawn 加 IPC 通道"]
```

- 读图：按要运行的对象选入口，外部程序用 execFile 或 spawn，需要消息通道才用 fork。

- `exec` 经 shell 并缓冲输出，受 `maxBuffer` 限制
- 用户输入别拼 shell；优先程序与参数数组传参
- spawn 流式；fork 带 IPC；execFile 默认不走 shell

依据见 [Node child_process 文档](https://nodejs.org/api/child_process.html)。环境变量与工作目录也会传给子进程，敏感值不要无意透传。

## 子进程输出、退出与资源如何收尾？

- pipe 输出必须消费，否则缓冲满后子进程阻塞
- `exit` 是进程结束；`close` 还等 stdio 关闭
- 启动失败触发 `error`；要限并发、设超时并回收句柄

`exit` 与 `close` 区别及 `unref` 语义见 [Node child_process](https://nodejs.org/api/child_process.html)。旧笔记的 Promise 封装只处理 `close` 且把错误串当异常，会漏启动失败与信号终止，这里只保留判断规则。

## cluster 怎样共享端口并守护 worker？

- `cluster.fork` 建 worker，共享监听端口
- 主进程按连接轮询；内存不共享，会话放外部存储
- `exit` 可重启但要防崩溃循环，重启要退避限次

官方示例与调度策略见 [Node cluster 文档](https://nodejs.org/api/cluster.html)。cluster 适合复用同一 Node 程序的多核扩展；需要独立运行时或外部二进制时直接使用 child_process 或进程管理平台。

## 多进程与 worker_threads 如何取舍？

- 子进程隔离崩溃但通信要序列化复制，适合外部程序
- CPU 密集 JS 用工作线程；外部命令与独立服务用子进程
- 共享内存用 `SharedArrayBuffer` 或转移 ArrayBuffer
