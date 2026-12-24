---
id: 95e89b5d-fa25-4499-90ca-d0c66cc2b3a9
anki: true
---

# this 由什么决定, 箭头函数又特殊在哪?

## 常见问题

- 简述 Javascript 中 this 的指向有哪些
- 箭头函数和普通函数的区别是什么？
- 什么情况下会出现 this 隐式丢失，如何修复？

## 知识点清单

- 绑定时机：this 在调用时确定，取决于调用方式;
- 四条规则：默认、隐式、显式、new，优先级递增;
- 箭头函数：没有自己的 this，沿用外层词法 this;
- 隐式丢失：方法被单独调用时，接收者会消失;
- 函数选型：普通函数重动态 this，箭头重沿用外层;

## this 在什么时候确定？

- 是什么: this 是函数调用时关联的接收者;
- 普通函数: 调用时才定，定义时不知道;
- 看调用处: 同一函数换调用方式，this 就变;
- 严格模式: 裸调时 this 为 undefined，非严格为全局对象;

## 四条绑定规则是什么？

| 规则 | 调用形式 | this 指向 |
| --- | --- | --- |
| 默认绑定 | `f()` | 严格为 undefined，否则为全局对象 |
| 隐式绑定 | `obj.f()` | 调用它的对象 obj |
| 显式绑定 | `call`、`apply`、`bind` | 指定的对象 o |
| new 绑定 | `new F()` | 新创建的实例对象 |

- 显式: call、apply 立即调用，bind 返回绑定函数;
- 优先级: new 高于显式，显式高于隐式，隐式高于默认;
- DOM 事件: 普通监听函数的 this 是监听元素;

## 箭头函数的 this 有什么不同？

- 是什么: 没有自己的 this，创建时取外层 this;
- 稳定性: 调用方式与 call、apply、bind 都改不了;
- 为什么用: 回调沿用外层 this，省去 bind 或 that;
- 什么时候用: 只需沿用外层时用；对象方法与构造函数别用;

```js
function outer() {
  const arrow = () => this.label;
  return arrow.call({ label: 'other' }); // call 改不了箭头函数的 this
}
outer.call({ label: 'outer' }); // "outer"
```

## 箭头函数与普通函数还有什么区别？

| 项 | 普通函数 | 箭头函数 |
| --- | --- | --- |
| this | 调用时按规则绑定 | 沿用外层 this，固定不变 |
| arguments | 有自己的 arguments，按索引保存实参的对象 | 没有自己的，沿外层取 |
| new 与 prototype | 可作构造函数，有 prototype | 不能 new、没有 prototype，new 会抛 TypeError |

- prototype: 构造函数上的对象，实例可共享其上的方法;
- 选型: 需要 new、arguments 或动态 this 用普通函数;

## 什么情况下会出现 this 隐式丢失，怎么修复？

- 场景: 方法赋给变量后裸调，或直接传给定时器、forEach;
- 后果: 调用时括号左边不再有对象，隐式绑定消失;
- bind 修复: `obj.f.bind(obj)` 生成固定 this 的函数;
- 箭头修复: 定义处用箭头函数，或用 `() => obj.f()` 转发;
- 什么时候用: 方法依赖 this 且会被延后调用时固定;

```js
'use strict';
const obj = { label: 'obj', f() { return this.label; } };
obj.f();           // "obj"
const fn = obj.f;
fn();              // TypeError：裸调时 this 为 undefined
obj.f.bind(obj)(); // "obj"
```
