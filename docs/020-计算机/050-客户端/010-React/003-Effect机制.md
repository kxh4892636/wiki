---
id: e158c8ff-744b-4b7f-9d18-d5d1835c612b
anki: true
---

# React 的 Effect Hook 机制是什么？

## 常见问题

- 简述 React 中的 Effect Hook 机制
- 什么场景下不该用 useEffect？

## Effect 解决什么问题？

- 定位: Effect 用于与外部系统同步，不是处理派生数据的通用生命周期钩子;
- 同步对象: 连接、订阅、定时器、第三方控件等需创建销毁配对;
- 结构: setup 建立连接并返回 cleanup，cleanup 撤销影响;
- 语义: 依赖变化先清旧连接再建新连接，保持与状态一致;
- 服务端: SSR 不运行 Effect，浏览器 API 逻辑放这里;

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
| `useInsertionEffect` | DOM 提交阶段同步执行，早于 layout Effect | CSS-in-JS 库动态注入样式标签 |
| `useLayoutEffect` | DOM 提交后、浏览器绘制前同步执行 | 测量布局尺寸、同步修正位置防闪烁 |
| `useEffect` | 通常在浏览器绘制后异步执行 | 订阅、网络请求、日志与第三方同步 |

- 异步不阻塞: `useEffect` 绘制后跑，不阻塞首屏渲染;
- 同步防闪烁: `useLayoutEffect` 绘制前阻塞，读 DOM 后同步更新;
- 交互特例: 离散交互触发的 `useEffect` 可能绘制前提前冲刷;
- 最新值: `useEffectEvent` 读最新值而不加依赖，避免重连;

## 依赖数组如何工作？

- 比较规则: 依赖逐项用 `Object.is` 比较，新建对象函数即变化;
- 依赖内容: props、state 及派生值都要列入，漏写读到旧闭包;
- 省略与空数组: 省略时每次提交都 cleanup 再 setup; 空数组仅首次;
- 长度固定: 依赖长度与顺序固定，Hook 不能放条件分支;
- 防漏写: 启用 exhaustive-deps，StrictMode 会暴露遗漏清理;
- 竞态: 请求顺序不可控，旧请求可能覆盖新结果，cleanup 取消;

```jsx
useEffect(() => {
  const controller = new AbortController();
  fetchData(id, { signal: controller.signal }).then(setData).catch(() => {});
  return () => controller.abort();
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

- 配对规则: 每次 setup 后，依赖变化或卸载时调对应 cleanup;
- 首次挂载: 提交后运行初始闭包的 setup;
- 依赖更新: 先跑旧 cleanup 再跑新 setup;
- 卸载: 执行最后 setup 的 cleanup 释放资源;
- 闭包: setup 与 cleanup 捕获同一轮渲染值，无需读新 props;
- StrictMode: 开发期额外 `setup→cleanup→setup`，暴露泄漏;

## 何时不该用 Effect？

- 派生与初始化: 渲染期算派生值，初始 state 传函数，不用 Effect;
- 用户交互: 点击、提交表单等动作直接写在事件处理函数中;
- 跨组件通知: 子通知父用回调，不要 setState 后再靠 Effect;
- 链式更新: 多个 state 相互依赖优先合并或改 reducer;
- 数据获取: 生产优先框架加载器或 React Query，减少竞态;
- 判断: 只在需外部同步时用 Effect，其余放渲染或事件;
