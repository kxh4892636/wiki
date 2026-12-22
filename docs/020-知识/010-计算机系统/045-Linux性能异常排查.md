---
id: 00bbf23c-8ea7-47b2-9eec-d97fbfbd23eb
anki: true
---

# Linux 资源异常时，怎样从指标分诊到进程与日志？

## 常见问题

- 简述几个常用的 Linux 命令以及他们的功能
- Linux 下如何查看端口被哪个进程占用？
- Linux 下如何排查 CPU 以及 内存占用过多？
- Linux 下如何查看 CPU 荷载，正在运行的进程，某个端口对应的进程？
- Linux 如何查看实时的滚动日志？

## 知识点清单

- 排查主线：先定资源与时间线，再下钻到进程和代码;
- 平均负载：R 与 D 状态任务的均值，不是 CPU 使用率;
- 内存口径：空闲低可能是页缓存，RSS 含共享页，压力看换页与 OOM;
- 端口与磁盘：查监听连接定位进程，查已删除但仍打开的文件解释空间;

下面以 Linux 为主。命令只是入口，真正的判断来自每个指标的定义、采集范围和当前时间窗口。

## 排查为什么先看资源再看代码？

- 先分类：用趋势区分 CPU、内存、磁盘 I/O、网络或等待;
- 再下钻：从资源到进程、线程、调用栈或日志，别先猜代码;
- 看时间线：记故障起止与近期变更，把指标和日志对齐到同一时段。

容器和服务还受 cgroup（控制组）限额约束。Linux 的[cgroup v2 文档](https://docs.kernel.org/6.18/admin-guide/cgroup-v2.html)说明：`cpu.max` 限制 CPU 带宽，内存触及 `memory.max` 且无法回收时会在组内触发 OOM。宿主机看起来有余量，不代表某个容器没有被限额卡住；先确认自己看的是哪一层视图。

## 平均负载为什么不是 CPU 使用率？

- 口径：load average 统计 R 与 D 状态任务，不是 CPU 百分比;
- 读法：4 核负载 8 不表示 CPU 跑满，可能有任务卡在 D 状态;
- 验证：结合每核 CPU 分态与 D 状态进程，别只看一个数。

Linux man-pages 6.20 的 [proc_loadavg(5)](https://man7.org/linux/man-pages/man5/proc_loadavg.5.html)（2026-02-08）写明：前三个数是运行队列中 R 状态或等待 I/O 的 D 状态任务数在 1、5、15 分钟上的平均。四核机负载为 8 而 CPU 使用率很低时，先怀疑有任务卡在不可中断等待，而不是直接加 CPU。

## CPU 高时怎样区分用户态、内核态和等待？

- 用户态高：多是业务计算或空转，用采样栈验证热点再优化;
- 内核态高：查系统调用、缺页、中断或锁争用，别只盯业务;
- 等待与窃取：wa 是等 I/O，st 是被宿主机拿走的 CPU 时间。

procps-ng 的 [top(1) 手册](https://man7.org/linux/man-pages/man1/top.1.html)把 CPU 时间拆成 us、sy、ni、wa、hi、si、st 等口径：wa 是等待 I/O 完成的时间，hi、si 是硬中断和软中断，st 是虚拟化环境被宿主机拿走的比例。高 wa 只说明 CPU 有空闲时仍在等 I/O，不说明是哪块盘慢；高 st 说明客户机自己怎么优化都可能受限。用户态高也要用采样剖析或调用栈证据区分真计算与忙等。

## 内存紧不紧，先看哪些指标？

- 可用内存：free 低可能只是页缓存，MemAvailable 估算可用量;
- 进程占用：RSS 是驻留物理页且含共享页，跨进程相加会重复算;
- 压力信号：频繁换页或 OOM 才说明紧，容器还可能先撞自身上限。

Linux 6.16 的[内核文档](https://docs.kernel.org/6.16/filesystems/proc.html)解释：`MemAvailable` 估算的是在不换出的前提下启动新应用还能用多少内存，会考虑可回收的页缓存等，而不是只报完全空闲的页。进程的 VmRSS 会在共享页上重复计算；[proc_pid_statm(5)](https://man7.org/linux/man-pages/man5/proc_pid_statm.5.html)还提示 RSS 值受内核统计优化影响并不精确，要细看可用 `/proc/pid/smaps_rollup`，其中的 PSS 按共享比例摊分占用（[proc_pid_smaps_rollup(5)](https://man7.org/linux/man-pages/man5/proc_pid_smaps_rollup.5.html)）。

## 怎样区分缓存、分配器留存和泄漏？

- 缓存：页缓存等有上限或可随压力回收，内存涨不代表泄漏;
- 留存：分配器保留空闲块，RSS 停在峰值不代表对象还活着;
- 泄漏：请求完成后仍持续上涨，常见于未关连接与无界队列。

判断要看固定负载下的长期趋势和剖析证据，而不是一次快照：如果停顿或回收后目标对象仍被引用路径持有，才更支持泄漏判断。

算一个最小对照：两个进程各有 200 MiB 私有匿名页，并共享同一份 300 MiB 文件页。把两者 RSS 直接相加会得到 1,000 MiB，但按物理页只算一次是 `300 + 200 + 200 = 700 MiB`。PSS 把共享页各摊 150 MiB，所以每个进程约 350 MiB，两个 PSS 相加正好 700 MiB。紧急时可以限流、回滚或重启止血，但重启会清掉现场，应先尽量保存趋势和堆剖析材料再定位根因。

## 端口和连接怎样定位，为什么查不到？

- 查监听：`ss -ltnp` 列出 TCP 监听及进程号，定位占用者;
- 查不到：可能漏查已建立连接、权限不足，或进程在别的网络命名空间;
- 隔离范围：网络命名空间隔离端口与套接字，容器内只看自身视图。

[ss(8)](https://man7.org/linux/man-pages/man8/ss.8.html)中 `-l` 只显示监听套接字，`-p` 显示使用套接字的进程。默认必须用 `-a` 才把监听和非监听连接都列出；非特权用户通常看不到其他用户进程的完整信息。[network_namespaces(7)](https://man7.org/linux/man-pages/man7/network_namespaces.7.html)说明命名空间会隔离端口号和套接字命名空间，因此宿主机看不到容器内某进程占用端口，并不矛盾。

## 磁盘空间和 I/O 异常怎么分？

- 空间满：比较文件系统容量与目录占用，不一致常因已删除仍打开的文件;
- 空间够却慢：看设备利用率、排队和 I/O 等待，区分小 I/O 与存储延迟;
- 内存压力：换页和脏页回写也会让磁盘很忙，根因不在存储。

[lsof(8)](https://man7.org/linux/man-pages/man8/lsof.8.html)中 `+L1` 用来选出已解除链接却仍被打开的文件。文件被删除只是目录项消失，只要进程还握着文件描述符，数据块就不会释放，`df` 仍会算它占用；这时让持有进程关闭文件或平滑重启，空间才会回来。

## 实时日志和系统日志如何配合？

- 业务日志：`tail -f` 跟追加内容；轮转后改用 `-F` 重开;
- 系统日志：应用日志不足时查 journal、退出原因与内核 OOM 记录;
- 对齐时间：记故障时刻和时区，再对照应用、服务管理器和内核日志。

GNU coreutils 手册说明 `tail -F` 等价于按文件名跟随并在失败时重试，适合日志被轮转替换的场景（[tail 调用文档](https://www.gnu.org/software/coreutils/manual/html_node/tail-invocation.html)）。[journalctl](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)读取 systemd-journald 收集的日志，可用 `-f` 持续跟随；进程被 OOM 杀死时可能来不及写业务日志，服务管理器的退出原因与内核记录更可靠。

```mermaid
flowchart TD
    A["发现异常"] --> B{"先出现哪类信号"}
    B -->|"load 高、CPU 低"| C["查 D 状态任务与 I/O 等待"]
    B -->|"CPU 高"| D["分 us/sy/wa/st，再采样热点栈"]
    B -->|"内存吃紧"| E["看 MemAvailable、换页、RSS/PSS 与 cgroup 限额"]
    B -->|"端口或磁盘异常"| F["ss 查连接；df/du/lsof 查空间"]
    C --> G["对齐同一时间线的日志与近期变更"]
    D --> G
    E --> G
    F --> G
```

读图要点：先用指标把异常分到不同支路，再带着证据下钻；不要一开始就沿业务代码盲猜。
