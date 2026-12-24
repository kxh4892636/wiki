---
id: 6282774d-064c-462b-a8ed-f948bd4c3f8c
anki: true
---

# React 的 Effect 用来做什么，什么时候不该用？

## 常见问题

- 简述 React 中的 Effect Hook 机制
- 什么场景下不该用 useEffect？

## Effect 是什么、干什么的？

- 角色: 让组件与外部系统保持同步的 Hook;
- 场景: 连接、订阅、定时器、第三方控件;
- 边界: 不负责由具体交互单独触发的动作;

## setup 与 cleanup 怎样配对？

- setup: 建立本次同步，并返回撤销它的清理函数;
- 依赖变化: 先用旧闭包 cleanup，再用新闭包 setup;
- 卸载: 执行最后一次 cleanup;
- 严格模式: 开发期额外跑 setup→cleanup→setup 来暴露泄漏;

```mermaid
flowchart TD
  M["首次提交：roomId = A"] --> S1["setup：连接 A"]
  S1 -->|"roomId 变为 B"| C1["cleanup：断开 A"]
  C1 --> S2["setup：连接 B"]
  S2 -->|"组件卸载"| C2["cleanup：断开 B"]
```

读图: 每次 setup 都配一次 cleanup；依赖变化先清旧再建新，卸载清最后一次，开发期还会多一轮检查循环。

## 依赖数组怎么写才准确？

- 内容: 列出 Effect 读取的响应式 props、state 与函数;
- 比较: 长度固定，逐项用 `Object.is` 比较;
- 省略: 不写数组，表示每次提交后都重新同步;
- 空数组: 表示没有响应式依赖，不等于永不被清理重建;

## 哪些场景不该用 Effect？

- 派生值: 能从 props 或 state 算出的值，直接在渲染时算;
- 事件响应: 点击、提交后的动作放在事件处理器;
- 初始化: 昂贵纯对象用惰性初始化，不放进 Effect;
- 链式更新: 子通知父用回调，相关状态尽量一起计算;

## 获取数据时有什么竞态？

- 问题: 旧请求可能比新请求晚到，覆盖新结果;
- 清理: cleanup 标记旧同步失效，过期响应不再写状态;
- 边界: 标记失效不等于取消请求，缓存与去重交给数据层;

```tsx
useEffect(() => {
  let ignore = false;
  loadTodo(id).then((result) => {
    if (!ignore) setTodo(result);
  });
  return () => { ignore = true; };
}, [id]);
```

## 对象或函数依赖为什么总变？

- 静态: 与 props、state 无关的函数可移到组件外;
- 动态: 依赖参数的对象在 Effect 内创建，只依赖原始值;
- 禁止: 不要靠抑制依赖检查来伪造稳定引用;

## 哪些外部操作不能放 Effect？

- 不可撤销: 下单、付款、发消息属于具体交互，应放事件;
- 原因: 提交后重渲染或开发检查可能让 Effect 重来;
- 自检: 假设 Effect 多执行一次，业务结果是否仍只生效一次;

版本与出处: React [useEffect 参考](https://react.dev/reference/react/useEffect) 与 [与 Effect 同步](https://react.dev/learn/synchronizing-with-effects)。
