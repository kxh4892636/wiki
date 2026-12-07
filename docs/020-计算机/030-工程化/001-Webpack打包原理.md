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

## 概念索引

- 入口与依赖图: 从入口递归解析模块引用形成的有向依赖图;
- Compiler 与 Compilation: Compiler 管全生命周期，Compilation 管单次构建;
- Loader: 把非 JS 资源转换为可执行模块的翻译函数;
- Plugin: 挂载在生命周期钩子上扩展或改写构建流程;
- Chunk 与 Asset: Module 按策略分组为 Chunk，渲染后落盘为 Asset;
- Tree shaking: 基于 ESM 静态分析在生成阶段剔除未引用导出;

## Webpack 用在哪些场景？

- 应用打包: 把成千上万个模块合并成少量浏览器可加载的文件;
- 资源处理: 用 Loader 统一处理 TS、CSS、图片、字体等非 JS 资源;
- 代码分割: 按入口或动态 `import()` 拆包，首屏只加载必要代码;
- 开发体验: dev server 提供 HMR，改一个文件不必整页刷新;
- 库构建: 输出 ESM、CJS、UMD 多种格式供不同宿主环境使用;
- 适用边界: 纯静态站点或小型库用 esbuild、Vite 更轻便;

## 基础原理是什么？

- 一切皆模块: JS、CSS、图片先经 Loader 转成模块，再统一纳入依赖图;
- 递归解析: 从入口出发，解析 AST 收集 `import`/`require` 并递归构建子模块;
- 分块封装: 按入口、动态导入与 `splitChunks` 策略把 Module 聚合成 Chunk;
- 运行时输出: 用模板包裹 Chunk 生成最终 Asset，靠 `__webpack_require__` 在浏览器加载;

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

- 初始化: 合并配置文件与 CLI 参数，创建全局唯一 `Compiler` 并注册所有插件;
- 编译: 触发 `make` 钩子创建本次 `Compilation`，从入口递归调用 Loader 与 AST 解析构建 Module;
- 生成: 进入 `seal` 阶段，将 Module 组装为 Chunk，执行 Tree shaking、代码分割与内容哈希计算;
- 输出: `emit` 阶段把最终生成的 Asset 写入 `output.path`，完成后触发 `done` 输出统计;
- 核心钩子序: `beforeRun → run → compile → make → seal → emit → done`;

## Loader 和 Plugin 有什么区别？

| 项 | Loader | Plugin |
| --- | --- | --- |
| 作用对象 | 单个模块文件内容 | 整个构建生命周期 |
| 实现形态 | 接收源码返回结果的纯函数 | 实现 `apply(compiler)` 方法的类 |
| 介入时机 | 模块加载并转换源码时 | 任意 `Compiler` / `Compilation` 钩子 |
| 常见例子 | `babel-loader`、`css-loader` | `HtmlWebpackPlugin`、`DefinePlugin` |

- 执行顺序: 同规则下多个 Loader 从右到左、从下到上链式串行执行;
- 事件机制: Plugin 基于 Tapable 事件流，支持同步、异步串行与异步并行钩子;
- 典型能力: 可在 `compilation` 增删模块，或在 `emit` 阶段直接改写输出文件;

```js
class BannerPlugin {
  apply(compiler) {
    compiler.hooks.emit.tap("Banner", (compilation) => {
      for (const file of Object.keys(compilation.assets)) {
        console.log("emit", file);
      }
    });
  }
}
```

## Tree shaking 依赖什么条件？

- ESM 静态结构: 必须使用静态 `import`/`export`，才能在编译期确定哪些导出被引用;
- CJS 局限: `require` 是运行时动态行为，打包器无法安全判断未使用的导出;
- sideEffects 标记: 在 `package.json` 声明无副作用，打包器才敢整模块丢弃;
- 生产优化: `production` 模式下先经 `usedExports` 标记死代码，再由压缩器（如 Terser）删除;
- 误删防范: CSS 导入或全局 polyfill 属于有副作用模块，需在 `sideEffects` 中显式保留;
