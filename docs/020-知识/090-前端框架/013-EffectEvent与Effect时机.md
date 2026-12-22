---
id: 1d39fcaa-4931-425f-bebd-d7f6b39b1b28
anki: true
---

# 为什么需要 Effect Event，几种 Effect 的时机差在哪？

## 常见问题

- 为什么改了主题不该重连聊天室？
- useEffect、useLayoutEffect 与 useInsertionEffect 怎么选？

## Effect 里的事件逻辑有何难处？

- 场景: 连接成功时弹通知，通知内容要使用当前主题;
- 问题: 把主题列进依赖，改主题就会重新连接;
- 旧办法: 禁用依赖检查会藏住真正不同步的问题;

## Effect Event 是什么？

- API: `useEffectEvent(callback)` 定义属于 Effect 的事件逻辑;
- 读取: 被调用时看到已提交渲染的当前 props 与 state;
- 身份: 返回函数每次渲染身份都变，故意排除出依赖数组;
- 版本: React 19.2 起稳定，见 [发布说明](https://react.dev/blog/2025/10/01/react-19-2);

```tsx
const onConnected = useEffectEvent(() => notify("已连接", theme));
useEffect(() => {
  const connection = connect(roomId);
  connection.on("connected", onConnected);
  connection.connect();
  return () => connection.disconnect();
}, [roomId]);
```

```mermaid
sequenceDiagram
  participant E as useEffect(roomId)
  participant C as 外部连接
  participant H as onConnected（Effect Event）
  participant UI as 通知界面
  E->>C: 建立连接，依赖只有 roomId
  Note over H: theme 不写进依赖数组
  C-->>H: 触发 connected 事件
  H->>UI: notify("已连接", 当前 theme)
  Note over E: 只改 theme 不重连；只改 roomId 才先 cleanup 再 setup
```

读图: 连接生命周期由 `roomId` 决定，通知读取当前的 `theme` 却不会触发重连。

## 它能在哪里调用？

- 允许: 同一组件的 `useEffect`、`useLayoutEffect`、`useInsertionEffect`;
- 也允许: 同一组件的其他 Effect Event 内调用;
- 禁止: 渲染期、普通事件处理器、传给别的组件或 Hook;

## 什么时候不该用它？

- 非事件: Effect 真正同步逻辑读取的输入仍要进依赖;
- 误用: 用它绕开 lint 或制造稳定回调，会掩盖 bug;
- 判据: 只有外部事件发生时才需要的读取，才归它;

## useEffect 相对绘制何时运行？

- 一般: 非交互引起的 Effect 通常等浏览器绘制后;
- 交互: 交互引起的 Effect 可能在绘制前运行;
- 结论: 不能承诺永远在绘制之后;

## 布局 Effect 与普通 Effect 怎么选？

- useLayoutEffect: DOM 提交后、绘制前同步运行，可防布局闪烁;
- 代价: 代码与触发的同步更新都会阻塞绘制;
- 限制: 服务端不执行，也没有布局可测;

## useInsertionEffect 用在哪？

- 用户: 主要为 CSS-in-JS 库在布局 Effect 前插入样式;
- 限制: 此时 ref 未关联，也不能更新 state;
- 边界: 不是应用代码的更快版 Effect;

```mermaid
flowchart TD
  S["一次提交开始"] --> I["useInsertionEffect：为布局准备样式"]
  I --> L["useLayoutEffect：绘制前读布局并同步修正"]
  L --> P["浏览器绘制"]
  P --> E["useEffect：通常绘制后异步"]
```

读图: 越靠前越接近提交与绘制；`useLayoutEffect` 会阻塞绘制，普通 `useEffect` 通常不阻塞，但离散交互时可能提前。

出处: React [useEffectEvent](https://react.dev/reference/react/useEffectEvent)、[useLayoutEffect](https://react.dev/reference/react/useLayoutEffect) 与 [useInsertionEffect](https://react.dev/reference/react/useInsertionEffect)。
