---
id: 77b5559e-6bf5-4297-9877-00a2eea4e0d8
anki: true
---

# select、poll、epoll 有什么区别，五种 I/O 模型如何工作？

## 常见问题

- 简述 select, poll, epoll 的使用场景以及区别，epoll 中水平触发以及边缘触发有什么不同？
- 简述 Linux 的 I/O模型
- BIO、NIO 有什么区别？怎么判断写文件时 Buffer 已经写满？简述 Linux 的 IO模型

## 概念索引

- 阻塞 I/O: 调用后一直睡眠到数据就绪并复制完成;
- 非阻塞 I/O: 没数据立刻返回错误码，由应用轮询;
- I/O 多路复用: 一次等待多个描述符，谁就绪处理谁;
- 信号驱动: 数据就绪时内核发信号通知应用来读;
- 异步 I/O: 内核完成等待与数据复制后再通知应用，全程不阻塞;
- 水平触发与边缘触发: epoll 的两种通知模式，按缓冲区状态持续提醒或仅在变化时提醒一次;
- 缓冲区: 用户态与内核之间搬运数据的载体，读写的计量单位;

## 五种 I/O 模型分别怎么工作？

- 两阶段模型: 一次读 I/O 分「第一阶段等数据到达内核缓冲区」与「第二阶段把数据从内核复制到用户空间」;

| 模型 | 第一阶段等数据 | 第二阶段复制 | 典型接口 |
| --- | --- | --- | --- |
| 阻塞 | 进程阻塞等待 | 进程阻塞等待 | `read` |
| 非阻塞 | 不断轮询，无数据返 `EAGAIN` | 进程阻塞等待 | `read` + `O_NONBLOCK` |
| 多路复用 | 阻塞在多路复用调用上 | 进程阻塞等待 | `select`、`poll`、`epoll` |
| 信号驱动 | 立刻返回，就绪时收信号 | 进程阻塞等待 | `SIGIO` |
| 异步 | 立刻返回 | 内核复制完成后才回调 | `io_uring`、POSIX AIO |

- 同步边界: 前四种都属同步 I/O，因为第二阶段复制数据期间调用线程仍须等待;
- 真异步: 只有内核把数据全部拷进用户缓冲区后再通知，才算异步 I/O;
- 演进方向: 多路复用把大量连接的「等」合并到单线程，异步 I/O 进一步把「复制」也交给内核;

## select、poll、epoll 有什么区别？

| 项 | select | poll | epoll |
| --- | --- | --- | --- |
| 描述符上限 | `FD_SETSIZE`，默认 1024 | 无固定上限 | 无固定上限 |
| 数据传递 | 位图每次全量拷入内核 | 数组每次全量拷入内核 | `epoll_ctl` 注册一次，内核持久化 |
| 就绪判断 | 内核遍历全部 fd，`O(n)` | 内核遍历全部 fd，`O(n)` | 事件回调挂入就绪链表，`O(1)` |
| 返回内容 | 原地改位图，应用需重扫 | 填 `revents`，应用需重扫 | 只返回就绪的 fd 集合 |
| 触发方式 | 水平触发 | 水平触发 | 水平触发或边缘触发 |

- 内部结构: `epoll` 用红黑树管理关注的 fd，注册设备回调，就绪时挂到就绪链表供 `epoll_wait` 直接取，见 [epoll(7)](https://man7.org/linux/man-pages/man7/epoll.7.html);
- 场景选型: 连接数少且要跨平台用 `select`，超过 1024 且非 Linux 平台用 `poll`，Linux 高并发长连接首选 `epoll`;
- 性能边界: `epoll` 的优势在于「连接多而活跃少」，若几乎所有 fd 同时活跃，回调维护未必比 `poll` 更快;

```c
int ep = epoll_create1(0);
struct epoll_event ev = {.events = EPOLLIN, .data.fd = fd};
epoll_ctl(ep, EPOLL_CTL_ADD, fd, &ev);
struct epoll_event evs[64];
int n = epoll_wait(ep, evs, 64, -1);   // -1 表示永久阻塞
```

## 水平触发与边缘触发有什么不同？

- 水平触发（LT）: 只要缓冲区还有未读数据或可写空间，每次 `epoll_wait` 都会继续通知;
- 边缘触发（ET）: 只在缓冲区状态由无变有那一刻通知一次，后续不再重复提醒;
- 编程要求: 边缘触发必须配合非阻塞 fd，并循环 `read`/`write` 直到返回 `EAGAIN` 为止;
- 漏读风险: 边缘触发下一次没读完，剩余数据会一直滞留在缓冲区且不会再触发事件;
- 取舍: 水平触发不易出错，边缘触发减少无效唤醒与系统调用次数;

```mermaid
sequenceDiagram
  participant K as 内核
  participant A as 应用
  Note over K: 缓冲区到达 100 字节
  K-->>A: LT: 未读完则每次都通知
  K-->>A: ET: 仅状态变化通知一次
  A->>K: 循环 read 直到返回 EAGAIN
```

- 并发控制: `EPOLLONESHOT` 保证同一 fd 同一时刻只被一个线程处理，处理完需重新注册;

## BIO 与 NIO 有什么区别？

- 模型映射: Java BIO 对应同步阻塞 I/O，NIO 对应非阻塞 I/O 配合 I/O 多路复用（`Selector` 底层走 `epoll` 等）;
- 线程模型: BIO 通常一连接一线程，读不到就阻塞; NIO 单线程用 `Selector` 管理成千上万连接，仅处理就绪事件;
- 数据形态: BIO 面向单向字节/字符流，NIO 面向可读写的缓冲区 `Buffer` 与双向通道 `Channel`;
- 传输优化: `FileChannel.transferTo` 可触发内核零拷贝，省去用户态来回搬运;
- 开发代价: NIO 需自行维护半包、粘包与连接状态机，工程中常借助 Netty 封装;

## 怎么判断写文件时 Buffer 已经写满？

- 三个指针: `capacity` 是总容量，`position` 是当前读写位置，`limit` 是本次读写上限;
- 判满条件: 写模式下 `position == limit`（或 `!buffer.hasRemaining()`）即表示 `Buffer` 已写满;
- 写满处理: 写入前检查 `remaining()`，不够时调用 `flip()` 切读模式写出到通道，再 `compact()` 挪走未写完数据回到写模式;
- 通道写满: `channel.write(buf)` 返回 0 表示内核写缓冲区已满，需注册可写事件稍后继续写;
- 越界异常: 已满仍直接 `put` 抛 `BufferOverflowException`，空读抛 `BufferUnderflowException`;

```java
ByteBuffer buf = ByteBuffer.allocate(4096);
while (in.read(buf) != -1) {
  buf.flip();                 // 切换到读模式：limit = position, position = 0
  while (buf.hasRemaining()) {
    out.write(buf);           // 可能只写出部分字节
  }
  buf.compact();              // 保留未写完残余，回到写模式
}
```

- 模式切换: `flip()` 把 `limit` 设为 `position` 并将 `position` 归零，是从写入切换为读出的关键动作;
