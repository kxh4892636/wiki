---
id: 1d1b1aff-46e1-4063-be60-94bb3bd3ec67
anki: true
---

# Vite 开发时为什么快，生产构建又为什么要打包？

## 常见问题

- 简述 Vite 的原理, 它为什么比 Webpack 冷启动快;
- 依赖预构建做了什么, 缓存在哪、什么时候失效;
- Vite 的 HMR 怎么知道该更新哪个模块;
- Vite 生产构建为什么用 Rollup, esbuild 又负责什么;
- CJS 依赖、动态 import 路径、依赖外部化踩坑怎么排查;

## 开发服务器为什么不先整体打包？

- 背景: 浏览器原生支持 ESM，可直接加载模块
- 做法: 依赖预构建一次，业务源码按请求转换，未访问的暂不处理
- 代价: 嵌套导入逐层请求，首屏可能形成网络瀑布

## 依赖预构建做什么，何时失效？

- 把 CommonJS、UMD 转成 ESM，并合并内部模块很多的依赖
- 只用于开发，结果在 node_modules/.vite，锁文件或相关配置变化时重跑
- 官方文档写明由 Rolldown 完成，不再沿用早期 esbuild 的描述

## HMR 怎样找到更新边界？

- 服务器记录导入关系，文件变化后沿链寻找能接受更新的模块
- import.meta.hot.accept 表示可自行替换，框架模板通常已配好
- 找不到接收者就整页刷新，状态丢失；HMR 不负责生产容错

```mermaid
flowchart LR
  F["文件修改"] --> G["沿模块图找接收边界"]
  G -->|"找到"| H["客户端执行 accept 回调"]
  G -.->|"找不到"| R["整页刷新"]
```

读图：更新只替换被接受的模块；没有边界时退回整页刷新。

## 生产构建为什么仍要打包？

- 网络成本: 未打包的嵌套导入有更多往返请求
- 优化: 合并、拆分、压缩、删死代码，并给资源加哈希便于缓存
- 官方说明早期是 esbuild 加 Rollup，现在用 Rolldown 与 Oxc 统一管线

## 常见坑按什么根因排查？

- 漏预构建: CJS 依赖或链接包异常时显式纳入并重建缓存
- 动态导入: 路径越能静态枚举越易分析，运行时拼接路径无法预知
- 外部化: 打包库时把宿主提供的依赖标为外部，别重复打进产物
- Vite 只转译 TypeScript 不查类型，构建成功不能代替类型检查

来源：[Why Vite](https://vite.dev/guide/why)、[依赖预构建](https://vite.dev/guide/dep-pre-bundling)、[HMR API](https://vite.dev/guide/api-hmr)、[生产构建](https://vite.dev/guide/build)、[功能](https://vite.dev/guide/features)。查对日期 2026-12-23。