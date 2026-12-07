---
id: 22778bec-7301-4d7b-aa91-f9606ebdff93
anki: true
---

# Vite 开发态为什么不打包, 生产态又为什么换回 Rollup？

## 常见问题

- 简述 Vite 的原理, 它为什么比 Webpack 冷启动快;
- 依赖预构建做了什么, 缓存在哪、什么时候失效;
- Vite 的 HMR 怎么知道该更新哪个模块;
- Vite 生产构建为什么用 Rollup, esbuild 又负责什么;
- CJS 依赖、动态 import 路径、依赖外部化踩坑怎么排查;

## 概念索引

- 原生 ESM: 浏览器自己按 `import` 发请求拉取模块;
- 按需编译: 开发服务器只编译当前页面实际请求到的文件;
- 依赖预构建: 用 esbuild 把第三方依赖转成 ESM 并合并零碎请求;
- esbuild: Go 实现的高速转译与预构建引擎，负责开发提速与压缩;
- HMR: WebSocket 推送变更，沿模块依赖图找最近可接受边界;
- Rollup: 生产构建器，负责打包、Tree shaking、拆包与 CSS 抽取;
- 浏览器目标: 决定语法降级程度与是否额外生成 legacy 兼容包;

## 开发态的构建流程？

开发服务器只做静态文件服务加按需转换，依赖图交给浏览器现场构建。

- 冷启动快: Webpack 启动前必须先打包全量依赖图，Vite 直接起服务，耗时与项目规模近乎无关;
- 按需编译: 浏览器请求到哪个模块才转换哪个文件，未访问的路由代码不参与编译;
- 原生 ESM: `import` 解析由[浏览器模块解析](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Guide/Modules)负责，无需打包运行时;
- 缓存命中: 转换结果按文件与插件哈希缓存，二次请求结合 HTTP 协商缓存直接命中;
- 代价权衡: 模块请求数变多，极深依赖链在首次冷加载时会产生网络瀑布;

```text
GET /src/main.ts → 转换 → 返回 ESM
  → 浏览器解析 import → GET 子模块 → 转换 → …
```

## 依赖预构建解决什么问题？

- 解决目标: 一是把 CJS/UMD 依赖转为 ESM，二是把 `lodash-es` 类多文件依赖合成单文件减少请求;
- 执行工具: 交给 Go 实现的 esbuild 完成，比 JS 打包器快一到两个数量级;
- 缓存位置: 产物落在 `node_modules/.vite/deps`，带内容哈希支持浏览器强缓存;
- 失效条件: lockfile、`optimizeDeps` 配置或 Vite 版本变化时自动重新预构建;
- 手动重建: 启动加 `--force` 或删掉缓存目录即可强制重跑，排查兼容问题常用;

## HMR 的边界是怎么找的？

```mermaid
flowchart LR
  F["文件变更"] --> S["dev server 监听 fs 事件"]
  S --> G["沿模块图找最近 accept 边界"]
  G --> W["WebSocket 推 update"]
  W --> C["浏览器 fetch 新模块"]
  C --> R["执行 accept 回调, 不刷新页面"]
```

- 模块图: dev server 维护各模块的 importer 关系，变更文件是冒泡起点;
- 接收边界: 模块调用 `import.meta.hot.accept()` 声明自己能承接热更新;
- 兜底刷新: 一路向上找不到边界就冒泡到入口 HTML，退化为整页刷新;
- 状态保留: 组件状态是否保留由边界回调决定，通常由 React/Vue 官方插件接管;

## 生产态为什么换 Rollup？

- 不直接发 ESM: 生产环境直供未打包 ESM 会引发大量串行网络请求，且缺少压缩、拆包与 CSS 抽取;
- 底层引擎: `vite build` 底层就是 [Rollup](https://rollupjs.org/)，复用同一份 Vite 配置;
- 插件复用: Vite 插件兼容 Rollup 接口，生产构建时直接映射到 Rollup 钩子;
- 核心钩子: `resolveId → load → transform → renderChunk → generateBundle`;
- 优化产物: 执行 Tree shaking 剔除死代码，把动态 `import()` 拆成独立 chunk 并抽离 CSS;
- 兼容目标: `build.target` 控制语法降级，老旧浏览器可通过 legacy 插件另出兼容包;

```mermaid
flowchart LR
  A["vite build"] --> B["Rollup 读入口"]
  B --> C["插件 resolveId / transform"]
  C --> D["Tree shaking + chunk 拆分"]
  D --> E["CSS 抽取 + 资源哈希"]
  E --> F["写 dist"]
```

## esbuild 和 Rollup 各管什么？

| 项 | esbuild | Rollup |
| --- | --- | --- |
| 实现 | Go，多线程 | JS，单线程 |
| 强项 | 转译、预构建与压缩极快 | 精细的 ESM 分析、分块与插件生态 |
| 在 Vite 中 | 依赖预构建、TS/JSX 转译、生产压缩 | 生产打包、Tree shaking、chunk 拆分 |
| 弱项 | 代码分割策略与 CSS 生态较弱 | 大项目纯 JS 处理较慢 |

- 分工原则: 开发期与纯提速环节交给 esbuild，生产产物优化与分块交给 Rollup;
- 例外场景: 简单库或小工具可直接用 esbuild 打包，但复杂拆包仍需 Rollup;

## Vite 和 Webpack 差在哪？

| 维度 | Vite | [Webpack](./001-Webpack打包原理.md) |
| --- | --- | --- |
| 开发启动 | 按需编译，与项目规模近乎无关 | 启动前先构建完整依赖图 |
| 模块加载 | 浏览器原生 ESM | 自实现 runtime 与 `__webpack_require__` |
| 生产构建 | Rollup | 内置 bundler |
| 扩展体系 | 单文件配置 + 统一插件钩子 | Loader 与 Plugin 双体系 |
| HMR 机制 | 沿 ESM 模块图精准更新 | 依赖打包 runtime 热替换 |
| 适用场景 | 现代浏览器前端项目 | 历史存量项目与重度定制构建 |

## 常见坑有哪些？

- CJS 依赖: 未被自动发现预构建时报 `default is not a function`，手动加入 `optimizeDeps.include`;
- 动态 import: 纯变量拼接路径无法静态分析，改用 `import.meta.glob` 显式声明;
- 依赖外部化: 库模式漏配 `build.rollupOptions.external`，会把 React/Vue 整包打进产物;
- 深路径导入: 直接导入依赖内部子文件会绕过预构建，可能把裸 CJS 暴露给浏览器;
- 环境变量: 仅 `VITE_` 前缀变量暴露给客户端，其余只存在于构建期 Node 环境;
- 双引擎差异: dev 走 esbuild 而 build 走 Rollup，插件或别名未同步配置会导致两边行为不一致;
