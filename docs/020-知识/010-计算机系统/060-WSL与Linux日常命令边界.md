---
id: aba39c3d-7be6-4646-a265-315337c2e478
anki: true
---

# 命令短路和 WSL 的资源配置与文件互通有哪些边界？

## 常见问题

- 同时执行多条命令时 `&&` 有什么作用？
- `.wslconfig` 与 `wsl.conf` 管理范围有何区别？
- VS Code 的 WSL 扩展装在哪里？
- WSL 遇到 0x80070422 怎么办？

## 知识点清单

- 命令连接：`&&` 看左边成败，`;` 无条件继续;
- WSL 配置：全局虚拟机与单发行版分两层;
- 跨系统：文件与扩展都有两侧边界。

## `&&` 为什么能防止在错误目录继续执行？

- 判据：`&&` 左侧成功才运行右边，否则短路;
- 反例：`cd A && npm start`，目录错就不启动;
- 对照：`;` 总继续，`||` 只在左侧失败时执行。

```bash
cd client && npm start
```

这条命令可靠不是因为 shell 会“依次执行”，而是因为失败会截断后续动作。GNU Bash 手册把 `&&`、`||` 定义为条件列表，退出状态决定控制流；写构建、部署或启动脚本时，先想清失败后应中止还是继续，比死记符号更重要。

## `.wslconfig` 和 `wsl.conf` 管的是同一层吗？

- 范围：`.wslconfig` 管全局 WSL2，`wsl.conf` 管单发行版;
- 分工：前者管共享虚拟机资源，后者管发行版自身设置;
- 资源：CPU 核数、内存和 swap 可用 `[wsl2]` 键设上限;

全局文件放在 `%UserProfile%\.wslconfig`。它限制的是后台虚拟机可用的资源上限，不是给某个容器或进程预留独占额度；数值只是示例，要按宿主内存、负载和其他虚拟机占用调整。配置在 WSL 启动时读取，修改后要等发行版全部停止再启动；`wsl --shutdown` 会立刻停掉所有运行中的发行版和 WSL2 虚拟机，所以要先保存工作。

## 为什么文件位置和 VS Code 扩展都要分两侧看？

- 路径：Windows 用 `\\wsl$`，WSL 内 Windows 盘在 `/mnt/c`;
- 性能：项目放实际工作的系统，跨 `/mnt` 通常更慢;
- 扩展：多数工作区扩展装 WSL 内，主题等 UI 扩展装本地;

跨文件系统不是简单的路径长短问题，而是每次文件操作可能跨一层协议或挂载转换，还会遇到权限位、行尾和大小写语义差异。微软 [WSL 跨文件系统文档](https://learn.microsoft.com/en-us/windows/wsl/filesystems)因此建议把项目放在实际工作的那套文件系统。[VS Code WSL 文档](https://code.visualstudio.com/docs/remote/wsl)则说明它会自动把 VS Code Server 装进 WSL，并按 Local 与 WSL 分类扩展；只在 Windows 侧装语言插件，不代表远程窗口自动可用。

## 旧教程里的哪些内容只能当历史参考？

- 换源：bullseye 清单已旧，仓库代号要匹配当前版本;
- 工具：旧 `netstat` 查端口可由 `ss` 等替代，命令不背;
- 旧修复：`LxssManager` 服务命令只可能适用旧组件;

旧教程还给出 `sc config LxssManager start=auto`、`netstat` 管道和具体换源地址；它们依赖当时组件或发行版版本，不能当现行通用解法。原教程还列了 WSL 安装、更新、注销等命令清单，以及 `apt update` 与 `apt upgrade` 的机械操作。这些用法随工具版本和操作系统环境变化，属于可查操作而不是长期核心知识，因此不在这里堆成速查表；需要时查[微软 WSL 基本命令](https://learn.microsoft.com/en-us/windows/wsl/basic-commands)与当前发行版官方文档，并记住 `--unregister` 会永久删除该发行版数据这一类不可逆后果。
