---
id: 95e89b5d-fa25-4499-90ca-d0c66cc2b3a9
anki: true
---

# this 由什么决定, 箭头函数又特殊在哪?

## 常见问题

- 简述 Javascript 中 this 的指向有哪些
- 箭头函数和普通函数的区别是什么？
- 什么情况下会出现 this 隐式丢失，如何修复？

## this 在什么时候确定?

- 时机: this 在函数被调用时确定并写入执行上下文，定义时不看;
- 依据: 只看调用表达式，即函数括号左边是什么;
- 严格模式只影响默认绑定的落点;
- 推论: 同一函数换一种调用方式，this 就会跟着变;

## 四条绑定规则分别是什么?

| 规则 | 调用形式 | this |
| --- | --- | --- |
| 默认绑定 | f() | 严格模式 undefined, 否则全局对象 |
| 隐式绑定 | obj.f() | obj |
| 显式绑定 | f.call(o) / bind | o |
| new 绑定 | new F() | 新创建的对象 |

- 优先级: new 高于显式，显式高于隐式，隐式高于默认;
- 隐式丢失: `const f = obj.f` 后裸调 `f()` 会退化为默认绑定;
- DOM 事件: 事件监听中普通函数的 this 指向绑定事件的元素;
- 箭头函数: 不参与这套规则，call、apply、bind 都改不了 this;

## 箭头函数的 this 从哪来?

- 本质: 箭头函数没有自己的 this 绑定;
- 来源: 沿词法环境找创建位置最近的 this，取得后怎么调用都不变;
- 与 bind 区别: bind 在运行时生成 this 固定的新函数;
- 箭头函数: 在定义时就捕获 this，且不能再改;
- 用途: 回调沿用外层 this，不必写 `const that = this`;
- 注意: 对象方法内的 this 是调用时的对象，内部箭头函数才能捕获它;

## 箭头函数和普通函数的区别?

| 项 | 普通函数 | 箭头函数 |
| --- | --- | --- |
| this | 调用时绑定 | 取外层, 固定不变 |
| arguments | 有自己的 | 取外层的, 没有自己的 |
| new | 可作构造函数 | 不能 new |
| prototype | 有 | 没有 |
| 常见用途 | 对象方法、构造函数 | 短回调、需要外层 this |

- 不能 new: 无 `[[Construct]]` 与 prototype 属性;
- 调用 new 会抛 TypeError;
- arguments: 没有自己的 arguments，使用外层函数的 arguments;
- 不能作生成器，不支持 yield;
- 不适合: 对象方法、构造函数、需要动态 this 或自己 arguments 的场景;

## 方法被借出去后 this 怎么丢?

- 场景: `const f = obj.method` 后裸调 `f()`，隐式绑定消失;
- 场景: 把方法直接传给 setTimeout、forEach 回调也会丢失绑定;
- 修法: `f.bind(obj)` 生成 this 固定的新函数;
- 修法: 定义处用箭头函数跟随外层 this;
- 修法: 调用处用 `obj.method.call(obj)` 或包一层箭头函数转发;
- 验证: 打印 this；严格模式裸调得 undefined，非严格可能读全局同名属性;
