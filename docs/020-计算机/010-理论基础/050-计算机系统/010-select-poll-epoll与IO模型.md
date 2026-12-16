---
id: 77b5559e-6bf5-4297-9877-00a2eea4e0d8
anki: true
---

# select、poll、epoll 有什么区别，五种 I/O 模型如何工作？

## 常见问题

- 简述 select, poll, epoll 的使用场景以及区别，epoll 中水平触发以及边缘触发有什么不同？
- 简述 Linux 的 I/O模型
- BIO、NIO 有什么区别？怎么判断写文件时 Buffer 已经写满？简述 Linux 的 IO模型

## 五种 I/O 模型分别怎么工作？

- 两阶段: 读 I/O 分等数据到内核缓冲与复制到用户空间;
- 同步边界: 前四种模型复制阶段线程仍等待，都属同步 I/O;
- 真异步: 内核把数据全部拷入用户缓冲区后才通知应用;
- 演进: 多路复用合并等待，异步 I/O 把复制交给内核;

| 模型 | 第一阶段等数据 | 第二阶段复制 | 典型接口 |
| --- | --- | --- | --- |
| 阻塞 | 进程阻塞等待 | 进程阻塞等待 | `read` |
| 非阻塞 | 轮询，无数据返 `EAGAIN` | 进程阻塞等待 | `read` + `O_NONBLOCK` |
| 多路复用 | 阻塞在多路复用调用上 | 进程阻塞等待 | `select`、`poll`、`epoll` |
| 信号驱动 | 立刻返回，就绪时收信号 | 进程阻塞等待 | `SIGIO` |
| 异步 | 立刻返回 | 内核复制完成后才回调 | `io_uring`、POSIX AIO |

## select、poll、epoll 有什么区别？

| 项 | select | poll | epoll |
| --- | --- | --- | --- |
| 描述符上限 | `FD_SETSIZE`，默认 1024 | 无固定上限 | 无固定上限 |
| 传参与就绪判断 | 每次全量拷位图，内核遍历 `O(n)` | 每次全量拷数组，内核遍历 `O(n)` | 注册一次内核持久化，就绪回调入链表 `O(1)` |
| 返回内容 | 原地改位图，应用需重扫 | 填 `revents`，应用需重扫 | 只返回就绪 fd |
| 触发方式 | 水平触发 | 水平触发 | 水平触发或边缘触发 |

- `epoll`: 红黑树管 fd，就绪挂链表，`epoll_wait` 直接取;
- 选型: 少量跨平台 `select`，超 1024 非 Linux 用 `poll`;
- 高并发: Linux 长连接首选 `epoll`;
- 性能边界: `epoll` 擅长连接多而活跃少，全活跃时未必快;
- 并发边界: 关 fd 与就绪事件同步，防 fd 复用错连接;

## 水平触发与边缘触发有什么不同？

- 水平触发（LT）: 缓冲区可读或可写就每次通知，不易漏;
- 边缘触发（ET）: 只在状态由无变有通知一次，后续不重复;
- ET 要求: 非阻塞并读写到 `EAGAIN`; 未读完滞留且不再通知，易卡死;
- 取舍: LT 省心，ET 少唤醒; 多线程用 `EPOLLONESHOT` 并重注册;

## BIO 与 NIO 有什么区别？

- 模型映射: Java BIO 是同步阻塞，NIO 是非阻塞加多路复用;
- 线程: BIO 一连接一线程; NIO 少量线程管多连接;
- 数据: BIO 是流，NIO 是 `Buffer` 与双向 `Channel`;
- 优化: `transferTo` 可零拷贝; 代价: NIO 要处理半包，常用 Netty;

## 怎么判断写文件时 Buffer 已经写满？

- 三指针: `capacity`/`position`/`limit`; 写模式 `position==limit` 即满;
- 正常流程: 不够时 `flip()` 写出，`compact()` 挪回写模式;
- 通道写满: `channel.write` 只写一部分，返回 0 需等可写事件;
- 溢出: 满时 `put` 抛 `BufferOverflowException`;
- 下溢: 无可读 `get` 抛 `BufferUnderflowException`;
- 易错: `flip()` 设 `limit=position` 并归零，忘调用会读写错位;
