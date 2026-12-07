---
id: e158c8ff-744b-4b7f-9d18-d5d1835c612b
anki: true
---

# React 的 Effect Hook 机制是什么？

## 常见问题

- 简述 React 中的 Effect Hook 机制
- 什么场景下不该用 useEffect？

## 概念索引

- Effect: 将 React 组件与外部系统同步的机制，由 setup 与 cleanup 组成;
- 执行时机: 提交后触发，`useLayoutEffect` 同步阻断绘制，`useEffect` 通常绘制后运行;
- 依赖数组: 用 `Object.is` 逐项比较响应式值，决定是否重新同步;
- cleanup: 在下一次 setup 运行前与组件卸载时执行，撤销旧副作用;
- 使用边界: 不用于派生状态、用户交互逻辑与纯同步初始化;

## Effect 解决什么问题？

- 网络连接: 在 setup 中建立连接，在 cleanup 中断开连接;
- 事件订阅: 注册浏览器或第三方监听，cleanup 负责取消订阅;
- 定时器: 创建 `setInterval` / `setTimeout`，cleanup 中清除计时器;
- 第三方控件: 初始化非 React 管理的图表或编辑器实例，cleanup 销毁实例;

```jsx
useEffect(() => {
  const connection = createConnection(roomId);
  connection.connect();
  return () => connection.disconnect();
}, [roomId]);
```

## 执行时机是什么？

| Hook | 执行时机 | 典型用途 |
| --- | --- | --- |
| `useInsertionEffect` | DOM 变更前同步执行 | CSS-in-JS 库动态注入样式标签 |
| `useLayoutEffect` | DOM 提交后、浏览器绘制前同步执行 | 测量布局尺寸、同步修正位置防闪烁 |
| `useEffect` | 通常在浏览器绘制后异步执行 | 订阅、网络请求、日志与第三方同步 |
| `useEffectEvent` | 在 Effect 内读取最新非响应式值 | 避免无关回调导致 Effect 重复重连 |

- 异步不阻塞: `useEffect` 推迟到绘制后运行，避免副作用阻塞首屏或交互帧渲染;
- 同步防闪烁: `useLayoutEffect` 阻塞浏览器绘制，适合读 DOM 几何尺寸后立刻二次同步更新;
- 交互特例: 由离散用户交互（如点击）触发的 `useEffect` 可能在绘制前被提前冲刷;
- 服务端跳过: SSR 阶段只生成静态 HTML，不运行任何 Effect;

## 依赖数组如何工作？

| 写法 | 行为 | 适用场景 |
| --- | --- | --- |
| 省略依赖 | 每次组件提交后都先 cleanup 再 setup | 极少使用，容易引发过度执行 |
| `[]` | 仅首次挂载 setup，卸载时 cleanup | 不依赖任何响应式值的初始化 |
| `[a, b]` | 任一项变化时先 cleanup 旧闭包再 setup 新闭包 | 常规外部系统同步 |

- 比较规则: React 对依赖数组逐项用 `Object.is` 浅比较，引用变化即视为改变;
- 响应式值: 组件内读取的 props、state 及基于它们计算出的变量和函数都须列入依赖;
- 长度固定: 依赖数组必须是静态字面量且长度固定，配合 ESLint 规则防漏写导致旧闭包;

```jsx
useEffect(() => {
  let ignore = false;
  setData(null);

  fetchData(id).then((result) => {
    if (!ignore) setData(result);
  });

  return () => {
    ignore = true;
  };
}, [id]);
```

## setup 与 cleanup 如何配对？

```mermaid
flowchart LR
  M["首次提交"] --> S1["执行 setup(v1)"]
  S1 -->|"依赖变为 v2"| C1["执行 cleanup(v1)"]
  C1 --> S2["执行 setup(v2)"]
  S2 -->|"组件卸载"| C2["执行 cleanup(v2)"]
```

- 首次挂载: 提交后运行初始闭包的 setup;
- 依赖更新: 先运行上一次闭包的 cleanup 撤销旧同步，再运行新闭包的 setup;
- 组件卸载: 执行最后一次 setup 返回的 cleanup，彻底释放外部资源;
- StrictMode: 开发期挂载时会额外执行一次 `setup → cleanup → setup`，暴露未清理的泄漏;

## 何时不该用 Effect？

- 派生 state: 能直接由现有 props/state 算出的值，在渲染期间直接计算（必要时用 `useMemo`）;
- 用户交互: 点击、提交表单等由特定事件触发的动作，直接写在事件处理函数中;
- 跨组件通知: 表单提交后发请求属于事件逻辑，不要先 `setState` 再靠 Effect 监听触发;
- 数据获取: 生产应用优先用框架数据加载器或缓存库（如 React Query），减少手写竞态与缓存;
- 惰性初始化: 只算一次的初始 state 直接传初始化函数给 `useState(() => compute())`;
