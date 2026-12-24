---
id: 88e25ee3-bf8c-478a-8161-81f16ee3d9e4
anki: true
---

# 共享状态变复杂时，reducer 与 Context 各解决什么？

## 常见问题

- 多个事件维护同一组状态时，为什么适合用 reducer？
- Context 值一变为什么会让很多后代更新？

## 什么时候需要 reducer？

- 信号: 多个事件共同维护同一组状态规则;
- 收益: 把“发生了什么”与“状态怎么变”分开;
- 取舍: 简单独立值用 `useState` 更直接;

## reducer 必须守什么契约？

- 纯函数: 只根据旧 state 与 action 算出下一 state;
- 禁止: 发请求、生成依赖外部时机的随机 ID、改旧对象;
- 完整: 合法分支都返回状态，未知动作要明确处理;

```mermaid
flowchart LR
  E["事件：点击添加"] -->|"dispatch(action)"| R["reducer(旧 state, action)"]
  S["旧 state"] --> R
  R -->|"返回新 state"| P["Provider 更新 state Context"]
  P --> V["读取 state 的后代更新"]
  D["dispatch Context：引用稳定"] -.->|"只取 dispatch"| B["派发按钮：不订阅 state 值"]
```

读图: action 描述发生了什么，reducer 算出下一状态；消费方只订阅自己需要的 state 或 dispatch。

```js
function countReducer(count, action) {
  if (action.type === "add") return count + action.step;
  if (action.type === "reset") return 0;
  throw new Error("未知动作");
}

// reducer(3, { type: "add", step: 2 }) → 5
// reducer(5, { type: "reset" })             → 0
```

读例: 同样输入总得到同样输出，不碰网络和随机数，可以直接用输入输出表验证。

## 怎样设计 action 与初始化？

- 命名: 用 `type` 表达用户动作或业务事件;
- 载荷: 事件处理器备好数据后放进 action;
- 惰性: `useReducer(reducer, arg, init)` 只在初始化时调用 init;

## Context 传递的是什么？

- 角色: 传值机制，本身不是状态库;
- 更新: 仍由 `useState`、reducer 或其他所有者决定;
- 写法: React 19 可直接写 `<ThemeContext value={theme}>`;

## 为什么 Context 更新会传播？

- 比较: React 用 `Object.is` 比较前后 value;
- 变化: 读取该 Context 的后代会更新，`memo` 挡不住;
- 稳定: 新建对象或函数 value 会带来额外更新，可用 `useMemo` 稳住;

```jsx
function SessionProvider({ user, children }) {
  const value = useMemo(() => ({ user }), [user]);
  return <SessionContext value={value}>{children}</SessionContext>;
}

// 若写成 value={{ user }}：每次渲染都新建对象，即使 user 没变也会通知消费者
```

读例: `Object.is` 只认引用；依赖 `user` 的 `useMemo` 在 user 不变时复用同一个 value 对象。

## 怎样组合 reducer 与 Context？

- 拆分: state 与 dispatch 各建一个 Context;
- 收益: 只派发动作的组件不必订阅状态值;
- 封装: Provider、reducer 与消费 Hook 同模块;
- 澄清: 分离两个 Context 只减少状态订阅，不阻止所有父重渲染;

## 缺少 Provider 时怎么办？

- 默认值: 仅无对应 Provider 时使用的静态后备;
- 陷阱: 显式传 `undefined` 不会回退到默认值;
- 检查: 消费 Hook 检测到缺失时应明确报错;

## 什么时候拆模块？

- 领域封装: 不同业务各用独立的 reducer/context 对;
- 范围: 不必建一个包办全部状态的全局容器;
- 隔离: 每个 Provider 实例拥有自己的状态;

## createContext 与 Provider 有哪些细节？

- 创建: 组件外调用 `createContext(default)` 并导出;
- 读取: `useContext` 取最近 Provider；嵌套可覆盖子树;
- 同层: 组件读不到自己 JSX 里的内层 Provider;
- 模块: 两端须用同一 Context 对象，重复模块副本会连不上。

## reducer 调试还有什么办法？

- 记录: 写下 action 与迁移前后状态，就能复现一次状态变化;
- 验证: 直接给 reducer 传旧状态与 action 即得输出;
- 边界: reducer 只集中更新规则，不自动跨组件共享;

出处: React [用 reducer 提取状态逻辑](https://react.dev/learn/extracting-state-logic-into-a-reducer) 与 [用 reducer 和 Context 扩展应用](https://react.dev/learn/scaling-up-with-reducer-and-context)。
