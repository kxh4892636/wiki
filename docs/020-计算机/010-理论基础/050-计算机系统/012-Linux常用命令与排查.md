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

## 概念索引

- 进程视图: `ps` 与 `top` 给出进程和资源的快照与实时视图;
- 端口归属: 从监听 socket 反查持有它的进程;
- 负载: 处于可运行与不可中断状态任务的平均长度;
- 采样: `pidstat` 与 `perf` 按时间窗口持续观测;
- 日志流: 跟随文件或系统日志尾部实时输出;
- 排查顺序: 先定资源类型，再定位进程，最后看线程与调用栈;

## 常用命令各自负责什么？

| 命令 | 作用 | 常用参数 |
| --- | --- | --- |
| `top` | 实时进程与整体资源 | `-H` 看线程，`-p` 看指定进程 |
| `ps` | 进程静态快照 | `aux`、`-eo pid,ppid,stat,pcpu,comm` |
| `ss` | socket 统计与连接 | `-lntp` 监听端口加进程 |
| `lsof` | 打开的文件与端口 | `-i :8080`、`-p <pid>` |
| `df` / `du` | 磁盘容量与目录占用 | `-h`、`--max-depth=1` |
| `free` | 内存与交换区 | `-m`、`-h` |
| `vmstat` | 采样 CPU、内存、I/O、切换 | `vmstat 1 5` |
| `iostat` | 磁盘吞吐与等待 | `-x 1` |
| `grep` / `awk` | 日志文本过滤与按列统计 | `-rn`、`-E`、`awk '{print $1}'` |
| `journalctl` | systemd 服务日志 | `-u 服务名 -f` |

- 组合思路: `top` 找异常大头，`ps` 精确筛选，`ss` 与 `lsof` 定位网络和文件句柄;
- 容器注意: 容器内默认 `top` 与 `free` 的总资源常显示宿主机数值，需结合 cgroup 配额判读;

## 如何查看端口被哪个进程占用？

- 首选: `ss -lntp` 列出 TCP 监听端口与对应进程，`-p` 显示进程名需 root 权限;
- 查连接: `ss -tnp state established '( sport = :8080 )'` 查看已建立连接归属;
- 备选: `lsof -i :8080` 或 `fuser -n tcp 8080` 直接返回占用进程 PID;
- 内核源头: `/proc/net/tcp` 以十六进制记录端口与 inode，可反查 `/proc/*/fd`;
- 老命令: `netstat -tunlp` 功能类似 `ss`，但在现代发行版中已逐步废弃;

```bash
ss -lntp | grep 8080
lsof -i :8080
fuser -n tcp 8080
```

- 查不到时: 端口可能在独立网络 namespace，或处于 `TIME_WAIT` 状态，用 `ss -tan` 核对;

## 如何排查 CPU 占用过高？

- 定位进程: `top` 按 `P` 按 CPU 排序，或 `ps -eo pid,pcpu,comm --sort=-pcpu | head`;
- 定位线程: `top -H -p <pid>` 或 `ps -L -p <pid> -o tid,pcpu` 找出热点线程;
- 抓取调用栈: `perf top -p <pid>` 实时抽样热点函数，`gdb` 或 `jstack` 抓完整线程栈;
- 区分态占比: `pidstat -u -t -p <pid> 1` 区分用户态 `%usr` 与内核态 `%system`;
- 内核态偏高: `perf top` 中多为 `sys` 或 `softirq`，重点排查系统调用频率与网卡中断;
- 常见诱因: 业务死循环、正则回溯、频繁 Full GC、锁自旋争抢、网络软中断打满;

```mermaid
flowchart LR
  A["top 找高 CPU 进程"] --> B["top -H 找热点线程"]
  B --> C["perf top 或抓栈"]
  C --> D["区分用户态与内核态"]
  D --> E["回到代码或内核路径"]
```

## 如何排查内存占用过高？

- 全局水位: `free -m` 重点看 `available` 而非 `free`，因为 page cache 可随时回收;
- 进程排序: `ps -eo pid,rss,vsz,comm --sort=-rss | head`，注意 `RSS` 含共享库不可简单相加;
- 区段明细: `pmap -x <pid>` 或 `/proc/<pid>/smaps` 区分匿名堆页、映射文件与共享内存;
- 换页观测: `vmstat 1` 的 `si/so` 持续非零说明物理内存吃紧正在频繁换页;
- 排除缓存: page cache 占满空闲内存属正常现象，不算应用内存泄漏;
- 定位泄漏: 业务量平稳而 RSS 单调上涨时，用堆分析工具比对两次快照找出增长对象;

## 如何查看 CPU 荷载与实时日志？

- 查看荷载: `uptime` 或 `cat /proc/loadavg`，给出过去 1、5、15 分钟的平均负载;
- 荷载判读: 负载反映可运行与不可中断（D 状态）任务平均数，除以核数大于 1 表示在排队; CPU 空闲但负载高多为磁盘 I/O 阻塞;
- 核数基准: `nproc` 或 `lscpu` 看逻辑核数，容器内需核对 cgroup CPU quota;
- 运行进程: `ps aux` 看全量进程，`ps -ef` 带父进程关系，`pstree -p` 看进程树;
- 滚动日志: `tail -f app.log` 持续追加输出，`less +F app.log` 可按 `Ctrl+C` 暂停检索再按 `F` 恢复;
- 系统日志: `journalctl -u 服务名 -f` 跟服务日志，`dmesg -w` 跟内核日志（含 OOM 杀进程记录）;

```bash
uptime                      # load average: 0.52, 0.58, 0.59
nproc                       # 逻辑核数
tail -f /var/log/app.log    # 实时滚动
less +F /var/log/app.log    # F 跟随, Ctrl+C 暂停后可搜索
```
