---
id: ca8ad5d8-1cef-45a0-be3e-7a5c887fae70
anki: true
---

# 线上排查该用哪些 Linux 命令？

## 常见问题

- 简述几个常用的 Linux 命令以及他们的功能
- Linux 下如何查看端口被哪个进程占用？
- Linux 下如何排查 CPU 以及 内存占用过多？
- Linux 下如何查看 CPU 荷载，正在运行的进程，某个端口对应的进程？
- Linux 如何查看实时的滚动日志？

## 常用命令各自负责什么？

- 排查顺序: 先定资源异常，再找进程，最后下钻线程与调用栈;
- 快照: `top` 实时，`ps` 快照，`pidstat`/`perf` 按窗口采样;
- 网络与文件: `ss` 查连接端口，`lsof` 查文件，`df`/`du` 查磁盘;
- 内存与 I/O: `free` 看水位，`vmstat` 采样，`iostat` 看磁盘等待;
- 日志: 应用 `grep`/`tail`，systemd `journalctl`，内核 `dmesg`;
- 容器: 容器内 `top`/`free` 显示宿主机值，按 cgroup 配额判断;

## 如何查看端口被哪个进程占用？

- 首选: `ss -lntp` 列监听端口与进程，普通用户看不到别人的;
- 连接: `ss -tnp` 加条件按本地或对端端口筛选;
- 备选: `lsof -i :8080` / `fuser -n tcp 8080` 查 PID;
- 查不到: 看端口 `TIME_WAIT`，或进程在独立 namespace;
- 原理: `/proc/net/tcp` 记端口与 inode，可反查 fd;

## 如何排查 CPU 占用过高？

- 进程: `top` 按 CPU 排序或 `ps --sort=-pcpu`;
- 线程: `top -H -p pid` 或 `ps -L -p pid`;
- 抓栈: `perf top` 抽样热点，必要时 `gdb`/`jstack` 抓栈;
- 用户/内核态: `pidstat 1` 看 `%usr` 与 `%system`;
- 诱因: 死循环、正则回溯、Full GC、锁自旋、软中断打满;

```mermaid
flowchart LR
  A["top 找高 CPU 进程"] --> B["top -H 找热点线程"]
  B --> C["perf 或抓栈"]
  C --> D["分用户态与内核态"]
  D --> E["回到代码或内核路径"]
```

## 如何排查内存占用过高？

- 水位: `free -m` 看 `available`，page cache 满属正常;
- 进程排序: `ps` 按 rss 排序，RSS 含共享库不可相加;
- 区段: `pmap -x`/`smaps` 区分堆、映射文件与共享内存;
- 换页: `vmstat 1` 的 `si/so` 持续非零说明在换页;
- 泄漏: 业务平稳而 RSS 单调涨，用堆工具对比快照找增长;

## 如何查看 CPU 荷载与实时日志？

- 荷载: `uptime` 或 `/proc/loadavg` 看 1/5/15 分钟;
- 判读: 负载/逻辑核数>1 排队; CPU 空闲但负载高多为 I/O 或 D 状态;
- 核数: `nproc`/`lscpu` 看逻辑核，容器按 cgroup quota;
- 进程: `ps aux` 全量，`ps -ef` 带父子，`pstree -p`;
- 日志: `tail -f` 跟随，`less +F` 暂停再恢复; `dmesg -w` 看内核/OOM;
