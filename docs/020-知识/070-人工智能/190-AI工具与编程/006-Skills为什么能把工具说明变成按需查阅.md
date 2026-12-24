---
id: 5880b90e-7795-40a7-8132-3faec8465880
anki: true
---

# Skills 为什么能把工具说明变成按需查阅的文档？

## 常见问题

- Skills 怎样实现渐进式披露？
- Skill 怎样被触发，与 Tools 是什么关系？
- 使用第三方 Skill 要注意什么？

本篇的主线：Skill 把流程写成可按需翻开的文档，省的是上下文，不是免除权限责任；具体加载方式随运行时而异。

## Skill 的目录长什么样？

- 入口: [Skills 文档](https://code.claude.com/docs/en/skills)用 `SKILL.md` 写流程;
- 附件: 同目录可放参考文档与脚本，由正文注明何时读;
- 加载: 启动只看名称与描述，任务匹配或点名后才读正文。

```text
my-skill/
  SKILL.md       # 名称、描述、操作步骤与导航
  reference.md   # 详细 API 手册，需要时再读
  scripts/helper.py  # 被执行，不整篇读入
```

```mermaid
flowchart TB
  L1["常驻：名称和描述"] -->|任务匹配| L2["读取：SKILL.md 正文"]
  L2 -->|需要细节| L3["再读参考文件"]
  L2 -->|需要执行| S["运行脚本并回传结果"]
```

读图：上下文只沿得上的路径展开，脚本是执行入口而非要背下的内容。

## Skill、Tools 与按需加载是什么关系？

- 区别: Tools 是可调用接口；Skill 是流程知识;
- 组合: Skill 指导调用少量通用工具或附带脚本;
- 选型: 高频、需强校验动作做工具；探索流程写 Skill;
- 成本: 工具按需加载需检索元工具；Skill 逐层读，设施更轻。

## Skill 怎样被触发，对缓存有何影响？

- 触发: 用户点名直接读正文；自主触发需先看目录判断;
- 描述: `description` 是路由条件，写清做什么、何时用；过宽会误触发。
- 缓存: 稳定目录在前缀，正文追加不推翻旧缓存；首次加载仍计费。

用户显式点名通常由运行时直接加载正文；自主触发多一次判断与读取往返，具体路径随运行时而变。

## Skill 的优势和代价是什么？

- 门槛: 不懂编程也能写改，局部改错通常只影响那一步;
- 适用: 重复粘贴的清单或长参考资料，适合做成 Skill;
- 参数: 命令行转义因系统而异，复杂结构比 schema 易错。

复杂参数可先写 JSON 文件再交脚本读取，绕开命令行转义。

## Skill 怎样被发现和分发？

- 定位: MCP 统一工具接入；Skill 是文件夹，不依赖 MCP 存在;
- 格式: [Agent Skills](https://agentskills.io/)定义含 `SKILL.md` 的文件夹为 Skill;
- 分发: 可由注册表安装，也可由 MCP 资源供给，经 [Skills 扩展](https://modelcontextprotocol.io/extensions/skills/overview)发现读取;
- 成本: 全量注入时工具 schema 常比 Skill 目录贵；按需加载后差距缩小。

```mermaid
flowchart LR
  S["含 SKILL.md 的文件夹"] --> R["注册表或包管理：交付到本地"]
  S --> M["MCP 资源：发现并取回"]
  R --> L["Agent 使用"]
  M --> L
```

读图：两种分发路径只是交付方式不同，不改变 Skill 是文档资产这一事实。

## 为什么不能把 Skill 当权限规则？

- 机制: 正文只是给模型的说明，是否照做由模型决定;
- 对照: [最佳实践](https://code.claude.com/docs/en/best-practices)称提示与 Skill 只是建议，钩子才强制;
- 安全: 第三方 Skill 可带脚本，按来源、执行位置与权限评估。
