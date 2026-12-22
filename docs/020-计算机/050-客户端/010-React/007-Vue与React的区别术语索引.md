---
id: f69b500d-fac9-4b33-b3dd-a8a09d0fae4e
anki: true
---

# Vue 和 React 有什么区别？

## 常见问题

- 简述 Vue 和 React 的区别

## 知识点清单

- JSX 与模板：React 用 JSX 写界面，Vue 用 HTML 模板;
- 响应式：Vue 自动追踪依赖，React 显式更新后重算;
- 逻辑复用：React 用 Hook（钩子），Vue 用组合式函数;
- 数据流：React 常用受控组件，Vue 用 v-model 语法糖;
- 渲染：都用 Virtual DOM（虚拟 DOM）与 diff（差异比较）;
- 生态：都有状态管理与元框架，小项目先用局部状态;

## 写法差异：JSX、模板与单文件组件

- React JSX: 在 JavaScript 中写类 HTML 结构，可直接组合逻辑;
- Vue 模板: 模板、脚本与样式同放单文件组件（SFC），接近 HTML;
- 取舍: JSX 更自由，Vue 模板约束更多、便于编译优化;

## 响应式与更新心智有什么不同？

- React: state 是一次渲染的快照，setter 请求下一轮更新;
- React 更新: 重跑组件生成虚拟 DOM（界面的 JS 对象副本），再 diff 更新 DOM;
- 并发渲染: Fiber 让 React 渲染可中断，紧急交互先响应;
- 批处理: batching 把同轮多次更新合并成一次渲染;
- Vue: 响应式代理追踪依赖；解构对象或丢引用会失联;
- 怎么选: Vue 常变小块更省心，React 擅长显式调度;

```tsx
// React：假设 count = 0，state 是本次渲染的快照
setCount(count + 1);
console.log(count); // 输出 0，下一轮渲染才是 1
```

```ts
// Vue：假设 count = 0，ref 的 .value 读写代理到真实值
count.value++;
console.log(count.value); // 输出 1
```

示例结果: React 立刻读到旧快照，靠下一轮渲染更新；Vue 改完立刻读到新值，DOM 更新仍会异步批量执行;

## 逻辑复用：Hook 与组合式函数有何区别？

- 是什么: 都把有状态逻辑抽出复用，通常以 use 开头;
- React Hook: 每次渲染都执行，必须固定顺序，不能放条件里;
- Vue: 组合式 API 初始化时执行一次，内部可注册响应式状态;
- 边界: 闭包让 Hook 记住当次渲染的值；Vue 的响应式引用要保活;

## 数据流与跨层通信怎么比较？

- 受控组件: React 把输入值交给 state，校验联动更直接;
- 非受控组件: 值由 DOM 自己保存，代码更少;
- v-model: 本质是 prop 加更新事件，仍是单向数据流;
- Context: 祖先提供值，省去逐层传 props，值变消费者重渲染;
- provide/inject: Vue 提供与注入，传响应式对象可保持更新;
- 插槽与 children: 都用于父级传入界面结构，复用布局;

## 优化手段与生态怎么选？

- Vue 编译期: 模板标出静态与动态部分，运行时只更新变化处;
- React 优化: 更依赖运行时协调，可用记忆化（Memoization）缓存;
- 状态管理: Vue 提供官方方案，React 多依赖社区库;
- 元框架: 都能统一路由、数据获取与服务端渲染（SSR），见[渲染模式](./006-服务端渲染与渲染模式.md);
- 选型: 没有哪种框架总更快，先看团队、生态与瓶颈;
