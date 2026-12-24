---
id: c7c5e456-5ea5-471c-9aa6-2f4e8a1c6cd4
anki: true
---

# Catamorphism、Anamorphism 等递归模式各做什么？

## 常见问题

- Catamorphism 怎样把结构折叠成值？
- Anamorphism 怎样从种子展开结构？
- Hylomorphism 怎样连接展开与折叠？
- Paramorphism 比普通折叠多知道什么？
- Apomorphism 怎样让展开提前结束？

递归模式把“拆解结构”和“构造结构”的常见方式命名出来。五类名字看起来多，可按两个方向记忆：折叠是结构到值，展开是种子到结构；另外两个是在折叠或展开时保留更多信息或更早停下。

## 为什么给递归起这些名字？

- 来源: 范畴论的递归方案，用于统一描述递归函数;
- 用途: 读库文档、论文或类型讨论时知道对方在说什么;

日常代码用 `reduce`、递归函数和循环足够，名字不是必须使用的实现框架。

## Catamorphism 怎样把结构折叠成值？

- 方向: 逐步拆解结构，把子结果合成一个新结果;
- 例子: reduceRight 求和 [1,2,3,4,5] 得 15;
- 一般形态: 告诉它每个节点如何结合子结果，递归由它做;

也叫折叠或 fold。

```js
[1, 2, 3, 4, 5].reduceRight((acc, x) => acc + x, 0); // 15
```

从右往左依次把 5、4、3、2、1 与累加器相加，结构最终消解成一个数。

## Anamorphism 怎样从种子展开结构？

- 方向: 不断对当前种子应用生成函数，逐步构造结构;
- 停止: 生成函数返回“无结果”时停止;
- 例子: 从 5 开始每次减一，展开得 [5,4,3,2,1];

也叫展开或 unfold。

```js
const unfold = (step, seed, out = []) => {
  const next = step(seed);
  return next ? unfold(step, next[1], [...out, next[0]]) : out;
};
unfold((n) => (n <= 0 ? null : [n, n - 1]), 5); // [5, 4, 3, 2, 1]
```

种子从 5 开始每次减一，生成函数返回空值时停止。

## Hylomorphism 是什么？

- 定义: 先展开成中间结构，再用折叠把它消解掉;
- 例子: 先展开倒计时列表再求和，得到 1+2+...+n;
- 优化: 生产者与消费者配对，可能融合掉中间结构;

手写时直接循环往往更清晰，把它理解成“展开后再折叠”的组合即可。

```mermaid
flowchart TB
  S["种子 n"] -->|"Anamorphism 展开"| T["中间结构"]
  T -->|"Catamorphism 折叠"| V["结果值"]
```

读图要点：Hylomorphism 是两步的串联，优化时可能省略实际创建中间结构的开销。

## Paramorphism 比普通折叠多知道什么？

- 普通折叠: 每步只拿到当前元素和递归结果;
- Paramorphism: 归约函数还拿到剩余原始结构;

例如求列表所有非空后缀，需要知道当前元素之后的尾巴，普通求和式折叠拿不到。

设列表为 [x1,…,xn]，下标从 1 到 n；非空后缀指 [xi,…,xn]，共 n 个，包含原列表本身，不包含空列表 []。

```js
const para = (reducer, init, [head, ...tail]) =>
  head === undefined ? init : reducer(head, tail, para(reducer, init, tail));
const suffixes = para(
  (head, tail, rest) => [[head, ...tail], ...rest],
  [],
  [1, 2, 3],
);
suffixes; // [[1,2,3], [2,3], [3]]
```

归约器拿到当前 head、剩余原列表 tail 和递归结果 rest。只拼接 tail 会多出空列表，所以必须用 `[head, ...tail]` 还原从当前元素开始的后缀。

- 适用: 递归结果依赖原始子结构，而不只是汇总值;

## Apomorphism 怎样让展开提前结束？

- 对偶: 它是 Paramorphism 的对偶，展开对应折叠;
- 能力: 展开时既能生成下一步，也能直接返回完整剩余结构;

就像生成序列时到某点说“后面已有完整结果”，不再继续拆种子。

- 例子: 生成日志直到条件成立，再直接接上预置尾部;

## 五种递归模式怎样对照记忆？

| 模式 | 方向 | 额外能力 |
| --- | --- | --- |
| Catamorphism | 结构到值 | 折叠 |
| Anamorphism | 种子到结构 | 展开 |
| Hylomorphism | 展开后折叠 | 组合前两者 |
| Paramorphism | 结构到值 | 折叠时保留原始子结构 |
| Apomorphism | 种子到结构 | 展开时可直接返回剩余结构 |

- 读表: 先看方向，再看是否多了历史或可提前结束;
- 学习: 能据方向判断该查哪种模式就够，不必背编码;
