---
id: 35e915aa-0f53-44fd-b96f-75bf13ba8de3
anki: true
---

# Shadow DOM 如何隔离样式、事件，又留出定制口？

## 常见问题

- Shadow DOM 的封装边界在哪里？
- 外部怎样给 Shadow DOM 内部元素加样式？

## Shadow DOM 是什么？

- 作用: 给组件一棵独立 DOM 子树，隔离查询、id 与样式;
- 创建: attachShadow 返回影子根;
- 限制: 每个宿主只能有一个影子根，宿主限于自定义元素或少数标签;

## open 与 closed 差在哪？

- open: elem.shadowRoot 可以访问影子根;
- closed: shadowRoot 为 null，只保留返回值;
- 边界: 两者都不是安全沙箱，只是封装 API;

## light DOM 与 shadow DOM 谁显示？

- 规则: 两者同时存在时渲染影子树，普通子节点默认不显示;
- 组合: 用 slot 把 light DOM 内容投影进影子树;
- 查询: 文档选择器看不到影子内部，要内部查;

## 文档样式与影子样式谁优先？

- 隔离: 文档规则不进入影子树，局部样式主要只作用内部;
- :host: 在影子树内给宿主默认样式，外部文档样式通常优先;
- !important: 带标记的局部规则可胜过外部普通规则;

## 插槽内容怎样被样式命中？

- 归属: 被插槽节点仍在 light DOM，主要用文档样式;
- 组件侧: slot 设可继承属性，或用 ::slotted 命中;
- 限制: ::slotted 只匹配被投影元素自身;

## 外部怎样定制内部样式？

- 不可直接: 文档选择器无法直接命中影子树内部元素;
- 自定义属性: CSS 自定义属性可穿透边界，用 var 留钩子;
- 契约: 这些变量是公开样式 API，应文档化并保持命名稳定;

```css
/* 影子树内部：留出可继承的样式钩子 */
.card { color: var(--card-fg, black); }

/* 外部文档：在宿主上设置变量即可穿透 */
user-card { --card-fg: green; }
```

读例: 文档选择器无法直接选中影子内部的 `.card`，但自定义属性会沿继承进入影子树，成为公开的样式 API。

## 事件为什么被重定向？

- 目的: 外部脚本不该依赖组件内部哪个节点被点击;
- 重定向: 外部捕获时 target 变成宿主元素;
- 内部视角: 影子树内处理器仍看到真实目标;

```mermaid
sequenceDiagram
  participant B as 影子内 button
  participant H as 宿主 user-card
  participant O as 外部 document
  Note over B: 影子内部处理器看到的 target 仍是 button
  B->>H: click 冒泡出影子根，composed 为 true
  H->>O: 外部看到的 target 被重定向为 user-card
  Note over O: open 模式下 composedPath 仍能列出内部完整路径
```

读图: 事件确实从内部节点发出，但外部只能把来源归到宿主；被插槽节点例外，它本来就在 Light DOM。

## 什么情况下不发生重定向？

- 例外: 被插槽元素内外 target 都是它本身;
- composedPath(): 返回含影子内部节点的完整路径;
- closed: 路径从宿主开始，隐藏内部节点;

## composed 标志决定什么？

- 穿透: 事件 composed 为 true 才穿过边界;
- 内置: click、input、键盘与指针事件等通常可穿透;
- 局部事件: mouseenter、slotchange 等不穿透;

## 自定义事件怎样跨界与限域？

- 跨界: CustomEvent 同时设 bubbles、composed;
- 限域: composed 为 false 时事件在影子根止步，宿主与外层收不到;
- 嵌套: composed 事件可穿过所有上层影子边界;

出处: MDN [Shadow DOM](https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_shadow_DOM)、[CSS scoping](https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_shadow_DOM#style_and_css)、[Event.composed](https://developer.mozilla.org/en-US/docs/Web/API/Event/composed) 与 WHATWG [Shadow trees](https://dom.spec.whatwg.org/#shadow-trees)。
