---
id: 0fb0c341-b01c-4245-bd26-d9dda4609a70
anki: true
---

# Foldable、Traversable 与 Promise 的遍历有什么区别？

## 常见问题

- Foldable 怎样把多个元素归约成一个值？
- Traversable 怎样把内外两层结构翻转？
- sequence 与 traverse 有什么关系？
- Foldable、Functor 与 Traversable 怎样分工？

Foldable 负责把一堆值汇总成一个结果，Traversable 则保留外形并把“每个元素都带效果”的结构翻转成“一个带整组结果的效果”。放到 JavaScript 里，`Promise.all` 很像后者，但 Promise 一旦创建就开始执行，这个差别很容易被忽略。

## Foldable 怎样归约多个元素？

- 是什么: 提供 reduce 类操作，把元素依次合成汇总值;

结果只保留汇总值，不再保留原集合的形状。

- 例子: 用 reduce 对 [1,2,3] 求和得到 6;
- 边界: 非交换运算的归约顺序影响结果，空集合需单位元;

## Traversable 怎样翻转内外两层结构？

需同时具备 Foldable 与 Functor 能力，即能遍历又保持外形映射。

- sequence: 把 `F<G<A>>` 变成 `G<F<A>>`，翻转效果层;
- 例子: [Some(1), None()] 经 sequence 得到 None();
- 保留: 原集合顺序和长度保留在结果中，失败按外层语义汇总;

## sequence 和 traverse 有什么关系？

- sequence: 输入已是容器里的上下文值，只翻转结构;
- traverse: 先用函数把元素变成上下文值，再翻转;
- 关系: traverse(fn, xs) = sequence(xs.map(fn));

例如读取一组用户 ID，每个查询返回 Option 或 Either，traverse 汇总全部成功或失败结果。

```js
const Some = (value) => ({ value, isSome: true, chain: (fn) => fn(value), map: (fn) => Some(fn(value)) });
const None = () => ({ isSome: false, chain: () => None(), map: () => None() });
const traverseOption = (xs, fn) =>
  xs.reduce((acc, x) => acc.chain((values) => fn(x).map((v) => [...values, v])), Some([]));
traverseOption([1, 2, 3], (n) => Some(n * 2)).value; // [2, 4, 6]
traverseOption([1, -1, 3], (n) => (n > 0 ? Some(n * 2) : None())).isSome; // false
```

全成功时得到装着整组结果的 Some；遇到第一个失败输入时整体变成 None，后续元素不再被处理。

## 用 Promise 看 traverse 要注意什么？

```js
const promiseSequence = (promises) =>
  promises.reduce(
    (acc, p) => acc.then((values) => p.then((value) => [...values, value])),
    Promise.resolve([]),
  );
promiseSequence([Promise.resolve(1), Promise.resolve(2)]).then(console.log); // [1, 2]
```

- 启动即执行: Promise 创建时工作已开始，收集只是等结果;
- [Promise.all](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/all): 全部成功时按输入顺序返回结果;
- 失败: Promise.all 遇第一个拒绝就整体拒绝，其他不会自动取消;
- 不是惰性: 把 Promise 放进数组不会推迟执行;

## 三种能力怎样分工？

| 能力 | 关注点 | 对原结构的影响 |
| --- | --- | --- |
| Functor | 保持外形，变换内部值 | 外形不变 |
| Foldable | 消解外形，汇总成一个结果 | 外形被丢弃 |
| Traversable | 保持外形，同时把效果移到外层 | 外形保留在结果里 |

- 选择: 只要汇总用 Foldable，要保留整组结果用 Traversable;

需要每个结果状态时用 [Promise.allSettled](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/allSettled)，它等全部落定并报告每项。sequence 遇失败是短路还是收集多个错误，取决于外层应用上下文。

- 结论: 把它当成批量处理带上下文值的抽象，比背名字更有用;
