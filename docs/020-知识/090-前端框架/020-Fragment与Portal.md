---
id: 9be39a4c-f351-4a9d-8fc3-adc36ea59c3a
anki: true
---

# 怎样分组节点、渲染到别处而不破坏 React 树？

## 常见问题

- 怎样分组元素又不增加 DOM 包裹层？
- Portal 为什么仍在 React 树里？

## Fragment 是什么？

- 作用: 把多个 JSX 节点分组，不增加 DOM 包裹层;
- 写法: 简写 `<>...</>` 不需导入，但不能收 key 或 ref;
- key: 列表多节点用带 key 的显式 Fragment;

```jsx
import { Fragment } from "react";

function Terms({ items }) {
  return (
    <dl>
      {items.map((item) => (
        <Fragment key={item.id}>
          <dt>{item.term}</dt>
          <dd>{item.definition}</dd>
        </Fragment>
      ))}
    </dl>
  );
}
```

读例: 每个词条渲染成相邻的 `dt` 与 `dd`，中间没有额外包裹元素；显式 `Fragment` 让一组节点共享同一个 key 身份。

## 改分组会重置 state 吗？

- 单层: 在 Fragment 与单子节点间切换可保留状态;
- 例外: 多层 Fragment 展开或结构变化可能重置;
- 建议: 保持稳定树结构，别依赖偶然兼容;

## Fragment ref 能做什么？

- 版本: React 19.3 起稳定，见 [19.3](https://react.dev/blog/2026/09/09/react-19-3);
- 接口: 拿到 FragmentInstance，对一组节点操作;
- 限制: 不是单节点，空组别当节点测量;

## FragmentInstance 有哪些组操作？

- 焦点: focus、focusLast、blur 按深度优先移动;
- 事件与观察: 管理首层事件，可接入观察器;
- 测量: 获取位置或滚动到节点，用完要对称清理;

## Portal 是什么？

- API: createPortal 把内容挂到其他 DOM 容器;
- 场景: 弹窗、提示层跳出父容器裁剪或层叠上下文;
- 关系: Context 与事件仍按 React 树传播;

```mermaid
flowchart TD
  subgraph RT["React 组件树"]
    App["App"] --> Panel["Panel"]
    Panel --> Modal["Modal（Portal）"]
  end
  subgraph DT["真实 DOM"]
    Root["#root"] --> PageDom["Page 的 DOM"]
    Body["document.body"] --> DialogDom["弹窗 DOM"]
  end
  Modal -.->|"createPortal 挂到 body"| DialogDom
  Modal -.->|"点击仍沿 App 祖先冒泡"| App
```

读图: Portal 只改变 DOM 挂载位置；Modal 逻辑上仍是 Panel 的子组件，所以 Context 与事件照常沿 React 树传播。

## Portal 有哪些边界？

- 事件: Portal 内点击仍可能触发 React 祖先处理器;
- 重建: 更换目标 domNode 会重建内容;
- 责任: 焦点、键盘与无障碍语义仍由业务自理;

出处: React [Fragment](https://react.dev/reference/react/Fragment) 与 [createPortal](https://react.dev/reference/react-dom/createPortal)。
