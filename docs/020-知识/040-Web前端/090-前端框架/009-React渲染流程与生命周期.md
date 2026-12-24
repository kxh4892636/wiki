---
id: 0bfc3774-41bf-4d35-a641-b0549a087b20
anki: true
---

# React 的生命周期与渲染流程是怎样的？

## 常见问题

- 简述 React 的生命周期
- 简述 React 的渲染流程

想继续看性能优化，可延伸阅读 [渲染性能与 React Compiler](015-渲染性能与ReactCompiler.md)。

## 组件的一生有哪几个阶段？

- 挂载: 首次出现，计算界面并建立节点与副作用;
- 更新: state、props 或 Context 变化触发重算;
- 卸载: 离开渲染树，清理订阅、定时器等资源;

## 渲染阶段做什么？

- 职责: 调用组件，算出下一次界面并比较差异;
- 特点: 纯计算，可暂停、放弃或重做;
- 禁止: 读写外部系统或修改已共享数据;

## 提交阶段做什么？

- 职责: 把必要变更写入 DOM，并设置 ref;
- 顺序: DOM 提交后运行布局 Effect，再由浏览器绘制;
- 特点: 必须一次完成，不能留下半提交页面;

```mermaid
flowchart TD
  T["触发：挂载或状态更新"] --> R["渲染：调用组件，纯计算可重做"]
  R --> C["提交：写 DOM、设置 ref"]
  C --> L["布局 Effect：绘制前同步"]
  L --> P["浏览器绘制"]
  P --> E["useEffect：通常绘制后"]
  T -.->|"更紧急的输入可打断低优先级渲染"| R
```

读图: 渲染可以重做，提交必须一次完成；Effect 在提交之后运行，但普通 Effect 不总在绘制后。

## Fiber 怎样让更新让路？

- 是什么: React 的可中断协调架构;
- 收益: 紧急输入可打断不紧急的渲染，让它稍后重做;
- 代价: 低优先级渲染可能重复执行，提交会稍晚;

## 重渲染会重建 DOM 吗？

- 澄清: 函数重新执行只是重新计算界面;
- 复用: 同类型、同位置且 key 相同的节点保留 DOM 与状态;
- 重建: 类型或 key 变化会卸载旧树并建立新树;
- 观察: 父级重渲染后输入框草稿仍在，说明节点没重建;

```jsx
function Draft() {
  const [status, setStatus] = useState("编辑中");
  return (
    <section>
      <button onClick={() => setStatus("已保存")}>{status}</button>
      <input defaultValue="" aria-label="草稿" />
    </section>
  );
}
```

读例: 输入 `abc` 后点按钮触发重渲染，按钮文字变为“已保存”；输入框仍是同一 DOM 节点，草稿保留。

## 渲染树、DOM 树与模块树有何区别？

- 渲染树: 表示一次渲染中组件的父子关系，不等同浏览器 DOM 树;
- 动态性: 条件渲染会改变分支，同一应用在不同状态下可有不同渲染树;
- 组合: 接收 children 的容器不一定导入或创建该内容，不能凭 import 推断渲染父子;
- 模块树: import 依赖图决定哪些模块进入 bundle 并影响加载成本，也不等于渲染树;

```text
渲染树：Page → Card → 调用方传入的 children
模块树：Page.js 导入 Card.js；Card.js 不一定导入 children 的模块
```

读图: 渲染归属看本次组件树，代码为何加载看模块导入图；组合把内容生产留在调用方。

## Effect 在生命周期里做什么？

- setup: 提交后建立订阅、连接或定时器;
- cleanup: 依赖变化或卸载时撤销上一次同步;
- 重跑: 依赖变化先清旧再建新，卸载时清最后一次;

## 服务端渲染有何不同？

- 服务端: 只计算 HTML，不运行 Effect，也没有 DOM;
- 客户端: 水合后绑定事件并运行 Effect;
- 注意: 时间、随机数与浏览器分支留到水合后;

```text
服务端：渲染函数 → 输出 HTML（不运行 Effect）
浏览器：解析 HTML 可见 → 下载并执行客户端脚本 → hydrateRoot 接管 HTML、绑定事件并建立初始状态 → 运行 Effect
```

读例: 服务端只算静态结果，交互与外部同步从客户端水合后开始。

## 类组件生命周期还要背吗？

- 现状: 新代码以函数组件和 Hook 为主;
- 兼容: 旧类组件的挂载、更新、卸载方法仍用于维护旧项目;
- 建议: 不背废弃方法清单，按同步原因使用 Effect;

出处: 阶段划分见 React [渲染与提交](https://react.dev/learn/render-and-commit)，Effect 见 [useEffect 参考](https://react.dev/reference/react/useEffect)，树的关系见 [把 UI 看作树](https://react.dev/learn/understanding-your-ui-as-a-tree)。
