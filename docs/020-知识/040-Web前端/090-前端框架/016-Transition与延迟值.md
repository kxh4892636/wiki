---
id: 998b9df4-5803-4da2-a5e1-ef67b7a26bea
anki: true
---

# 怎样让紧急输入先响应，同时避免大列表卡住？

## 常见问题

- 如何让大列表筛选不阻塞输入框打字？
- useDeferredValue 和防抖是一回事吗？

## Transition 是什么？

- 定位: 把某些状态更新标为可让路的非紧急渲染;
- 行为: 紧急输入先提交，低优先级工作可被打断重做;
- 澄清: 不是新线程，昂贵同步 JS 仍占主线程;

## startTransition 怎样用？

- API: `useTransition` 返回 `[isPending, startTransition]`;
- 标记: startTransition 立即执行函数，只标记其中的状态更新;
- 边界: 受控输入 value 不能标为 Transition，否则打字反馈会不一致;

```mermaid
sequenceDiagram
  participant U as 用户
  participant I as 输入框状态
  participant L as 结果列表
  U->>I: 输入 rea
  I-->>U: 紧急更新先提交，输入框立即显示 rea
  I->>L: startTransition 更新查询值
  Note over L: 后台渲染结果，可被下一次输入打断重做
  U->>I: 继续输入 react
  I-->>U: 输入框立即显示 react
  L-->>U: 后台完成后才提交新结果
```

读图: 输入走紧急更新，昂贵结果走可中断更新；界面可短暂显示“新输入 + 旧结果”。

## await 与定时器里的更新算吗？

- 规则: await 或 setTimeout 之后的 setter 默认不继承标记;
- 做法: 在这些回调里再包一层 startTransition;
- 顺序: Transition 本身不保证多个请求的返回顺序;

## 多个 Transition 会互相拖累吗？

- 变化: 19.3 发布说明称 Transition 改为独立渲染;
- 冲突: 当前参考页仍写可能合并，别把任一口径当永久保证;
- 版本: 对照 [19.3 说明](https://react.dev/blog/2026/09/09/react-19-3) 与 [useTransition](https://react.dev/reference/react/useTransition);

## useDeferredValue 是什么？

- 作用: 让一部分界面先用旧值渲染，再在后台追上新值;
- 例子: input 绑定即时 query，昂贵结果读延迟的 deferredQuery;
- 初次: 不传 initialValue 时，首次直接返回当前值;
- 可选: 传 initialValue 可让首次先用安全占位值;

```tsx
function Search({ query }) {
  const deferredQuery = useDeferredValue(query);
  const stale = query !== deferredQuery;
  return <Results query={deferredQuery} dimmed={stale} />;
}
// query 从 "re" 变 "react"：输入相关界面立即用新值
// 昂贵的 Results 可先用 "re" 的结果，等后台追上再换成 "react"
```

读例: 延迟值没有固定毫秒等待；它利用可打断调度保留旧结果，网络请求是否减少要另行控制。

## 它和防抖、节流差在哪？

- 机制: 没有固定等待时间，React 一有空就尝试后台渲染;
- 网络: 不会自动减少请求次数，防抖与缓存应在数据层做;
- 配合: 昂贵子组件要用 memo 或编译器才能跳过重算;

## 过期内容如何提示？

- 判据: `query !== deferredQuery` 表示结果还没追上输入;
- 表现: 可降低旧结果透明度或显示“更新中”;
- Suspense: 新值挂起时可保留旧内容，准备好再切换;
- 注意: 未提交的后台渲染不会运行 Effect;

出处: React [useDeferredValue](https://react.dev/reference/react/useDeferredValue) 与 [useTransition](https://react.dev/reference/react/useTransition)。
