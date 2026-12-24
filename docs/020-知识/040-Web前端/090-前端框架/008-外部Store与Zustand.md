---
id: 524ae8c0-94e7-47d4-a79a-c2eb75d24d2f
anki: true
---

# 跨组件状态何时放进外部 store，Zustand 怎样避免无效订阅？

## 常见问题

- 什么时候需要组件外的 store？
- Zustand 选择器为什么会造成重复渲染？

## 什么时候值得用外部 store？

- 场景: 跨路由、无关区域或非 React 代码也要读写;
- 角色: 把共享状态放到组件树外，组件按需订阅;
- 取舍: 会引入全局依赖，状态范围别无限扩大;

## useSyncExternalStore 的契约？

- 职责: 把外部 store 正确接入 React 渲染;
- 订阅: `subscribe` 注册回调，并返回取消订阅函数;
- 快照: 数据没变时 `getSnapshot` 必须返回同一引用;
- 例子: 浏览器地址等外部数据源也可用它，见手写路由篇;

```mermaid
sequenceDiagram
  participant C as 组件
  participant U as useSyncExternalStore
  participant S as 外部 store
  C->>U: subscribe(callback)
  U->>S: 注册监听并取得取消函数
  C->>U: getSnapshot()
  U-->>C: 返回当前快照引用
  S->>U: 数据变化，调用监听
  U-->>C: 引用变了才安排更新
```

读图: 外部变化先通知订阅回调，React 再比较前后快照引用决定是否更新；同一引用会被视为没变。

## Zustand 如何组织 store？

- 定义: `create` 接收 `set`、`get`，返回可订阅的 Hook;
- 更新: `set` 可传片段或基于旧 state 的函数;
- 读取: action 里 `get()` 读调用时的当下值，不等同闭包旧值;

## selector 为何需要稳定结果？

- 比较: Zustand 5 按 Object.is 比较选择结果，默认 create 不接受自定义相等函数;
- 风险: 每次返回新对象会让更新无法收敛，可能报 Maximum update depth exceeded;
- 建议: 只选需要的原始值，或分别选择字段;
- useShallow: 组合多个字段时用浅比较选择器;

```tsx
const { count, increment } = useCounter(
  useShallow((state) => ({ count: state.count, increment: state.increment })),
);
```

```tsx
const bad = useCounter((state) => ({ count: state.count, step: state.step }));
// 每次选择都新建对象，Object.is 永不相等；v5 可能陷入无限更新并报 Maximum update depth exceeded

const good = useCounter(
  useShallow((state) => ({ count: state.count, step: state.step })),
);
const simple = useCounter((state) => state.count); // 原始值直接比较
```

读例: 每次返回新对象比“多渲染几次”更严重，v5 可因此无限循环并抛错；优先选原始值，确需组合字段时用 useShallow 或返回稳定引用。

## persist 怎样保存状态？

- 标识: `name` 是存储键，多个 store 不要共用;
- 存储: 默认 localStorage，可用 `createJSONStorage` 更换适配器;
- 范围: 用 `partialize` 只存需要的字段，函数不适合直接存;

## 数据结构变了怎么兼容？

- version: 标识持久化结构版本;
- migrate: 把旧结构转换成新结构;
- 健壮性: 本地存储可能缺失或损坏，恢复时要校验并补默认值;

版本与出处: Zustand 官方 [持久化指南](https://zustand.docs.pmnd.rs/integrations/persisting-store-data)、[useShallow](https://zustand.docs.pmnd.rs/hooks/use-shallow) 与 [v5 迁移](https://zustand.docs.pmnd.rs/migrations/migrating-to-v5)；外部订阅契约见 React [useSyncExternalStore](https://react.dev/reference/react/useSyncExternalStore)。
