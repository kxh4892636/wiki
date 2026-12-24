---
id: a4d68611-23ba-4ab9-9d61-e12d5803a4cd
anki: true
---

# 什么时候该用 ref，怎样安全地操作 DOM？

## 常见问题

- 什么时候该用 ref 而不是 state？
- 怎样把 ref 传给 DOM 或子组件？

## ref 保存的是什么？

- 容器: `useRef(initial)` 返回带 `current` 的可变对象;
- 稳定: 同一组件后续渲染拿到同一个对象;
- 不触发: 修改 `current` 不会通知 React 重新渲染;

## state 与 ref 怎么选？

- state: 需要显示在界面上的值;
- ref: 定时器 ID、DOM 节点等不直接决定界面的句柄;
- 局部变量: 只在一次渲染内使用的临时计算;

## 渲染期为何别读写 current？

- 纯度: ref 变化不进快照，重试时结果可能不同;
- 例外: 可预测的一次性惰性初始化;
- 替代: UI 值用 state，Effect 内读当前上下文用 Effect Event;

## 怎样拿到 DOM 节点？

- 绑定: 把 ref 传给元素的 `ref` 属性;
- 时机: React 在提交阶段关联，清理时解除;
- 使用: 在事件或 Effect 里调用 focus、滚动或测量;

```tsx
function Search() {
  const inputRef = useRef(null);
  return <input ref={inputRef} onFocus={() => inputRef.current?.select()} />;
}
```

```mermaid
sequenceDiagram
  participant R as React 渲染
  participant D as 真实 DOM 节点
  participant M as ref.current
  R->>D: 创建或复用节点
  Note over R,M: 渲染阶段不读写 current
  R->>M: 提交阶段写入节点引用
  M->>D: 事件或 Effect 调用 focus、滚动、测量
  D->>M: 卸载或 ref 变化时解除引用
```

读图: ref 引用在提交阶段才可用，所以渲染函数里不能假设节点已挂载。

```jsx
function CloseButton() {
  const buttonRef = useRef(null);
  useEffect(() => {
    buttonRef.current?.focus();
  }, []);
  return <button ref={buttonRef}>关闭</button>;
}
```

读例: 提交阶段 ref 指向按钮后，Effect 才能成功调用 `focus()`；渲染期调用时节点尚未关联。

## 动态列表怎样保存多个节点？

- 回调 ref: 每项传入一个接收节点的函数;
- 清理: 返回清理函数从 Map 删除，保持注册与移除对称;
- 禁止: 不要在 `map` 循环里调用 `useRef`;

## 怎样只暴露有限命令？

- 函数组件: React 19 可直接接收 `ref` prop，再转给内部节点;
- 封装: `useImperativeHandle` 只暴露 focus 等受控方法;
- 取舍: 不把整个 DOM 交给父组件随意修改;

## 什么时候访问子组件内部 DOM？

- 回调 ref: 可在提交与清理时报告节点;
- 避免: 不绕过组件 API 去改别人的 DOM;
- 边界: React 管理的节点不要手动删改，否则两边状态失配;

出处: React [useRef](https://react.dev/reference/react/useRef)、[用 ref 操作 DOM](https://react.dev/learn/manipulating-the-dom-with-refs) 与 [useImperativeHandle](https://react.dev/reference/react/useImperativeHandle)。
