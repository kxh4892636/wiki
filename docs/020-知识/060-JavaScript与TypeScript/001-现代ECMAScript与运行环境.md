---
id: 9d2a6132-6a26-4d12-8bb7-def48945075c
anki: true
---

# 从 ES6 到现代 ECMAScript：哪些变化改变了日常写法，怎样判断能否使用？

## 常见问题

- 简述 ES6 的新特性

读这篇先分清两件事：语言规范规定了什么，以及你实际运行的引擎和宿主实现了什么。ES6 是一次大版本扩充，此后标准按年小步迭代；会用新语法，不等于运行环境一定具备对应能力。

## ECMAScript、JavaScript 与宿主是什么关系？

ECMAScript 是规范描述的语言；JavaScript 是它在具体宿主中的实现。浏览器新增 DOM，Node.js 新增文件和进程能力，这些都不由 ECMA-262 定义。

- 规范: [ECMA-262](https://tc39.es/ecma262/) 定义语法、类型与语义。
- 实现: 引擎实现语言，浏览器和 Node.js 再提供宿主 API。
- 版本: ES6 即 ES2015，之后按年份命名；收录不等于已实现。

```mermaid
flowchart TD
  Spec["ECMA-262 规范"] --> Engine["JS 引擎实现语言"]
  Engine --> Browser["浏览器宿主：DOM、BOM"]
  Engine --> Node["Node.js 宿主：文件、进程"]
  Browser --> Target["目标运行环境"]
  Node --> Target
```

读图要点：引擎只负责规范里的语言；同一段 JS 能否读写 DOM 或文件由宿主决定，兼容判断也要查目标宿主。

## ES6 主要补了哪些能力？

| 方向 | 代表特性 | 解决的旧问题 |
| --- | --- | --- |
| 声明与函数 | `let`、`const`、箭头函数、默认与剩余参数、类 | `var` 作用域过宽，函数与类写法笨重 |
| 数据与协议 | Symbol、Map、Set、迭代协议、生成器 | 缺少唯一键、通用键集合与统一遍历入口 |
| 异步与模块 | Promise、`import`/`export` | 回调嵌套，依赖靠全局变量拼接 |
| 元编程 | Proxy、Reflect、内置 Symbol | 难拦截属性访问或自定义语言操作 |

这些能力分别改变了作用域、数据模型、异步组合和运行时扩展方式。类仍基于原型继承，Promise 仍依赖微任务调度；后文会看到这些原理并未被新语法取消。

## 新提案怎样进入标准，什么时候能在项目里用？

提案先经 TC39 分阶段评审，进入 Stage 4 才并入 ECMAScript 标准；引擎和宿主随后分别实现。因此“已标准化”和“目标环境稳定可用”是两项检查。

- 规范: 查 [TC39 流程](https://tc39.es/process-document/)，阶段 2/3 不是稳定语法。
- 实现: 查 [MDN Baseline](https://developer.mozilla.org/en-US/docs/Glossary/Baseline/Compatibility) 或目标运行时矩阵。
- 时效例: [RegExp.escape](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/escape) 在 MDN 标为 2025 年起跨最新浏览器可用。
- 边界: 实验开关只适合验证设想，不能作为稳定产品的依赖。

## 转译和 polyfill 各自补什么？

Babel 一类转译器把新语法改写成旧引擎能解析的代码；core-js 一类 polyfill 则在运行时补缺失的内置对象、方法或 API。二者解决的是不同层面的兼容问题。

- 转译: 改变语法形态，例如把可选链展开成条件判断。
- polyfill: 补缺失 API，例如提供旧引擎没有的静态方法。
- 边界: Proxy 等深层能力难以完整模拟，补丁也有成本。
- 判断: 先定目标运行时，再决定直接使用、转译或补丁。

```js
const height = 0;
// 转译前：height ?? 100
// 转译后可等价写成：height !== undefined && height !== null ? height : 100
// 但旧引擎若缺少 Array.prototype.at，语法改写不会自动补出这个方法，需要 polyfill。
```

## 哪些旧说法今天应改写？

- 过时: “ES6 是最新标准”不成立，标准已逐年迭代。
- 过时: “转译后新特性就都能用”不成立，内置 API 可能仍缺失。
- 保留: ES6 奠定现代作用域、模块、迭代与异步基础。
