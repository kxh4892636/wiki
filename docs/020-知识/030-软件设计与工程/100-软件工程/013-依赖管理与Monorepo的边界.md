---
id: 4b55fb47-1c39-4421-ba65-5678cd06f484
anki: true
---

# 包管理器与 Monorepo 怎样让依赖可复现、边界清楚？

## 常见问题

- 锁文件和 package.json 中的版本范围分别起什么作用？
- pnpm 为什么省磁盘空间，它的 node_modules 为何不是简单复制？
- Monorepo 有哪些收益与代价，工作区和发布单元怎样区分？
- Bun、nvm 与 Vite+ 各自管理工具链的哪一层？

## 为什么依赖安装需要锁文件？

- 版本范围: package.json 写可接受范围，新版本可能改变解析
- 锁文件: 记录实际版本、关系和来源，让各环境重装同一图
- 实践: pnpm 记录依赖与快照；Bun 要求提交 bun.lock

## pnpm 怎样共享依赖又保持清晰？

- 指纹存储: 包文件进内容可寻址仓库，相同内容只存一份
- 安装时硬链接或写时复制到项目，再用符号链接组成嵌套依赖关系
- 省磁盘、减少隐式提升；少数靠隐式提升的工具可能不兼容

```text
内容仓库：foo@1.0.0 的文件  ——硬链接——▶  项目 A/node_modules/.pnpm/...
                                      └─硬链接─▶ 项目 B/node_modules/.pnpm/...
项目入口 node_modules/foo  ——符号链接——▶  .pnpm 中的真实包目录
```

读例：同一份文件内容只存一次，两个项目各靠链接看到自己声明的依赖。

## Workspace 和发布单元有何区别？

- 工作区: 本地联合安装、互相链接和跑任务，不决定一起发布
- pnpm 用 pnpm-workspace.yaml，Bun 用根 package.json，发布通常按各包
- go.mod 是模块版本单位，go.work 只组合本地模块，[官方](https://go.dev/ref/mod)一般不建议提交

## Monorepo 的收益与代价是什么？

- 共享代码、类型、配置和工具，跨包改动可一次提交并统一测试
- 代价: 仓库大、构建顺序和版本协调复杂，权限难按项目隔离
- 适用: 需要频繁共同修改且愿意投入统一治理时收益大

## 目录按技术层次还是功能划分？

- 按页面、组件、状态、接口、工具归类，便于共享基础设施
- 后端例: 按业务功能成组，组内再分接口、服务、数据访问
- 按职责便于复用，按功能便于局部变更，关键是入口和边界清楚

## 工具链各自负责哪一层？

- nvm: 按用户、按 shell 管理多个 Node.js 版本
- Bun: 提供运行时、包管理和打包器，测试兼容 Jest 但非全部
- Vite+: vp 管理 Node 与包管理，并统一检查、测试和任务入口

来源：[pnpm 动机](https://pnpm.io/motivation)、[pnpm 布局](https://pnpm.io/symlinked-node-modules-structure)、[pnpm Workspace](https://pnpm.io/workspaces)、[Bun Lockfile](https://bun.sh/docs/pm/lockfile)、[Bun Workspaces](https://bun.sh/docs/pm/workspaces)、[Bun Test](https://bun.sh/docs/test)、[Go Modules](https://go.dev/ref/mod)、[nvm](https://github.com/nvm-sh/nvm)。查对日期 2026-12-23。