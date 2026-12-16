---
id: 013e8620-f6d6-4e73-9d56-a6ba9ea2371f
anki: true
---

# Webpack 解决什么问题, 一次打包在内部经历了哪些阶段？

## 常见问题

- 简述 Webpack 的使用场景和基础原理
- 简述 webpack 的打包流程
- Loader 和 Plugin 有什么区别？
- Tree shaking 的原理与前提条件是什么？

## Webpack 用在哪些场景？

- 应用打包: 把海量模块合并成少量浏览器可加载文件;
- 资源处理: Loader 统一处理 TS、CSS、图片、字体等非 JS 资源;
- 分割: 按入口或动态 import() 拆包, 首屏按需加载;
- 开发体验: dev server 提供 HMR, 改一个文件不必整页刷新;
- 库构建: 输出 ESM、CJS、UMD 多格式;
- 边界: 静态站或小库用 esbuild、Vite; 重定制与存量选 Webpack;

## 基础原理是什么？

- 模块化: JS/CSS/图片经 Loader 转模块纳入依赖图;
- 递归: 从入口解析 AST 收集 import/require, 建立子模块;
- 分块: 按入口、动态 import 与 splitChunks 聚成 Chunk;
- 输出: 模板包 Chunk 成 Asset, 浏览器靠 webpack_require 加载;

```text
入口 → Loader 转换 → AST 解析依赖 → 依赖图（Module）
     → 分块优化（Chunk）→ 模板封装 → 输出文件（Asset）
```

## 打包流程分哪几个阶段？

```mermaid
flowchart LR
  I["初始化: 读配置, 建 Compiler"] --> C["编译: make 构建 Module 依赖图"]
  C --> S["生成: seal 优化并组合成 Chunk"]
  S --> E["输出: emit 把 Asset 写入磁盘"]
  E --> D["结束: done 输出 stats"]
```

- 初始化: 合并配置与 CLI 参数, 建 Compiler 并注册所有插件;
- 编译: make 建 Compilation, 入口起 Loader 与 AST 构建 Module;
- 生成: seal 组装 Chunk, 跑 Tree shaking、代码分割与内容哈希;
- 输出: emit 写 Asset 到 output.path, 完成后 done 输出 stats;
- 钩子: beforeRun→run→compile→make→seal→emit→done;
- 排障: 产物异常看 --profile --json 与 stats 模块归属, 再查 Loader/插件;

## Loader 和 Plugin 有什么区别？

| 项 | Loader | Plugin |
| --- | --- | --- |
| 作用对象 | 单个模块文件内容 | 整个构建生命周期 |
| 实现形态 | 接收源码返回结果的纯函数 | 实现 `apply(compiler)` 方法的类 |
| 介入时机 | 模块加载并转换源码时 | 任意 `Compiler` / `Compilation` 钩子 |
| 常见例子 | `babel-loader`、`css-loader` | `HtmlWebpackPlugin`、`DefinePlugin` |

- 顺序: 同规则 Loader 从右到左、从下到上串行;
- 事件: Plugin 基于 Tapable 事件流, 支持同步、异步串行与并行钩子;
- 能力: 可在 compilation 增删模块, 或在 emit 阶段改写输出;

## Tree shaking 依赖什么条件？

- ESM: 必须用静态 import/export, 编译期才能确定哪些导出被引用;
- CJS 局限: require 是运行时行为, 打包器无法安全判断未用导出;
- sideEffects: package.json 声明无副作用, 打包器才敢整模块丢弃;
- 生产: production 下 usedExports 标记死代码, 再由 Terser 删除;
- 误删: CSS 导入或全局 polyfill 有副作用, 需 sideEffects 显式保留;
