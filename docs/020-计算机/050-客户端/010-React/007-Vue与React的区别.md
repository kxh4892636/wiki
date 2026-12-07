---
id: 7ce00ba7-e89e-4f1c-b767-d5186381bbb9
anki: true
---

# Vue 和 React 有什么区别？

## 常见问题

- 简述 Vue 和 React 的区别

## 概念索引

- 设计模型: React 主打函数式 + JSX，Vue 主打响应式系统 + 模板单文件组件（SFC）;
- 状态更新: React 靠不可变快照与显式 setter，Vue 靠 Proxy 自动依赖追踪与直接修改;
- 渲染机制: React 靠组件级重渲染 + Fiber 协调，Vue 靠依赖追踪 + 模板编译静态标记;
- 组件通信: React 坚持单向数据流（props/回调/Context），Vue 提供 emit、provide 与 v-model 语法糖;
- 生态与选型: React 生态开放自选库，Vue 官方全家桶开箱即用;

## 设计模型有什么不同？

| 项 | React | Vue |
| --- | --- | --- |
| UI 表达 | JSX（JS 中直接写 UI） | HTML 模板 + 单文件组件（SFC） |
| 组件形态 | 函数组件为主 | 组合式 API（`<script setup>`）或选项式 |
| 逻辑复用 | 自定义 Hook | 组合式函数（Composable） |
| 核心心智 | 不可变数据、显式触发更新 | 响应式代理、直接修改状态 |

```jsx
function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

```vue
<script setup>
import { ref } from "vue";
const count = ref(0);
</script>

<template>
  <button @click="count++">{{ count }}</button>
</template>
```

- 表达自由度: React 的 JSX 借助完整 JS 表达力处理动态逻辑，Vue 的模板用约束换取更强的编译期静态分析;
- 上手曲线: Vue 模板贴近原生 HTML/CSS 易上手，React 心智更偏向纯函数与不可变数据流;

## 状态更新有什么不同？

| 项 | React | Vue |
| --- | --- | --- |
| 读取语义 | 快照，当前渲染周期内值固定 | 响应式对象，随时读到最新值 |
| 修改方式 | 必须调用 `useState` setter 替换新值 | 通过 Proxy 拦截，直接赋值（如 `count.value++`） |
| 批处理 | 自动批处理合并同轮更新 | 异步微任务更新队列去重 |
| 派生计算 | 渲染中直接计算（必要时 `useMemo`） | `computed` 自动缓存并追踪依赖 |
| 副作用侦听 | `useEffect` 需显式声明依赖数组 | `watch` / `watchEffect` 自动收集依赖 |

- 依赖管理: React 显式写依赖数组、控制透明但易漏写；Vue 自动追踪响应式依赖、写法简洁但需理解响应性丢失边界;

## 渲染机制有什么不同？

| 项 | React | Vue |
| --- | --- | --- |
| 核心机制 | 虚拟 DOM Diff + Fiber 并发架构 | 响应式追踪 + 编译优化的虚拟 DOM |
| 默认更新粒度 | 组件子树自顶向下重渲染 | 按依赖精准通知受影响组件更新 |
| 性能手段 | `memo` / `useMemo` / React Compiler | 静态提升、PatchFlag 动态标记、`v-memo` |
| 并发能力 | 原生时间切片、`useTransition` 可中断渲染 | 异步队列调度，较少需要手工并发切分 |

- 优化路径差异: React 通过 Fiber 可中断调度与 React Compiler 解决子树重渲染成本，Vue 借模板编译期的静态提升与 PatchFlag 把运行时 Diff 压到最小;

## 组件通信有什么不同？

- react：单向数据流 + 不可变；
- vue：双向数据流 + 响应式；

| 方向 | React | Vue |
| --- | --- | --- |
| 父 → 子 | `props` | `props` |
| 子 → 父 | 回调 props | `emit` 自定义事件 |
| 跨层 | `Context` | `provide` / `inject` |
| 内容分发 | `children` | `slots`（具名/作用域插槽） |
| 表单双向 | `value` + `onChange` 受控写法 | `v-model` 语法糖 |

## 生态与选型有什么不同？

| 项 | React | Vue |
| --- | --- | --- |
| 路由 | React Router（社区主导） | Vue Router（官方维护） |
| 状态管理 | Redux / Zustand / Jotai（多元） | Pinia（官方推荐） |
| 全栈框架 | Next.js | Nuxt |
| 生态风格 | 开放自由，由社区沉淀最佳实践 | 官方全家桶统一升级，选型决策成本低 |

- 选 React 场景: 需要最大社区生态、跨端（React Native）或重度 TypeScript 函数式团队;
- 选 Vue 场景: 希望官方全家桶开箱即用、模板直观、中小团队追求快速交付;
