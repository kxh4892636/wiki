---
id: 3cb0a460-1e6b-4fe2-bb1b-66fdea40d593
anki: true
---

# React 组件和 JSX 如何描述界面？

## 常见问题

- 为什么组件要定义在模块顶层？
- props、children 与条件渲染该怎么用？
- TypeScript 怎样约束组件的输入？

组件把输入数据映射为界面描述；JSX 只是写法，React 负责调用组件并更新页面。只读 props、单向数据流与 key 列表等思想在 Vue 也适用，但 JSX 写法与部分 Hook 规则不照搬；响应式与编译差异见 [Vue 3 响应式与编译优化](028-Vue3响应式与编译优化.md)。

## 组件是什么？

- 是什么: 接收 props、返回界面描述的函数;
- 职责: 只计算这一次渲染该显示什么;
- 边界: 组件不是模板字符串，也不是 DOM 节点;

```mermaid
flowchart TD
  P["父组件：数据与界面"] -->|"props 向下"| C["函数组件：纯计算"]
  C -->|"返回 JSX"| E["React 元素描述"]
  E -->|"协调后提交差异"| D["真实 DOM"]
```

读图: 组件只把输入算成描述，真正修改 DOM 的是 React 的协调与提交。

## JSX 如何描述界面？

- 本质: 在 JS 中书写标记的语法扩展，由工具编译;
- 规则: 标签要闭合，属性名多用 camelCase;
- 例外: `aria-*`、`data-*` 保持连字符写法;

## 花括号里能放什么？

- 表达式: 可放变量、调用、运算与三元表达式;
- 语句: `if`、`for` 不能直接放进花括号;
- 忽略: 布尔值、`null`、`undefined` 不显示;
- 陷阱: `0 && 元素` 会显示数字 0；普通对象也不能直接渲染;

## props 与 children 怎样配合？

- 输入: props 是父级传入的只读数据;
- 默认值: 只对缺省或 `undefined` 生效，`null` 不触发;
- children: 标签间内容成为 `children`，适合外壳组合;
- 展开: `{...props}` 可透传，关键依赖宜显式列出;

```jsx
function Badge({ label = "未命名", children }) {
  return <button title={label}>{children}</button>;
}

// <Badge>保存</Badge>             → label 取默认 "未命名"
// <Badge label={null}>保存</Badge> → label 为 null，不采用默认值
```

读例: 默认值只补未传或 `undefined` 的 prop；标签之间的内容成为 `children`。

## 条件和列表怎样渲染？

- 分支: 用 `if`、三元或变量表达，避免复制整棵树;
- 列表: 先 `filter` 再 `map`，每项要有 `key`;
- 身份: key 宜取数据 ID，不要用渲染时随机数;

## 组件为什么放在顶层？

- 原因: 函数体内定义组件，每次渲染都会产生新类型;
- 后果: React 视为不同组件，旧节点与状态会被重置;
- 做法: 把可复用子组件提到模块顶层;

## TypeScript 怎样约束输入？

- props: 用对象类型或 `interface` 写清字段;
- children: 用 `ReactNode` 表示可渲染内容;
- 事件: 独立处理函数可用 `ChangeEvent<HTMLInputElement>`;
- 边界: 类型只查编译期，不校验运行时网络数据;

版本与出处: 组件纯度、props 规则见 React [保持组件纯粹](https://react.dev/learn/keeping-components-pure)，类型写法见 [TypeScript 指南](https://react.dev/learn/typescript)。
