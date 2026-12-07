---
id: a63f064f-1436-4ad7-9781-03e4ac615c5d
anki: true
---

# mmap 与零拷贝分别解决什么问题？

## 常见问题

- 简述 mmap 的使用场景以及原理
- 简述 Linux 零拷贝的原理

## 概念索引

- mmap: 把文件或匿名内存直接映射进进程虚拟地址空间;
- VMA: 内核描述一段虚拟地址区间的结构;
- page cache: 内核缓存文件内容的物理页;
- 零拷贝: 尽量消除 CPU 在内核态与用户态之间的数据复制;
- sendfile: 在内核内直接把文件页送到 socket 发送队列的系统调用;
- DMA: 设备直接读写内存而不占用 CPU 的传输机制;
- SG-DMA: 支持分散聚集的 DMA，可直接从 page cache 把数据发给网卡;

## mmap 的原理是什么？

- 惰性映射: `mmap` 只在进程里登记一段 VMA，既不立刻分配物理页也不读文件;
- 缺页载入: 首次访问映射地址触发缺页异常，内核把对应文件页读入 page cache 并建立页表映射;
- 共享映射: `MAP_SHARED` 的写入直接改 page cache，由内核异步回写磁盘，也可用 `msync` 强制落盘;
- 私有映射: `MAP_PRIVATE` 靠写时复制隔离修改，改动只留在本进程，不会写回原文件;
- 内存回收: 文件映射页归属 page cache，内存紧张时干净页可直接丢弃，下次访问再重读;

```c
int fd = open("data.bin", O_RDWR);
char *p = mmap(NULL, len, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0);
p[0] = 'x';                  // 直接写 page cache，由内核回写
msync(p, len, MS_SYNC);      // 需要立刻落盘时调用
munmap(p, len);
```

- 对照 read: `read` 必须把数据从 page cache 再拷贝进用户缓冲区，`mmap` 通过页表共享省掉这次复制;

## mmap 适合哪些场景？

- 大文件随机读写: 省掉用户缓冲区拷贝，按 4 KiB 页按需载入;
- 进程间共享: `MAP_SHARED` 映射同一文件，或 `MAP_ANONYMOUS` 配合 `fork` 共享内存;
- 动态库加载: 多个进程把同一份只读代码页映射到各自地址空间;
- 大块内存分配: `malloc` 对大块内存直接用匿名 `mmap` 申请与归还;
- 设备寄存器映射: 把硬件寄存器映射进用户态，减少系统调用;
- 不适用场景: 小文件频繁映射与解除会带来页表维护与 TLB 刷新开销，不如直接 `read`;

## 传统读写为什么慢？

```text
read + write 一次文件转发:
  磁盘 -> page cache (DMA) -> 用户缓冲区 (CPU) -> socket 缓冲区 (CPU) -> 网卡 (DMA)
  共 4 次数据复制（2 次 DMA + 2 次 CPU），4 次用户态与内核态切换
```

- 多余拷贝: 数据在内核与用户缓冲区之间来回搬运，两次 CPU 复制白白消耗算力与内存带宽;
- 频繁切换: `read` 与 `write` 各经历进入内核与返回用户态两次切换，共 4 次上下文切换;
- 本质痛点: 静态文件转发等场景根本不修改内容，数据经过用户态毫无意义;

## 零拷贝有哪几种实现？

| 方式 | DMA 复制 | CPU 复制 | 上下文切换 | 适用 |
| --- | --- | --- | --- | --- |
| `read` + `write` | 2 | 2 | 4 | 用户态需修改数据 |
| `mmap` + `write` | 2 | 1 | 4 | 用户态需读取内容 |
| `sendfile`（无 SG-DMA） | 2 | 1 | 2 | 文件到 socket 直传 |
| `sendfile` + SG-DMA | 2 | 0 | 2 | 网卡支持分散聚集，真正零 CPU 复制 |
| `splice` | 2 | 0 | 2 | 经内核管道在任意两类 fd 间零拷贝 |

- 核心思路: 避免数据进入用户态，并让内核只传递 page cache 页描述符而非逐字节搬运;
- `sendfile`: 一次系统调用完成文件到 socket 发送，配 SG-DMA 后网卡直接从 page cache 取数，见 [sendfile(2)](https://man7.org/linux/man-pages/man2/sendfile.2.html);
- 限制: 传输中途无法改动字节内容，故应用层压缩与 TLS 加密仍需回用户态或走内核 TLS;
- 典型应用: Nginx 发送静态文件、Kafka 将磁盘日志段直接发往消费者都默认走 `sendfile`;

```mermaid
flowchart LR
  A["磁盘"] -->|DMA| B["page cache"]
  B -->|仅传页描述符| C["socket 缓冲"]
  B -.->|SG-DMA 直读| D["网卡"]
  C -->|指示位置与长度| D
```

- 取舍: 零拷贝大幅降低 CPU 与内存带宽占用，但对超大文件可能冲刷 page cache，常配合直接 I/O 或异步 I/O 权衡;
