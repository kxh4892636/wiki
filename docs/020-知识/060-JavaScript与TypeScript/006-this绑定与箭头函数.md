---
id: a060b996-e436-48c8-bc32-71db5960f777
anki: true
---

# this 由调用方式还是定义位置决定，箭头函数和 call、bind 差在哪？

## 常见问题

- 简述 Javascript 中 this 的指向有哪些
- 箭头函数和普通函数的区别是什么？
- 什么情况下会出现 this 隐式丢失，如何修复？

普通函数的 this 是调用时传入的接收者，常由“点号左边是谁”决定；箭头函数不创建自己的 this，而是像普通变量一样沿外层词法环境查找。两种规则不能混用理解。

## this 在什么时候确定？

- 普通函数: this 在调用时绑定，换调用方式就变。
- 箭头函数: 没有自己的 this，读取最近外层的 this。
- 严格边界: 普通函数裸调时为 undefined，否则为全局。

对象字面量里的箭头函数外层通常是模块或全局，因此拿不到对象自身。要方法的 this 跟着调用者走，就用普通方法简写。

## 四种调用形式把 this 给谁？

| 规则 | 典型形式 | this |
| --- | --- | --- |
| 默认绑定 | `f()` | 严格模式 undefined，否则全局对象 |
| 隐式绑定 | `obj.f()` | obj |
| 显式绑定 | `f.call(o)`、`f.apply(o)`、`f.bind(o)()` | 指定的 o |
| new 绑定 | `new F()` | 新创建的实例 |

优先级大致是 new、显式、隐式、默认。`call` 和 `apply` 立即调用，区别是实参逐个传还是按类数组传；`bind` 不调用，返回固定 this 并可预置参数的新函数。

```mermaid
flowchart TD
  S["函数被调用"] --> Q{"是箭头函数?"}
  Q -- "是" --> L["沿用外层词法 this"]
  Q -- "否" --> N{"用 new 调用?"}
  N -- "是" --> I["新创建的实例"]
  N -- "否" --> E{"call、apply、bind 指定了?"}
  E -- "是" --> O["指定对象"]
  E -- "否" --> M{"是 obj.f() 形式?"}
  M -- "是" --> R["obj 接收者"]
  M -- "否" --> D["严格 undefined，否则全局对象"]
```

读图要点：先判断是不是箭头函数；普通函数再按 new、显式绑定、隐式绑定的优先级找接收者，最后才落到默认绑定。

```js
function label() { return this.name; }
const obj = { name: "obj", label };
obj.label();                  // "obj"：隐式绑定
label.call({ name: "other" }); // "other"：显式绑定
```

## 箭头函数与普通函数还差在哪？

| 项 | 普通函数 | 箭头函数 |
| --- | --- | --- |
| this | 调用时绑定 | 沿用外层词法 this |
| arguments | 有自己的类数组 arguments | 没有自己的，沿外层取 |
| new | 可作构造函数（有 prototype） | 不能 new，没有 prototype |
| 其他 | 可作生成器方法 | 无 own super、new.target，不能作生成器 |

- 不可改绑定: call、apply、bind 都改不了箭头 this。
- 选型: 要动态 this、new 或 arguments 时用普通函数。
- 回调: 沿用外层 this 时用箭头，省去 bind。
- 代价: 箭头也创建函数和闭包，不是零开销。

## this 为什么会隐式丢失，怎么修？

`obj.f()` 能保留接收者，是因为引用还带着 base 对象；赋给变量、作为参数传递或经过逗号表达式后，只剩函数值，再裸调就没有隐式绑定。规范用内部 Reference Record 表达这件事实，它不是对象类型。

```js
"use strict";
const obj = { name: "obj", f() { return this.name; } };
const fn = obj.f;
fn();                  // TypeError：this 是 undefined
obj.f.bind(obj)();     // "obj"
const fixed = () => obj.f();
fixed();               // "obj"
```

- bind: 固定接收者并返回新函数，适合回调。
- 转发: 用 `() => obj.f()` 包一层，延后调用不丢接收者。
- 类方法: 构造器 bind 得共享方法；类字段箭头每实例一份。
- 借用: 通用方法可用 call 显式指定类数组接收者。
## DOM 事件监听器的 this 是什么？

用普通函数注册 DOM 事件监听器时，宿主调用监听器会把 this 绑定到当前绑定事件的目标元素，并不是默认绑定；内部普通函数不能自动沿用外层 this，常用 const that = this、bind 或箭头回调保存外层接收者。箭头函数注册监听时没有自己的 this，只沿用定义处的外层 this，不会自动变成事件元素；需要元素时用 event.currentTarget。这是宿主调用规则而非语言为 DOM 特设的新绑定类型，移出监听器作为普通回调调用时仍按普通函数规则。
