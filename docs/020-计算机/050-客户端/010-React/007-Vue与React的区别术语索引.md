---
id: f69b500d-fac9-4b33-b3dd-a8a09d0fae4e
anki: true
---

# Vue 和 React 有什么区别？

## 常见问题

- 简述 Vue 和 React 的区别

## 模板与组件形态

- JSX: React 用 JS 书写 UI 的语法扩展，编译成 JS 调用;
- 单文件组件（SFC / .vue）: Vue 把模板、脚本与样式放在 `.vue` 文件;
- 编译细节: 可问 script setup 与 scoped 样式如何编译;
- 模板取舍: JSX 用 JS 表达更灵活，Vue 模板接近 HTML、利编译优化;

## 逻辑复用

- 组合式 API（Composition API）: Vue 复用逻辑 API，函数称 Composable;
- 逻辑复用对比: Vue 在 setup 组合 ref 与钩子，React 用 Hook 与依赖数组;
- 提问方向: 可问 Composable 与 React Hook 的差异;

## 表单与数据流

- v-model: Vue 双向绑定语法糖，底层是 prop 与事件;
- 受控组件（Controlled Component）: React 用 value/onChange 受控;
- 数据流模型: React 表单状态由 state 单一驱动，Vue 是双向绑定语法糖;
- 数据流排查: 输入不能改先查 React onChange 与状态、Vue 响应性;
- 提问方向: 可问两种数据流模型差异、输入失效或延迟怎么查;

## 跨层通信与插槽

- 跨层通信: React 用 Context、Vue 用 provide/inject 避免逐层透传;
- 延伸阅读: 详见[组件通信](./002-组件通信.md);
- slots（插槽）: Vue 父组件向子组件分发模板内容，分默认、具名、作用域;
- 与 React 对比: React 用 children、render props，Vue 用插槽;
- 提问方向: 可问主题登录态共享选型、具名与作用域插槽用法;

## 响应式

- 响应式代理（Reactive Proxy / ref）: Vue 用 Proxy 追踪依赖，赋值触发更新;
- 响应性丢失: 解构 reactive 或破坏引用会失联，视图不更新先查此;
- 提问方向: 可问 ref 与 reactive 区别、解构为何丢失响应性;

## 渲染架构

- 虚拟 DOM（Virtual DOM）: JS 对象树描述 UI，diff 后做最小 DOM 更新;
- 延伸阅读: 原理见[虚拟DOM与diff算法](../../010-理论基础/030-计算机网络/020-虚拟DOM与diff算法.md);
- Fiber 架构: React 可中断、可恢复的链表协调架构，详见[渲染流程](./005-渲染流程.md);
- 自动批处理（Automatic Batching）: 同一事件循环内多次更新合并为一次渲染;
- 批处理差异: React 异步回调也批处理，Vue 用微任务队列合并更新;
- 提问方向: 可问虚拟 DOM diff 与 Fiber 并发渲染的关系;

## 重渲染优化

- useMemo 与 React.memo: 缓存计算结果或跳过 props 未变的组件重渲染;
- 优化边界: React 依赖运行时浅比较，过早 memo 增加维护成本;
- React Compiler: 官方编译器自动插入 memo 化，减少手写 useMemo/memo;

## 并发渲染

- useTransition: 把更新标记为可中断低优先级工作，让交互先响应;
- 时间切片（Time Slicing）: 把长渲染拆小段，让高优先级更新先执行;
- 手工并发取舍: React 需显式切分低优先级更新，Vue 较少需要手工切分;
- 提问方向: 可问搜索输入卡顿如何用 useTransition、何时不该优化;

## 编译期优化

- 静态提升（Static Hoisting）: Vue 编译期跳过静态节点，减少运行时 diff;
- PatchFlag: 编译期标记动态绑定，运行时只检查变化的节点;
- 优化思路对比: Vue 偏编译期模板分析，React 偏运行时调度与手写 memo;
- v-memo: Vue 指令，按依赖数组缓存子树，避免列表或大子树重复 patch;
- 提问方向: 可问编译期与运行时优化差别、v-memo 何时值得用;

## 状态管理与元框架

- Pinia: Vue 官方推荐状态管理库，替代早期 Vuex;
- 生态对比: React 常用 Redux/Zustand/Jotai，Vue 常用 Pinia;
- 选型取舍: 看项目规模与团队熟悉度，小项目不必引入重状态库;
- 元框架（Next.js / Nuxt）: React 与 Vue 的全栈框架，含 SSR、路由与构建;
- 延伸阅读: 渲染模式详见[服务端渲染与渲染模式](./006-服务端渲染与渲染模式.md);
- 提问方向: 可问 Next.js 与 Nuxt 的 SSR 选型及数据流模型差异;
