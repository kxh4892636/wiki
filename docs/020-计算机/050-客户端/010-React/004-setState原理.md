---
id: 0aff35d5-b885-4763-ad26-24a0b2983628
anki: true
---

# React 的 setState 原理是什么？

## 常见问题

- 简述 React setstate 原理

## 概念索引

- setter: `useState` 返回的更新函数（类组件对应 `this.setState`）;
- 状态快照: 单次渲染周期内组件读取到的 state 值固定不变;
- 更新队列: 挂在 Fiber Hook 节点上的环形链表，按入队顺序重放计算新 state;
- 自动批处理: React 18+ 将同一次回调或异步任务中的多次更新合并为一次渲染;
- 不可变与 bailout: React 用 `Object.is` 比较新旧 state，引用相同则跳过重渲染;

## setter 如何请求更新？

面试题中的 `setState` 泛指 React 状态更新机制；函数组件通过 `useState` 返回的 setter 触发更新。

| 步骤 | 内部行为 |
| --- | --- |
| 1. 入队 | 调用 setter 创建 update 对象，挂入对应 Fiber 节点的环形更新队列 |
| 2. 调度 | 为更新打上优先级标记（Lane），向调度器申请一次重新渲染 |
| 3. 计算 | 下次渲染进入该组件时，按入队顺序重放队列算出最新 state |
| 4. 提交 | 对比新旧虚拟树差异后写入 DOM，并交给浏览器绘制 |

```jsx
const [count, setCount] = useState(0);

setCount(count + 1);
setCount((n) => n + 1);
```

- 相同值跳过: React 用 `Object.is(prev, next)` 对比，若值未变则直接 bailout 跳过重渲染;
- 不可变更新: 直接原地修改对象或数组会导致引用不变，React 检测不到变化而不更新 UI;

## 更新队列如何计算？

| 队列项 | 输入 | 输出 |
| --- | --- | --- |
| 替换为 5 | 0 | 5 |
| `n => n + 1` | 5 | 6 |
| 替换为 42 | 6 | 42 |

```jsx
setCount(5);
setCount((n) => n + 1);
setCount(42); // 队列重放结果: 0 → 5 → 6 → 42
```

- 直接值项: 忽略队列前值，直接将当前计算结果替换为传入的新值;
- 函数式更新: 接收队列前一项的产出作为参数，返回下一个状态值;
- 纯函数约束: 更新函数必须保持纯洁（不发请求、不改外部状态），开发期 StrictMode 会调用两次校验;

## 为什么连续加一只加一次？

```jsx
// 错误: 三次都读取当前渲染快照 count = 0
setCount(count + 1);
setCount(count + 1);
setCount(count + 1);

// 正确: 更新函数基于队列前值累加
setCount((n) => n + 1);
setCount((n) => n + 1);
setCount((n) => n + 1);
```

| 写法 | 最终结果 | 原因 |
| --- | --- | --- |
| `setCount(count + 1)` × 3 | 1 | 调用后快照不变，三次入队的都是“替换为 1” |
| `setCount(n => n + 1)` × 3 | 3 | 队列依次基于前一次计算结果加 1 |

- 快照语义: 调用 setter 不会原地改写当前作用域里的 `count`，新值只在下一次渲染快照生效;

## 批处理如何影响渲染？

- 事件边界: 一次事件处理函数执行期间（如一次 `onClick` 回调）的多次 setter 调用会合并为一次渲染;
- 自动批处理: React 18 起，`Promise`、`setTimeout`、原生事件监听中的多次更新同样自动批处理（17 及以前仅合成事件内批处理）;
- 独立事件: 两次独立点击属于两次事件回调，会分别触发两次渲染;
- 同步退出: 若极少数场景需要立刻同步刷新 DOM，可用 `flushSync` 强制退出批处理;
