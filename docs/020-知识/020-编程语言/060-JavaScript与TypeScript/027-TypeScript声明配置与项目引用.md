---
id: e0f5de0d-d974-4428-917a-4720e89dad6f
anki: true
---

# TypeScript 的声明文件、tsconfig 与 monorepo 项目引用怎样划清边界？

## 常见问题

- .d.ts 文件会被编译成运行时代码吗？
- Bundler 与 NodeNext 模块解析怎么选？
- project references、composite 与 isolatedModules 各管什么？

TypeScript 工程配置在回答三个问题：哪些文件属于这个项目，按什么运行环境与严格程度检查，产物与声明如何给别的项目消费。把环境相关选项留在叶项目，把共享严格性放基线，根配置只汇总关系。

## .d.ts 声明文件是什么？

- 只类型: 声明文件只描述类型与签名，不生成运行时代码。
- 用途: 给无类型 JS 库补类型，或共享跨文件声明。
- declare: 只声明运行时已有的东西，不实现函数。

```typescript
// greet.d.ts：只告诉编译器存在这个运行时函数
export declare function greet(name: string): string;
export type CaseListData = { key: string; title: string; data: string[] };
```

业务类型也可放在普通 `.ts` 中用 `export type` 导出，不必都放进声明文件。第三方库的全局扩展可用 declare module 做模块增强或声明合并，但应限定最小补丁并随依赖版本复核。

## 严格检查与空值安全应该怎样开？

- strict: 一次打开多项严格检查，包括空值安全。
- 空值: null 与 undefined 须显式纳入类型并收窄。
- 迁移: 老项目可逐项收紧，新项目从严格开始。

strict 还包含 noImplicitAny 等检查；关闭这些开关只会让旧代码更容易通过，却把错误留给运行期。

严格模式下 undefined 与 null 不再是所有类型的隐式子类型；函数返回值、对象可选属性都可能含 undefined，调用前用条件、可选链或默认值收窄。关闭这些检查会让旧代码更容易编译通过，却把空值错误留到运行期。

## module 与 moduleResolution 如何匹配运行方式？

- 打包器: 按 Vite、webpack 等规则解析导入。
- NodeNext: 按 Node.js 包的导入规则解析。
- 配套: 模块格式与解析策略要一起选。

Bundler 与 NodeNext 是 moduleResolution 的常见取值，须与最终运行方式和 module 设置配套，不能按源码喜好混搭。

[TypeScript 模块参考](https://www.typescriptlang.org/docs/handbook/modules/reference.html) 按宿主分类说明解析规则。库作者还要让 `exports` 的 types 条件指向生成声明，并保证声明解析到的文件真实存在；只让本地 tsc 通过不等于消费者能正确解析。

## target、lib 与 types 如何限定运行环境？

- target: 决定语法降级程度与默认库，按最低运行环境定。
- lib: 声明可用内置 API，目标环境没有的库不能误开。
- types: 限定自动注入的全局类型包，防止环境污染。

目标运行时较新时 target 可保留较新的语法，再由打包器按目标进一步转换；target 并不自动补齐旧运行环境缺失的 API。`types` 只影响自动加载的全局声明包，显式 import 的模块类型不受同样限制。

## isolatedModules 等编译边界有什么作用？

| 选项 | 约束与适用场景 |
| --- | --- |
| isolatedModules | 每个文件须能被单独转译，适合 Babel、esbuild 等逐文件工具 |
| verbatimModuleSyntax | 原样保留运行时导入，类型导入须显式写成 import type，避免误删或误留 |
| erasableSyntaxOnly | 只允许可擦除语法，适合由运行时直接执行 TS 源码；会拒绝 enum、构造器参数属性等生成运行时结构的语法 |
| isolatedDeclarations | 导出须有足够注解，让工具不靠全程序推断即可生成声明文件 |

[官方 tsconfig 参考](https://www.typescriptlang.org/tsconfig/) 说明这些选项各有目的。isolatedDeclarations 只在确有独立声明生成链路时开启，别为满足规则给所有函数堆低收益注解；普通构建仍可保留完整类型检查。

## monorepo 如何用分层与项目引用组织？

| 层级 | 负责 | 不负责 |
| --- | --- | --- |
| 根 solution | files 为空，列出 references 项目图入口 | 直接检查源码或绑定运行环境 |
| shared baseline | 被 extends 的跨项目严格性与一致性规则 | target、module、lib、types 等环境语义 |
| 叶项目 | 运行环境、源码范围、输出与缓存位置 | 全仓统一偏好 |

- 项目图: references 声明依赖边，供 tsc -b 排序与增量构建。
- composite: 让项目可被引用，要求输入完整并输出声明。
- 隔离: 引用不继承编译选项，也不自动纳入源码。

```mermaid
flowchart TD
  Root["根 solution：files 为空 + references"] --> Web["packages/web 叶项目"]
  Root --> Shared["packages/shared 叶项目"]
  Web -->|"引用与构建依赖"| Shared
  Web -.->|"extends"| Base["tsconfig.base.json 共享严格规则"]
  Shared -.-> Base
```

读图要点：根配置只给 tsc -b 一个项目图入口；共享基线提供规则，各叶项目自己声明运行环境、源码与产物位置。

```json
// 根 tsconfig.json 只汇总项目
{ "files": [], "references": [{ "path": "./packages/web" }, { "path": "./packages/shared" }] }
```

叶项目的 `include` 或 `files` 选输入，`rootDir` 只决定输出目录相对布局，不过滤输入；被导入但没列入 include 的文件仍可能进入项目。`noEmit` 保留类型检查但不输出 JS 与声明，适合产物由打包器生成的应用；发布库要生成 `.d.ts` 时则不能只开 noEmit。配置完成后用 `tsc -b` 或等价构建验证项目图，而不是只看编辑器是否报错。