---
id: db9bd9bc-6d9e-436e-9291-cb3363fe2ba3
anki: true
---

# 双向函子、逆变函子与 Profunctor 的方向怎样区分？

## 常见问题

- Bifunctor 怎样同时映射两个位置？
- Contravariant Functor 为什么反向变换输入？
- Profunctor 怎样同时改造输入与输出？
- 三种结构的方向怎样比较？

普通函子把函数作用在容器里的输出值上；当容器是消费者时，函数的作用方向会反过来。Bifunctor 映射两个协变位置，逆变函子只映射输入位置，Profunctor 则同时对输入逆变、对输出协变。

## 为什么函子会有方向？

- 协变: 生产者 `F<A>` 给出 A，有 `A -> B` 就能变成 `F<B>`;
- 逆变: 消费者 `F<A>` 要吃 A，先把 `B -> A` 喂进去，适配成 `F<B>`;

记法：看新函数插在容器哪一侧；输出位置顺着函数方向，输入位置逆着函数方向。

## Bifunctor 怎样同时映射两个位置？

- 定义: 两个独立类型参数，且两个位置都协变;
- 操作: bimap(f, g) 用 f 和 g 分别变换两个位置;
- 例子: Pair("alice", 10) 经两个映射变成 Pair("ALICE", 20);

`Either<L, R>` 的 Left 和 Right 通常都可映射，错误与成功类型可分别转换。

## Contravariant Functor 为什么反向变换输入？

- 操作: `contramap` 用 `B -> A` 的预处理函数适配 `F<A>`;
- 例子: 判断字符串够长的谓词，经取简介变成判断用户的谓词;

新谓词先对用户取简介，再把简介交给旧谓词，原判断逻辑完全复用。

```js
const Predicate = (test) => ({
  test,
  contramap: (fn) => Predicate((value) => test(fn(value))),
});
const isLong = Predicate((text) => text.length > 5);
const hasLongBio = isLong.contramap((user) => user.bio);
hasLongBio.test({ bio: "Hello World" }); // true
```

从判断字符串到判断用户，逻辑没有重写，只是用 `user => user.bio` 把输入反向喂给原谓词。

- 场景: 验证器、谓词、编码器、排序比较器;

## Profunctor 怎样同时改造输入与输出？

- 定义: `P<A, B>` 消费 A、生产 B，例如函数 `A -> B`;
- 方向: 输入位置逆变，输出位置协变;

`promap(before, after)` 一次完成两侧适配：before 预处理输入，after 后处理输出。

- 例子: 先 trim 再判断长度奇偶，适配任意原始字符串;

```js
const Profunctor = (run) => ({
  run,
  promap: (before, after) => Profunctor((value) => after(run(before(value)))),
});
const length = Profunctor((text) => text.length);
const evenTrimmed = length.promap((raw) => raw.trim(), (n) => n % 2 === 0);
evenTrimmed.run("   code   "); // true
```

## 三种结构的方向怎样比较？

| 结构 | 第一个位置 | 第二个位置 | 典型用途 |
| --- | --- | --- | --- |
| Bifunctor | 协变 | 协变 | 分别映射一对值或错误与结果 |
| Contravariant Functor | 逆变 | 无 | 适配消费者、验证器、谓词 |
| Profunctor | 逆变 | 协变 | 同时适配输入与输出的函数式抽象 |

- 选择: 改输出用 map，预处理输入用 contramap;
- 易混: Profunctor 只有第一个位置逆变，第二个仍协变;
- 边界: 接口是否提供取决于语言与库的类型系统;
