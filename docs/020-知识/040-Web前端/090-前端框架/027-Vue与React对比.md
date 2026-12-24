---
id: 56aa8c10-493b-4bfa-9474-e8e8bfddc636
anki: true
---

# Vue 和 React 的核心区别是什么，应该怎么选？

## 常见问题

- 简述 Vue 和 React 的区别

口径: 对照 React 19.x 与 Vue 当前 3.5.x 稳定线，只比较更新心智；具体补丁号从 [Vue Releases](https://vuejs.org/about/releases.html) 查。

## 写法与组件模型怎么不同？

- React: 函数组件返回 JSX，逻辑直接写在 JS 中;
- Vue: 单文件组件合并 template、script、style;
- 取舍: JSX 灵活，Vue 模板约束换来编译期分析;

## 响应式与更新心智差在哪？

- React: state 是渲染快照，setter 请求下一轮更新;
- Vue: ref/reactive 自动追踪读写并通知使用者;
- 更新: 都异步批量，React 显式调度，Vue 自动追踪;

```mermaid
flowchart LR
  subgraph R["React：显式请求更新"]
    A["事件 setCount(1)"] --> B["更新入队"] --> C["重新调用组件并 diff"] --> D["提交 DOM"]
  end
  subgraph V["Vue：响应式追踪"]
    E["事件 count.value++"] --> F["通知依赖该值的渲染"] --> G["补丁对应节点"]
  end
```

读图: React 靠调度重算组件再比较差异，Vue 按依赖集合通知使用者；两者最终都异步批量更新 DOM。

## 为什么 React 读旧值而 Vue 读到新值？

- React: count 是本次渲染的常量，setter 不改变它;
- Vue: ref.value 赋值后立即读到新值;
- DOM: Vue 的值已变，界面仍等 nextTick 更新;

```ts
// React：假设本次渲染 count = 0
setCount(count + 1);
console.log(count); // 0：快照未变，下一轮渲染才是 1

// Vue 3：ref 是带 .value 的响应式对象
count.value++;
console.log(count.value); // 1：值已变，DOM 仍等 nextTick 更新
```

读例: 同样“加一后立刻读”，React 读到本次渲染的旧常量，Vue 直接读到代理里的新值；但两者界面都还没同步更新。

## 逻辑复用有哪些不同？

- React Hook: 每次渲染都执行，必须固定调用顺序;
- Vue 组合式函数: setup 执行一次，用 ref/reactive 保持响应;
- 边界: React 闭包记住当次快照，Vue 解构 reactive 可能失联;

## 数据流与跨层通信怎样比较？

- React: props 向下、回调向上，常用受控组件;
- Vue: v-model 是 prop 加更新事件的语法糖;
- 跨层: React 用 Context，Vue 用 provide/inject;

## 编译与运行时优化有何不同？

- React: 靠运行时协调，可用 memo 与编译器记忆化;
- Vue: 模板编译标记静态节点、属性补丁与动态子树;
- 结论: 机制不同，不能简单断言哪个总更快;

## 生态与选型看什么？

- 官方方案: Vue 有 Router 与 Pinia，React 多组合社区库;
- 共性: 都支持 SSR、流式、路由与状态管理，概念可迁移;
- 选型: 看团队熟悉度、生态、调试经验与瓶颈，而非口号;

出处: React [state 像快照](https://react.dev/learn/state-as-a-snapshot)，Vue [响应式基础](https://vuejs.org/guide/essentials/reactivity-fundamentals.html) 与 [渲染机制](https://vuejs.org/guide/extras/rendering-mechanism.html)。
