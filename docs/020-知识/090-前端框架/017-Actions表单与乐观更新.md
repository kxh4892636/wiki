---
id: d82b117e-dfd7-45d2-b1a1-54fb4384447f
anki: true
---

# React 19 的 Actions 怎样管理表单、等待与乐观更新？

## 常见问题

- Actions 怎样简化表单提交状态？
- 乐观更新失败后怎样回滚？

## Actions 是什么？

- 定义: Transition 中可异步更新状态的函数;
- 自动管理: pending、错误边界与乐观状态回退;
- 版本: React 19 起稳定，见 [19.0 发布说明](https://react.dev/blog/2024/12/05/react-19);

## useActionState 返回什么？

- API: 返回状态、派发函数与 `isPending`;
- 签名: 收旧状态与载荷，用前次结果算新状态;
- 顺序: 同一 Hook 的派发按序执行，dispatch 引用稳定;

## 表单怎样接入 Action？

- 写法: 函数 action 接收浏览器传入的 FormData;
- 重置: 成功后自动重置非受控字段;
- 按钮: name/value 区分提交项，非提交按钮写明类型;

```tsx
function NameForm({ saveName }) {
  const [state, submit, pending] = useActionState(
    async (previous, formData) => {
      const name = String(formData.get("name") ?? "").trim();
      if (!name) return { error: "请填写姓名" };
      await saveName(name);
      return { error: null };
    },
    { error: null },
  );
  return (
    <form action={submit}>
      <input name="name" />
      <button disabled={pending}>{pending ? "保存中" : "保存"}</button>
      {state.error && <p role="alert">{state.error}</p>}
    </form>
  );
}
```

读例: 空表单提交返回可恢复的 `error` 状态，不抛异常；异步期间按钮禁用，成功后 React 重置非受控输入框。

## useFormStatus 怎样显示 pending？

- 位置: 必须在 form 的子组件里调用，读最近的父表单;
- 返回: pending、提交的 data、method 与 action;
- 边界: 它只看表单提交，自己写的 fetch 不会让它 pending;

## 函数 action 与错误怎样处理？

- 可恢复失败: 校验失败返回结构化状态，让表单显示提示;
- 抛异常: 交给错误边界，并取消该 Hook 排队的后续动作;
- 注意: 取消排队不等于撤销服务端已完成的副作用;

## useOptimistic 是什么？

- 作用: 在异步 Action 完成前先显示预测结果;
- 回退: 结束回到真实值，失败则自动回退;
- 要求: 乐观 setter 须在 Action 或 Transition 内调用;

```mermaid
sequenceDiagram
  participant U as 用户
  participant C as 组件与 useOptimistic
  participant S as 服务端
  U->>C: 点击点赞
  C->>C: 乐观值立即变成 true，按钮显示已赞
  C->>S: await saveLike()
  alt 成功
    S-->>C: 保存成功
    C->>C: 更新真实 state 为 true
  else 失败
    S-->>C: 返回错误
    C->>C: Action 结束，回到真实值 false 并显示错误
  end
```

读图: 乐观值只是临时投影；最终界面仍由真实 state 与服务端结果决定，失败会自动回退。

## 乐观 reducer 怎样叠加操作？

- 纯函数: 用当前基础状态与 action 算临时结果;
- 避免: 不从创建回调时的旧 items 拼接;
- 落地: 成功后仍要更新真实数据，否则临时项会消失;

出处: React [useActionState](https://react.dev/reference/react/useActionState)、[useOptimistic](https://react.dev/reference/react/useOptimistic) 与 [useFormStatus](https://react.dev/reference/react-dom/hooks/useFormStatus)。
