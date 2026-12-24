---
id: 4c2338d8-399a-48dd-980f-f7e05c7471bc
anki: true
---

# Thunk 与蹦床怎样避免深递归压满调用栈？

## 常见问题

- Thunk 如何延迟一次计算？
- 蹦床怎样避免深递归压满调用栈？
- Thunk 与蹦床各自负责什么？

Thunk 是把一次计算包成零参数函数，调用时才执行；蹦床是一个循环，反复执行递归返回的 Thunk，直到得到普通值。两者配合，把“调用自己”改成“返回下一步”，让深递归不再持续占用调用栈。

## Thunk 是什么？

- 形态: 不接收参数、只包住表达式的函数;
- 延迟: 创建不求值，显式调用才执行;
- 用途: 延迟副作用、惰性计算、传递下一步操作;

```js
const thunk = () => 42 * 2;
thunk(); // 84，调用时才计算
```

## 为什么深递归会把调用栈压满？

- 直接递归: 每次调用保存返回地址和局部状态，栈逐层增长;
- 结果: 递归过深超出栈空间，JavaScript 通常抛 RangeError;
- 尾调用: 递归调用在最后一步且不再需要当前帧时，可复用栈帧;

ES2015 规范包含规范尾调用，但引擎支持不一致：[WebKit 2016 年的文章](https://webkit.org/blog/6240/ecmascript-6-proper-tail-calls-in-webkit/)说明 Safari 10 支持，而 [js_of_ocaml 6.4.1 文档](https://ocaml.org/p/js_of_ocaml/6.4.1/doc/tailcall.html)指出 V8 与 SpiderMonkey 不实现，因此不能把尾调用优化当作跨运行时保证。

## 蹦床怎样把递归变成循环？

- 改写递归: 每步不直接调用自己，而是返回下一步 Thunk;
- 蹦床循环: 返回值仍是函数就继续调用，直到得到普通值;
- 栈深度: 每次调用都在上次返回后发生，不累积栈帧;

```js
const trampoline = (fn) => (...args) => {
  let result = fn(...args);
  while (typeof result === "function") result = result();
  return result;
};
const sumBelow = (n, acc = 0) => (n === 0 ? acc : () => sumBelow(n - 1, acc + n));
trampoline(sumBelow)(1000000); // 500000500000
```

```mermaid
flowchart LR
  A["调用 fn 得到 result"] --> B{"result 是函数?"}
  B -- 是 --> C["调用 result() 取得下一步"]
  C --> B
  B -- 否 --> D["返回最终结果"]
```

读图要点：只要结果还是 Thunk 就留在循环里，栈不随着递归深度增长。

## Thunk 与蹦床各自负责什么？

| 机制 | 责任 |
| --- | --- |
| Thunk | 把下一步计算表示成可调用的值，先不执行 |
| 蹦床 | 在循环中逐个执行这些值，直到收敛为普通结果 |

- 边界: 只对返回 Thunk 的递归函数有效，不自动优化直接递归;
- 代价: 每步多创建一个函数和一次间接调用，通常更慢;
- 适用: 运行时不做尾调用优化、递归深度不可控时;

也能用显式栈模拟递归、用生成器逐步推进，或把深度限制在可控范围；能改写成循环时直接用循环更简单。
