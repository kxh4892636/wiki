---
id: d3bf4fb4-9ab5-409d-b4d8-39315e3d9563
anki: true
---

# Webpack 解决什么问题，它如何把源码变成可交付的产物？

## 常见问题

- 简述 Webpack 的使用场景和基础原理
- 简述 webpack 的打包流程
- Loader 和 Plugin 有什么区别？
- Tree shaking 的原理与前提条件是什么？

## 构建器解决什么问题？

- Webpack 是静态模块打包器，从入口递归构建依赖图
- 输出: 把模块及样式、图片等资源变成可加载的静态产物
- 取舍: 适合模块格式混杂或需深度定制的项目，代价是配置复杂

## 一次打包经历哪些阶段？

- 解析: 从入口找到直接和间接依赖，形成模块图
- Loader 转换资源，插件参与分块、优化和产物生成
- 写出: 输出一个或多个包，生产模式会删死代码、压缩并重命名

```mermaid
flowchart LR
  A["入口"] --> B["依赖图与 Loader 转换"]
  B --> C["Plugin：优化与分块"]
  C --> D["输出静态资源"]
```

读图：Loader 作用在箭头上的单个模块，Plugin 挂在整条流程上改产物或注入内容。

## Loader 和 Plugin 怎么分工？

| 项 | Loader | Plugin |
| --- | --- | --- |
| 对象 | 单个模块的源码或资源 | 整个构建流程与产物 |
| 例子 | TypeScript、CSS、图片转换 | 生成 HTML、注入变量、优化产物 |
| 方式 | 按规则串行组合，通常从右向左 | 挂入生命周期钩子 |

排障：某个文件转换错先查对应 Loader 和顺序；流程或整体产物不对先查 Plugin。

## 代码分割为什么能改善加载？

- 是什么: 把代码拆成多个块，让浏览器先取首屏需要的部分
- 触发: 多入口或动态导入可生成独立块，后续功能按需加载
- 权衡: 首包更小、便于缓存，但拆得太碎会增加请求和调度开销

## Tree shaking 靠哪些前提？

- 是什么: 删除未被使用的 ES 模块导出，减少体积
- ES2015 导出关系是静态结构，打包器能分析谁用了谁
- 标记已用导出，再由压缩器删除死代码；CommonJS 动态导入难可靠裁剪
- sideEffects: 声明文件有无顶层副作用，标错会误删样式或埋点

```js
// math.js：两个纯函数
export const used = (x) => x + 1;
export const unused = (x) => x + 2;
// app.js：只导入 used，且副作用声明可信时，unused 可被删除
import { used } from "./math.js";
console.log(used(1)); // 输出 2
```

## 哪些配置最影响结果？

- 未设置 mode 时 Webpack 默认 production，会开启压缩和导出分析
- 开发: development 保留可读名称与调试信息
- 构建通过不等于已最小化，要检查模式、副作用标记和实际产物

来源：[Webpack Concepts](https://webpack.js.org/concepts/)、[Tree Shaking](https://webpack.js.org/guides/tree-shaking/)、[Mode](https://webpack.js.org/configuration/mode/)。查对日期 2026-12-23。