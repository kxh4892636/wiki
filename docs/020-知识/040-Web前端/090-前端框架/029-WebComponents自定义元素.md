---
id: fb042ee4-152a-4ea2-9b90-25725515174e
anki: true
---

# Web Components 的自定义元素是什么，生命周期怎样工作？

## 常见问题

- 自定义元素的生命周期回调何时触发？
- 为什么渲染要放在 connectedCallback 而不是 constructor？

## Web Components 由哪些规范组成？

- 自定义元素: 定义新的 HTML 标签与生命周期;
- Shadow DOM: 封装内部 DOM、样式与事件;
- 现状: 自定义元素可独立用，其余能力按需组合;

## 自定义元素名字有什么规则？

- 命名: 标签名必须含连字符，避免与内置标签重名;
- 自主元素: 继承 HTMLElement 定义全新标签;
- 内置扩展: 继承原生元素类，用 is 属性声明;

## 怎样注册自定义元素？

- 定义: 写一个继承 HTMLElement 的类;
- 注册: 用 customElements.define 绑定标签名;
- 创建: HTML 写标签或 createElement 都得到实例;

```js
class MyElement extends HTMLElement {}
customElements.define("my-element", MyElement);
```

## 生命周期回调何时触发？

- constructor: 实例创建时，属性尚未赋值，别急渲染;
- connectedCallback: 插入文档时触发，可反复增删;
- disconnectedCallback: 移出文档时清理订阅与资源;
- 属性回调: 仅被 observedAttributes 观察的属性变化时触发;

```mermaid
flowchart TD
  N["constructor：实例创建"] --> D["未连接：可离线准备 DOM"]
  D -->|"插入文档"| C["connectedCallback：渲染、订阅"]
  C -->|"移出文档"| X["disconnectedCallback：清理"]
  X -->|"再次插入"| C
  C -->|"被观察的属性变化"| A["attributeChangedCallback：按新属性更新"]
```

读图: 连接与断开可以反复发生，建立与清理必须对称；constructor 只做一次实例初始化。

## 元素升级是什么意思？

- 未定义: define 前的同名标签只是未知元素;
- 升级: define 时为既有元素创建实例并走回调;
- 等待: whenDefined 返回就绪 Promise，可用 :defined 选中;

```js
const before = document.querySelector("my-element"); // 定义前：普通未知元素
customElements.define("my-element", MyElement);
const after = document.querySelector("my-element"); // 升级后：MyElement 实例
// 已存在的同名标签原地升级并触发 connectedCallback，不需要重新写一遍 HTML
```

读例: 先有 HTML 后有脚本时，元素不是被忽略，而是等 `define` 到达后升级；因此渲染逻辑要能处理属性已存在但子树尚未解析的状态。

## 为什么在 connectedCallback 再渲染？

- 时机: constructor 阶段属性可能还没赋值;
- 离线构建: 可先建好 DOM，插入文档时才渲染;
- 含义: 进入文档才触发，不是挂到游离节点;

## 解析顺序怎样影响读取子节点？

- 现象: 父元素先连接，子节点可能还没解析;
- 首选: 通过属性传参，属性创建时就可用;
- 延迟: 定时器或内层事件，注意嵌套初始化顺序;

## 扩展内置元素要怎么写？

- 继承: 改为继承 HTMLButtonElement 等原生类;
- 注册: define 第三参数写 `{ extends: "button" }`;
- 使用: 原生标签加 is 属性，保留语义与无障碍;
- 兼容: Safari 不支持 customized built-in elements 且无支持计划；跨浏览器优先用自主元素或包装原生控件;

```js
class HelloButton extends HTMLButtonElement {}
customElements.define("hello-button", HelloButton, { extends: "button" });
```

出处: WHATWG HTML [自定义元素](https://html.spec.whatwg.org/multipage/custom-elements.html) 与 MDN [Using custom elements](https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_custom_elements)。
