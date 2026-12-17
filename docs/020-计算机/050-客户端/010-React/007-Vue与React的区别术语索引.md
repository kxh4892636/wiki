---
id: f69b500d-fac9-4b33-b3dd-a8a09d0fae4e
anki: true
---

# Vue 和 React 有什么区别？

## 常见问题

- 简述 Vue 和 React 的区别

## 模板与组件形态

- JSX: React 用 JS 书写 UI 的语法扩展，编译成函数调用，见 [React JSX](https://react.dev/learn/writing-markup-with-jsx);
- 单文件组件（SFC / .vue）: Vue 把模板、脚本与样式放在一个文件，见 [Vue SFC](https://vuejs.org/guide/scaling-up/sfc.html);
- 模板语法（Template）: Vue 的声明式模板，接近 HTML 且便于编译期分析;
- 提问方向: 可问 JSX 与模板在表达力、类型检查与编译优化上的差异;

## 逻辑复用与数据流

- 组合式 API（Composition API）: Vue 复用逻辑的 API，函数称 Composable，见 [Composition API](https://vuejs.org/guide/extras/composition-api-faq.html);
- Hook: React 复用有状态逻辑的函数，受调用顺序约束;
- v-model: Vue 双向绑定语法糖，底层是 prop 与事件，见 [v-model](https://vuejs.org/guide/components/v-model.html);
- 受控组件（Controlled Component）: React 用 value 与 onChange 受控输入，见 [React 表单](https://react.dev/reference/react-dom/components/input);
- 提问方向: 可问 Composable 与 Hook 的差异、双向绑定与受控组件的数据流差异;

## 跨层通信与响应式

- Context: React 跨层共享数据的机制，详见[组件通信](./002-组件通信.md);
- provide / inject: Vue 跨层提供与注入依赖的 API，见 [provide/inject](https://vuejs.org/guide/components/provide-inject.html);
- 插槽（Slots）: Vue 父组件向子组件分发模板内容，分默认、具名与作用域插槽，见 [Slots](https://vuejs.org/guide/components/slots.html);
- 响应式代理（Reactive Proxy / ref）: Vue 用 Proxy 追踪依赖、赋值触发更新，见 [Vue 响应式](https://vuejs.org/guide/extras/reactivity-in-depth.html);
- 响应性丢失: 解构 reactive 或破坏引用会失联，视图不更新先查此;
- 提问方向: 可问 ref 与 reactive 区别、跨层通信选型;

## 渲染架构

- 虚拟 DOM（Virtual DOM）: 用 JS 对象树描述 UI 再 diff 更新，详见[虚拟DOM与diff算法](../../010-理论基础/030-计算机网络/020-虚拟DOM与diff算法.md);
- Fiber: React 可中断、可恢复的链表协调架构，详见[渲染流程](./005-渲染流程.md);
- 自动批处理（Automatic Batching）: 事件循环内多次更新合并为一次渲染，见 [React 18](https://react.dev/blog/2022/03/29/react-v18);
- 并发渲染（Concurrent Rendering / Time Slicing）: React 把渲染拆段、交互优先，见 [useTransition](https://react.dev/reference/react/useTransition);

## 编译与渲染优化

- 静态提升（Static Hoisting）与 PatchFlag: Vue 编译期标记静态节点与动态绑定，见 [Vue 渲染机制](https://vuejs.org/guide/extras/rendering-mechanism.html);
- 记忆化（Memoization）: React 用 [React.memo](https://react.dev/reference/react/memo) 与 [useMemo](https://react.dev/reference/react/useMemo) 跳过重复渲染与计算;
- React Compiler: React 官方编译器自动插入记忆化，见 [React Compiler](https://react.dev/learn/react-compiler);
- 优化边界: 手写 memo 有维护成本，先用 Profiler 确认瓶颈再优化;
- 提问方向: 可问编译期优化与运行时调度的取舍、何时不该加 memo;

## 状态管理与元框架

- 状态管理（State Management）: React 常用 Redux/Zustand/Jotai，Vue 常用 Pinia;
- Pinia: Vue 官方状态管理库，替代早期 Vuex，见 [Pinia](https://pinia.vuejs.org/);
- 选型边界: 小项目局部状态足够，跨页面共享或复杂更新再引入状态库;
- 元框架（Meta-framework）: Next.js 与 Nuxt 含路由与 SSR，渲染模式见[服务端渲染与渲染模式](./006-服务端渲染与渲染模式.md);
- 提问方向: 可问状态库选型边界、Next.js 与 Nuxt 的渲染模式差异;
