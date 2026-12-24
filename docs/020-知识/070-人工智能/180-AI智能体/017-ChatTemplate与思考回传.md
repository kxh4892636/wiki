---
id: 3298d717-fad0-4c3d-967e-f79bae55288e
anki: true
---

# Chat Template 做了什么，多轮思考到底要不要回传？

## 常见问题

- Chat Template 做了什么转换？
- 为什么必须使用标准 API 格式而不能自行拼接消息？
- 各模型家族如何处理历史思维链？
- Chat Template 与 KV Cache 有何关系？

会话模板把结构化消息翻译成模型真正读到的 token 序列；多轮里的思考历史要不要保留，正由各家模型的模板与接口规则决定。以下状态核对于 2026-12-23，具体以 [Anthropic 思考文档](https://platform.claude.com/docs/en/build-with-claude/thinking)、[DeepSeek 思考模式](https://api-docs.deepseek.com/zh-cn/guides/thinking_mode/)和 [QwenCloud 文档](https://docs.qwencloud.com/developer-guides/text-generation/thinking)为准。

## Chat Template 做了什么转换？

- 输入输出: 把结构化消息变成 token 流，用特殊 token 标角色边界;
- 来源: 模板随模型提供，由 API 服务端或分词器应用;
- 角色: 同一内容放在 system、user 或 tool 位置，渲染可能不同;

```mermaid
flowchart TB
  A["system 消息"] --> T["模型自带的 Chat Template"]
  B["user 消息"] --> T
  C["assistant 与 tool 块"] --> T
  T --> X["线性 token 流：特殊标记 + 角色边界 + 内容"]
  X --> M["模型读取并生成"]
  R["自行拼成 USER: 文本"] -.->|"绕过模板"| Q["角色边界偏离训练格式"]
```

读图：模板把角色与边界编码成模型见过的特殊 token；工具结果和思考历史也不是普通文本，必须按对应规则放回。

## 为什么不应自行拼接消息？

- 原因: 模型训练时见过特定特殊标记与角色顺序，自拼可能偏离;
- 风险: 工具结果被当普通用户话，模型可能误解为新请求;
- 例外: 缓存只看 token 是否相同，稳定自拼也可能命中，但质量仍有风险;

## 历史思维链在各家当前规则下怎么处理？

| 提供方 | 多轮思考的处理规则 |
| --- | --- |
| DeepSeek 思考模式 | 请求带 `tools` 时历史 `reasoning_content` 应回传并拼入上下文；不带则忽略 |
| QwenCloud Thinking | `preserve_thinking` 因模型而异：qwen4-max 默认开启，部分模型默认关闭、需显式开启 |
| Anthropic Claude | 工具循环中必须原样回传带签名的 thinking 块；新用户轮后部分模型自动剥离，部分保留 |
| Azure OpenAI Responses | 推理模型调用函数时，把上轮 reasoning items 连同函数输出一起回传以延续推理 |

- 共性: 是否回传与计入上下文，由提供方、模型和参数决定;
- 实践: 轨迹保留原始响应块与签名字段，不只留纯文本;

## 哪些旧思考配置已经过时？

- 变化: 手动 extended thinking 的固定预算已是旧特性，Claude 4.7+ 会拒绝;
- 现行: 官方推荐自适应 thinking，由模型按任务决定思考深度;
- 启示: “固定思考预算”的旧教程可能过期，先查当前模型支持矩阵;

## Chat Template 与 KV Cache 有什么关系？

- 成因: 模板决定 token 序列，稳定模板才能让相同前缀命中;
- 追加: 因果注意力下，末尾追加不会改变前面已缓存 K、V;
- 变更: 升级模型或改模板可能改特殊 token，别假设旧缓存仍有效;

## 接入自己的 Agent 时该核对什么？

- 切换: 换提供方或模型前查历史思考兼容规则，别盲搬字段;
- 验证: 用多轮含工具调用的回归样例，核对丢上下文、报错或重复;
- 隔离: 把模型专属字段收进适配层，业务循环只依赖标准消息;
