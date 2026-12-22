---
id: ea57c311-2b22-40bc-8ab9-abccbd1e37a8
anki: true
---

# ESM 与 CommonJS 在绑定、缓存、循环依赖和加载方式上有什么不同？

## 常见问题

- import/export 为什么能被静态分析？
- ESM 的导出为什么是 live binding，循环依赖时发生什么？
- CommonJS 的 require 返回的是值拷贝吗？
- import() 与静态 import 有什么区别？

模块系统解决全局污染、依赖隐式与重复加载。ESM 是语言标准，导入导出在求值前连接为只读实时绑定；CommonJS 是 Node.js 的函数式模块方案，导出的是一个对象，缓存与循环依赖的表现因此不同。

## 模块要解决什么问题，ESM 为何可静态分析？

模块系统解决全局污染、依赖隐式与重复加载。早期用全局命名空间和 IIFE 隔离，CommonJS 用 require/module.exports，AMD 面向浏览器异步加载，UMD 兼顾多种环境。

- 早期: 全局命名空间与 IIFE 易冲突，依赖顺序靠人。
- ESM: 顶层 import/export 让依赖图在解析期可确定。
- 限制: 静态 import 只能在模块顶层，路径为字符串字面量。

CommonJS 的 require 是运行期函数调用，可放在分支里，因此打包器只能保守分析。ESM 便于打包、代码分割与摇树，但未使用导出是否被删除还受求值副作用与打包器策略影响。

## ESM 的导入导出是什么绑定？

- 实时: import 是导出绑定的只读视图，会看到后续更新。
- 只读: 导入方不能给导入名重新赋值。
- 模式: ESM 自动严格，顶层 this 为 undefined，模块只求值一次。

```js
// counter.js
export let count = 0;
export function inc() { count++; }
// main.js
import { count, inc } from "./counter.js";
inc();
console.log(count); // 1：看到导出方的最新绑定，而不是导入时的 0
```

同一模块可多个命名导出、至多一个默认导出，也可用 `export ... from` 转发；命名空间对象不可扩展。对象导出后只读的是绑定，并非把对象内部也冻结。

## CommonJS 的导出是值拷贝吗？

不能一概而论：`exports` 是导出对象，属性写入会在原对象上被后来访问看见；但解构或赋值给变量只保存当时属性值。若整体替换 `module.exports`，此前拿到旧对象的引用不会跟着变。

```js
// a.js
exports.count = 0;
setTimeout(() => { exports.count = 1; }, 10);
// b.js
const a = require("./a");
setTimeout(() => console.log(a.count), 20); // 1：a 指向同一个导出对象
```

- 属性: 每次访问导出对象属性，能看到后续写入。
- 解构: 把属性赋给局部变量只保存当时的值。
- 替换: 整体替换 module.exports，旧引用不会更新。

`exports` 初始指向 module.exports；给 exports 重新赋值只改局部别名，不会导出新对象。

## 循环依赖时各自看到什么？

- CJS: 循环 require 得到已缓存的部分导出对象，字段可能未写完。
- ESM: 先连接绑定后求值，可以成环但未初始化值有风险。
- 建议: 顶层求值别互相依赖结果，把使用放进函数或重构。

CommonJS 在执行前先把模块放入缓存。ESM 深度优先后序求值，循环中读取尚未初始化的 let/const 会触发暂时性死区错误，而函数声明通常更早可调用。

## ESM 的加载分哪几个阶段？

- 构建: 解析并加载依赖图，同一模块只加载一次。
- 实例化: 连接各模块绑定，导入拿到实时绑定而非拷贝。
- 求值: 按依赖后序执行各模块体，导出随后续赋值更新。

```mermaid
flowchart LR
  A["构建：加载依赖图"] --> B["实例化：连接实时绑定"]
  B --> C["求值：按依赖后序执行模块体"]
```

读图要点：ESM 先找出全部依赖并连好绑定，再执行模块；所以循环依赖能先建立引用，但读取尚未初始化的值仍可能报错。

浏览器获取模块是异步的，模块脚本默认像 defer 一样延后执行；含顶层 await 的模块会延迟相关模块求值。

## 静态 import 与动态 import 如何选？

- 静态: 依赖在加载时确定，入口清晰，适合首屏必需模块。
- 动态: import() 返回 Promise，可按条件或用户操作按需加载。
- 边界: 普通脚本也能动态导入，取默认导出读 .default。

动态导入的解决值是模块命名空间对象，打包器可据此拆包；它不要求当前文件是 ESM，可在传统脚本与 CommonJS 中使用。Node.js 文档还说明，现代 `require()` 可加载满足条件的同步 ESM 并返回命名空间对象，ESM 导入 CommonJS 默认得到 module.exports，互操作细则按目标版本确认。
