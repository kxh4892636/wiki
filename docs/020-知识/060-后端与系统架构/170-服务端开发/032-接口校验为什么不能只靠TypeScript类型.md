---
id: 4c966e49-420a-4f0e-842f-4fcc1ff7a9f9
anki: true
---

# 接口校验为什么不能只靠 TypeScript 类型，Zod 与 TypeBox 各适合什么？

## 常见问题

- 为什么接口校验不能只靠 TypeScript 类型？
- Zod 如何解析、转换与拒绝输入？
- TypeBox 的定位是什么，什么时候适合用？

TypeScript 类型只在编译期存在，网络传来的 JSON 在运行时仍是任意值。运行时 Schema 把校验规则带进进程，同时为静态类型提供来源。Zod 偏解析与转换，TypeBox 偏生成标准 JSON Schema。

## 运行时校验和类型断言差在哪？

```mermaid
flowchart TD
  A["外部输入：JSON、query、headers"] --> B["运行时 Schema.parse"]
  B -->|"通过"| C["带类型的已校验输出：可用默认值与转换"]
  B -->|"失败"| D["结构化错误：映射为 400，不进入业务"]
```

- 读图：输入先过运行时 Schema，成功才得到带类型的输出，失败在入口映射为 4xx。

- TS 类型编译后擦除，`as T` 不检查运行时字段
- 外部 JSON、query、headers 都要运行时校验

权限边界：运行时校验只保形状与范围合法，资源归属、权限和业务状态仍要单独判断。

输入校验是纵向防御的一部分；设计时可结合后端验证与类型检查工具，但运行时校验不可省略。

## Zod 如何解析、转换与拒绝输入？

- parse 失败抛错；safeParse 返回结果对象
- 默认剥未知键；要报错用 strictObject
- 强制转换与默认值会改变解析后的输出

基础见 [Zod Basics](https://zod.dev/basics)，对象与转换语义见 [Zod API](https://zod.dev/api)。解析成功可能得到深拷贝或转换后的新值，不要假定与原始对象同一引用。 版本边界：旧教程多按 v3 写，v4 对部分格式校验、废弃 API 与错误参数有重命名或移除，照抄前查[官方迁移说明](https://zod.dev/v4/changelog)。

## Zod 在 Hono 等边界如何接入？

- 手写 validator 校验，用 c.req.valid 取值
- sValidator 支持 Standard Schema，可接 Zod
- 每个位置单独校验，输出可含默认值与转换

见 Hono [Validation](https://hono.dev/docs/guides/validation) 与 Zod [Basic usage](https://zod.dev/basics)。请求流只能消费一次，需要保留原文时在读取前克隆。

## TypeBox 的定位是什么，什么时候适合用？

- 运行时构造标准 JSON Schema，并从同一 schema 推导 TypeScript 类型
- 适合要把契约交给兼容校验器、OpenAPI 或其他语言使用的场景

TypeBox 产生的是 schema 数据，运行时检查交给兼容 JSON Schema 校验器或框架，不必把类型构造与校验混为一体。官方入口见 [TypeBox README](https://github.com/sinclairzx81/typebox)。旧教程可能基于 0.34 旧包与旧写法；现行 1.0 只支持 ESM 且包名与部分 API 已变化，照抄前查[1.0 迁移指南](https://github.com/sinclairzx81/typebox/blob/main/changelog/1.0.0-migration.md)。
