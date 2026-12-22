---
id: ce2f5597-a56d-4ac1-8b6e-13fb9de8c121
anki: true
---

# React 如何减少无效重渲染，什么时候值得上编译器？

## 常见问题

- React 如何减少无效重渲染、优化渲染性能？
- React Compiler 能替代手写 memo 吗？

## 怎样判断是否值得优化？

- 先测量: 用 Profiler 或浏览器时间线找出昂贵交互;
- 目标: 降低用户可感知延迟，而不是单看渲染次数;
- 顺序: 先状态下沉、删多余 Effect，再考虑缓存;

```mermaid
flowchart TD
  M["交互变慢"] --> P["用 Profiler 与浏览器时间线测量"]
  P --> Q{"瓶颈在哪"}
  Q -->|"Effect 级联更新"| E["移回渲染计算或事件处理"]
  Q -->|"昂贵计算或引用总变"| C["先稳定状态结构，再 memo、useMemo 或编译器"]
  Q -->|"DOM 或网络"| D["优化渲染粒度、列表或缓存"]
```

读图: 记忆化只处理可跳过的计算与引用问题；先定位瓶颈，再决定是否缓存。

## 父组件更新为何让子组件重算？

- 默认: 父级重渲染通常会继续重算子组件;
- 边界: 重算不等于重建 DOM，见 [渲染流程](009-React渲染流程与生命周期.md);
- 信号: 昂贵计算可被缓存，简单渲染通常不值得;

## useMemo 与 useCallback 缓存什么？

- useMemo: 缓存纯计算结果，依赖按 `Object.is` 比较;
- useCallback: 缓存函数本身，常配合 `memo` 子组件;
- 可靠性: React 可能丢弃缓存，正确性不能依赖缓存必定命中;
- 前提: 依赖列全，新建对象或函数会让缓存失效;

```tsx
const visibleRows = useMemo(() => filterRows(rows, query), [rows, query]);
// rows、query 引用都没变 → 复用上次过滤结果
// 父级写成 rows={[...list]} → 每次传新数组，依赖变化，缓存总失效
```

读例: 缓存命中取决于依赖逐项相等；不稳定输入会让计算看起来像“缓存没生效”。

## memo 能跳过哪些更新？

- 行为: 浅比较每个 prop，相等才跳过这次渲染;
- 不能挡: 自身 state 或读取的 Context 变化仍会更新;
- 自定义比较: 要覆盖所有影响输出的 props，且比较成本低于重渲染;

## 为什么缓存了还在重新计算？

- 输入不稳: 每次新建数组、对象或回调会让依赖失效;
- 传递链: 一个总在变的 prop 就能破坏整次 memo;
- 做法: 先稳住上游身份，或把构造移进 useMemo;

## React Compiler 做了什么？

- 时机: 构建期分析组件与 Hook 的数据依赖;
- 收益: 自动记忆化可安全复用的计算和值，减少手写缓存;
- 边界: 依赖代码遵守 React 规则，不会把任意副作用改正确;
- 版本: 编译器 1.0 于 2025-10-07 发布，见 [官方说明](https://react.dev/blog/2025/10/07/react-compiler-1);

## 接入编译器要注意什么？

- 不是默认: 安装 React 不会自动开启编译器;
- 方式: Babel 插件要在其他改写源码的插件之前运行;
- 默认: infer 模式会自动识别组件与 Hook，大多数情况不需要 `use memo`;
- 指令: annotation 模式或显式覆盖才用 `use memo` 纳入；`use no memo` 可临时排除，需记录原因;
- 取舍: 它不替代状态结构优化，也不替代网络缓存;

## Profiler 与 DevTools 各看什么？

- 组件面板: 查组件树、props、state 与 Hook 值;
- Profiler 回调: 每次提交报告 actualDuration 与 baseDuration;
- 解释: actualDuration 明显低于 baseDuration 常说明跳过了部分工作;
- 边界: 渲染耗时不含网络、布局与绘制，要结合浏览器时间线;

## React 19.2 的性能时间线多了什么？

- 轨道: Chrome DevTools 中新增 Scheduler 与 Components 等 React 轨道;
- 用途: 看哪些更新紧急、何时让路、何时渲染或运行 Effect;
- 版本: React 19.2 发布说明列出该能力，见 [19.2](https://react.dev/blog/2025/10/01/react-19-2);

## Effect 级联更新为何危险？

- 信号: 一次提交后立刻触发新的更新;
- 常见原因: Effect 里设置可派生的 state，或互相同步;
- 修法: 移回渲染计算或事件，不要只用 memo 掩盖;

出处: React [useMemo](https://react.dev/reference/react/useMemo)、[memo](https://react.dev/reference/react/memo)、[Profiler](https://react.dev/reference/react/Profiler)、[编译器安装](https://react.dev/learn/react-compiler/installation) 与 [use memo 指令](https://react.dev/reference/react-compiler/directives/use-memo)。
