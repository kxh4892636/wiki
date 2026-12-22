---
id: 9d183568-54c3-4809-b0fc-452c3c3eb5af
anki: true
---

# Hook 为什么必须按固定顺序调用，StrictMode 在检查什么？

## 常见问题

- 为什么 Hook 不能写在条件或循环里？
- StrictMode 开发时为什么重复执行 Effect？
- 自定义 Hook 会共享状态吗？

## 为什么 Hook 要固定顺序？

- 匹配: React 按调用顺序把每次渲染的 Hook 对上状态;
- 后果: 条件或循环跳过调用，会造成内部状态错配;
- 位置: 只在组件或自定义 Hook 顶层调用;

```jsx
function Bad({ enabled }) {
  const [count, setCount] = useState(0);
  if (enabled) useEffect(() => subscribe(), []);
  const id = useId();
  return <p id={id}>{count}</p>;
}
// enabled=true ：useState → useEffect → useId
// enabled=false：useState → useId
// 调用顺序变了，后面的 Hook 对不上原槽位，可能报错或状态错乱
```

读例: Hook 按调用位置记状态；条件分支应放进顶层 Hook 内部，或拆成独立子组件。

## 条件逻辑该放哪？

- 内部化: 顶层照常调 Hook，把判断放进回调或 Effect 内;
- 拆组件: 条件成立时才渲染子组件，让 Hook 属于它;
- 例外: `use` 读取资源允许写在分支，但仍须在组件或 Hook 中;

## 组件和 Hook 为什么不能当普通函数？

- 组件: 用 `<Profile />` 让 React 决定调用与身份;
- 直接调用: `Profile()` 绕过调度，Hook 可能关联到调用者;
- Hook 传参: 不把 Hook 当普通属性动态传入;

## 自定义 Hook 复用了什么？

- 是什么: 以 `use` 开头的函数，内部组合其他 Hook;
- 复用: 复用有状态逻辑的实现，不是共享同一份 state;
- 场景: 多个组件需要同一种订阅或在线状态行为;
- 边界: 简单生命周期包装常反而藏住依赖;

```mermaid
flowchart TB
  H["useOnlineStatus：一份实现代码"]
  A["组件 A 实例：自己的 isOnline state"]
  B["组件 B 实例：自己的 isOnline state"]
  H -->|"调用一次"| A
  H -->|"另一次调用"| B
```

读图: 自定义 Hook 共享的是实现逻辑，不是同一份 state；两个组件各有自己的订阅和状态槽。

## 自定义 Hook 怎样正确清理？

- 对称: 订阅事件就要成对移除，例如 online 与 offline;
- 初值: 订阅建立时读一次当前值，客户端提交后校准;
- 更稳: 需要一致快照与 SSR 时用 useSyncExternalStore;

## useId 与 useDebugValue 各管什么？

- useId: 生成无障碍关联用的稳定标识，不用于列表 key;
- SSR: 每个独立 root 用不同的 identifierPrefix 防 ID 冲突;
- 同应用: 服务端与客户端用相同前缀；当前不能用于 async Server Components;
- useDebugValue: 只给 DevTools 显示标签，不渲染到页面;

## StrictMode 在开发期检查什么？

- 范围: 组件体、初始化与更新函数、reducer、memo 计算;
- Effect: 额外跑一次 setup→cleanup→setup，检查资源泄漏;
- ref: 回调 ref 也会多测设置与清理;
- 生产: 这些额外检查不执行，不能拿开发日志次数推断生产;
- 版本: React 19.3 起水合期间也双调 Effect，见 [19.3 说明](https://react.dev/blog/2026/09/09/react-19-3);

## StrictMode 会重复点击处理器吗？

- 不会: 事件处理器只由真实交互触发;
- 修复: 重复 Effect 暴露的是缺失清理，不是加 ref 跳过;
- 应用: 推荐包住根组件，尽早暴露不纯与泄漏;

```text
开发环境 StrictMode：setup → cleanup → setup（额外的检查循环）
生产环境：setup → … → 卸载时 cleanup
点击事件处理器：只在真实点击时调用一次，不参与双调
```

读例: 双调是开发期探针；若连接、监听或计时器缺少清理，第二次 setup 就会留下重复资源。

出处: React [Hook 规则](https://react.dev/reference/rules/rules-of-hooks)、[自定义 Hook](https://react.dev/learn/reusing-logic-with-custom-hooks)、[useId](https://react.dev/reference/react/useId) 与 [StrictMode](https://react.dev/reference/react/StrictMode)。
