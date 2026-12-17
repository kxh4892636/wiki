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

## 排查顺序是什么？

- 顺序: 先定资源异常（CPU、内存、I/O），再找进程，最后下钻线程与调用栈;
- 手段边界: `top` 看实时快照，`ps` 看瞬时状态，`pidstat`/`perf` 按窗口采样趋势;
- 命令选择: `ss` 查连接，`lsof` 查文件，`df`/`du` 查磁盘，`vmstat`/`iostat` 看内存与 I/O;
- 容器边界: 容器内 `top`/`free` 常显示宿主机值，要按 cgroup 配额与限制判断，别误判进程吃满;

## 如何查看端口被哪个进程占用？

- 首选: `ss -lntp` 列监听端口与进程，普通用户只能看到自己的进程;
- 查连接: `ss -tnp` 再按本地或对端端口筛选，排查谁在连;
- 备选: `lsof -i :8080` 或 `fuser -n tcp 8080` 反查 PID;
- 查不到: 看是否是 `TIME_WAIT`、别的 namespace 或权限不足; 也可从 `/proc/net/tcp` 反查 fd;

## 如何排查 CPU 占用过高？

- 找进程: `top` 按 CPU 排序或 `ps --sort=-pcpu` 定位高消耗进程;
- 下钻线程: `top -H -p pid` 或 `ps -L -p pid` 找热点线程;
- 分态: `pidstat 1` 看 `%usr` 与 `%system`; 用户态高查死循环、GC、锁自旋，内核态高查系统调用与软中断;
- 抓栈验证: `perf top` 抽样热点，必要时 `gdb`/`jstack` 抓栈确认调用路径，再改代码或参数;

## 如何排查内存占用过高？

- 水位: `free -m` 看 `available`，page cache 满可回收，别只看 free 列;
- 排序: `ps` 按 RSS 排序，RSS 含共享库会被重复计算，不能直接相加当总占用;
- 区段: `pmap -x` 或 `/proc/<pid>/smaps` 区分堆、映射文件与共享内存;
- 换页与泄漏: `vmstat 1` 的 `si/so` 持续非零是在换页; 业务平稳但 RSS 涨，用堆快照找增长;

## 如何查看 CPU 荷载？

- 看数值: `uptime` 或 `/proc/loadavg` 看 1/5/15 分钟平均负载;
- 判读: 负载/逻辑核数 > 1 说明有排队; CPU 空闲但负载高多为 I/O 等待或 D 状态进程;
- 核数边界: `nproc`/`lscpu` 看逻辑核数，容器按 cgroup quota 算，不能直接按宿主机核数;

## 如何查看进程与实时滚动日志？

- 进程: `ps aux` 全量，`ps -ef` 带父子关系，`pstree -p` 更直观;
- 日志跟随: `tail -f` 持续滚动，`less +F` 可暂停回看再恢复;
- 内核与系统日志: `dmesg -w` 看内核报错与 OOM，systemd 用 `journalctl -u`;
