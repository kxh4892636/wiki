---
id: 013e8620-f6d6-4e73-9d56-a6ba9ea2371f
anki: true
---

# Webpack 解决什么问题，它如何把源码变成可交付的产物？

## 常见问题

- 简述 Webpack 的使用场景和基础原理
- 简述 webpack 的打包流程
- Loader 和 Plugin 有什么区别？
- Tree shaking 的原理与前提条件是什么？

## 知识点清单

- 依赖图与打包：把源码和资源组织成可加载产物;
- Loader：转换单个模块的源码或资源;
- Plugin：挂入构建生命周期，扩展整体能力;
- 代码分割：把代码拆成 Chunk，支持按需加载;
- Tree shaking：删除未使用的 ES 模块导出;

## Webpack 解决什么问题？

- 是什么: 把模块和资源打包成浏览器可用产物;
- 为什么用它: 兼容 CommonJS/ES 模块与复杂资源链;
- 代价: 配置复杂，大项目启动和热更新较慢;
- 什么时候用: 存量项目或需要深度定制构建时;

## 一次打包经历哪些阶段？

```mermaid
flowchart LR
  A["入口与依赖解析"] --> B["转换模块并建立依赖图"]
  B --> C["优化并划分 Chunk（代码块）"]
  C --> D["生成 Asset（产物文件）并写出"]
```

- 读图要点: 以模块为节点、导入关系为边建依赖图，再分块输出;
- 排障: 单文件问题查 Loader，跨模块问题查 Plugin;

## Loader 和 Plugin 怎么分工？

| 项 | Loader | Plugin |
| --- | --- | --- |
| 作用对象 | 单个模块的源码或资源 | 整个构建流程与产物 |
| 干什么的 | 转换 TypeScript、样式和图片 | 注入变量、生成 HTML 或优化产物 |
| 为什么这样分 | 转换可组合、可复用 | 全局能力更强，扩展面更大 |

- 什么时候用: 改单文件用 Loader，改流程或产物用 Plugin;
- 顺序: 同规则多个 Loader 串行，顺序写反会出错;

## Tree shaking 靠什么前提生效？

- 是什么: 删除未使用的 ES 模块导出，减小体积;
- 前提: 静态 ES 模块的导入导出关系可在编译期确定;
- 副作用: 模块被导入时对外部的影响，如改全局或插样式;
- sideEffects: 标记模块有无副作用，可信时才可安全删除;
- CommonJS: Node 常用模块格式，依赖可运行时决定，难可靠裁剪;
- 怎么完成: 生产构建标记未用导出，压缩器删死代码;

```js
// math.js
export const used = () => 1;
export const unused = () => 2;
// index.js
import { used } from "./math.js";
console.log(used()); // 输出 1；生产构建会删除未使用的 unused
```
