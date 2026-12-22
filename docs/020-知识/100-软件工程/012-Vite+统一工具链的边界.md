---
id: fec2fb5b-e593-47b8-959d-e44543b8dcec
anki: true
---

# Vite+ 统一工具链解决什么，使用时要分清哪些边界？

## 常见问题

- Vite+ 与 Vite、Vitest 等是什么关系？
- vp test 和 Vitest 的默认运行模式有什么不同？
- vp build 与 vp run build 应怎样区分？
- 为什么接入检查工具后仍不能保证交付正确？

## Vite+ 想统一什么？

- 定位: 面向 Web 开发的统一工具链入口
- 它整合 Vite、Vitest、Oxlint 等工具
- 全局 vp 管 Node 与包管理，项目内锁版本

官方完整列表还包括 Oxfmt、Rolldown、tsdown 与 Vite Task。

## 配置和检查是怎样组织的？

- 配置集中在根 vite.config.ts 的对应块
- vp check 依次做格式、lint 和类型检查
- 类型感知要同时开启两个类型开关

官方说明格式失败会先停住；类型感知还要显式启用相应开关，旧项目迁移时应核对默认值。

```mermaid
flowchart TB
  A["vp check"] --> B["Oxfmt：格式"]
  B -->|"失败：停止"| X["修复后重跑"]
  B -->|"通过"| C["Oxlint：规则"]
  C --> D["已启用的类型检查"]
```

读图：默认先格式后检查；只跑最后一步或忽略开关，得到的绿色覆盖面更小。

## vp test 与独立 Vitest 有何不同？

- vp test 用配套 Vitest 并复用 Vite 配置
- vp test 默认单次，独立 vitest 开发默认监听
- 用 Vite+ 时从 vite-plus/test 导入 API

## 内置命令和项目脚本为何不能混用？

- vp test、vp build 语义固定，同名脚本不能覆盖
- vp run 才执行项目脚本或任务配置
- 自定义构建用 vp run build 而非 vp build

## 自动修复和 CI 应怎样设边界？

- 自动修复会改源码，危险操作还可能改行为
- 暂存检查只覆盖已暂存文件，替代不了全量门禁
- CI 固定 setup-vp 精确版本或 SHA，别用 v1
- 装依赖后依次检查、测试、构建；本地通过只证明已运行项通过

来源：[Vite+ 指南](https://viteplus.dev/guide.md)、[Test](https://viteplus.dev/guide/test.md)、[Check](https://viteplus.dev/guide/check.md)、[CI](https://viteplus.dev/guide/ci.md)。查对日期 2026-12-23。