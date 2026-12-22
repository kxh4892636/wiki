---
id: c03f01ff-d6d4-480e-8f05-258013a9d022
anki: true
---

# Lens、Prism、Iso 和 Traversal 这几种光学结构怎样取舍？

## 常见问题

- Lens 怎样聚焦必定存在的一个值？
- Prism 怎样聚焦可能不存在的分支？
- Iso 怎样表达无损双向转换？
- Traversal 怎样同时聚焦多个值？
- 四种光学结构的焦点数量怎样比较？

光学结构把“怎样读取或不可变地修改深层数据”封装成可组合的值。区别主要在焦点数量和数据形状：Lens 聚焦恰好一个必有字段，Prism 聚焦和类型中可能命中的分支，Iso 表达无损互转，Traversal 聚焦零个到多个。

## 为什么需要光学结构？

- 痛点: 手写嵌套拷贝改深层字段，冗长且易漏层;

做法是把 getter 和不可变 setter 配对封装，再像函数组合一样把聚焦点串起来。

- 收益: 修改逻辑与数据形状解耦，组合可复用;
- 代价: 概念有学习成本，一两层更新直接展开更直白;

## Lens 怎样聚焦必定存在的一个值？

- 形状: 必有字段的积类型，焦点恰好一个;
- 操作: view 读取，set 替换并返回新外层，over 用函数变换;
- 例子: nameLens 读取 name，设置时返回展开后的新对象;

两个 Lens 可组合成嵌套字段的 Lens，读和改都沿同一路径。

```js
const nameLens = {
  get: (person) => person.name,
  set: (name, person) => ({ ...person, name }),
};
const p1 = { name: "Ada", age: 36 };
const p2 = nameLens.set("Grace", p1);
p2.name; // "Grace"
p1.name; // "Ada"，原对象保持不变
```

这段过程可核对：set 返回新对象，原对象 p1 的字段没有被改写。

## Prism 怎样聚焦可能不存在的分支？

- 形状: 可选分支的和类型，焦点为零或一个;
- 操作: preview 尝试取出焦点，失败返回空；review 重建;

自然数 Prism 的焦点集合是非负安全整数，review 只接受这个集合中的值；preview 只识别规范十进制串，其他字符串返回 null，适合可辨识联合、校验子集等场景。

```js
const isNatural = (n) => Number.isSafeInteger(n) && n >= 0;
const natural = {
  preview: (text) => {
    if (!/^(0|[1-9]\d*)$/.test(text)) return null;
    const n = Number(text);
    return isNatural(n) ? n : null;
  },
  review: (n) => {
    if (!isNatural(n)) throw new RangeError("review 只接受安全范围内的非负整数");
    return String(n);
  },
};
natural.preview("42"); // 42
natural.preview("0"); // 0
natural.preview("042"); // null，拒绝前导零
natural.preview("-1"); // null，负数不是自然数
natural.preview("9007199254740992"); // null，超出安全整数范围
natural.review(42); // "42"
natural.review(-1); // 抛 RangeError，不在 review 输入域
```

读这段注意两点：preview 用 null 表示匹配失败，失败是 Prism 的正常分支；review 的定义域与焦点类型一致，只接受非负安全整数，域外输入抛 RangeError。

往返规律分两边：对任意可被 review 接受的自然数 n，有 `preview(review(n)) === n`；对任意 preview 能识别并返回非空的规范串 s，有 `review(preview(s)) === s`。因为这里只接受无前导零的规范串，"042" 在 preview 阶段就失败；若允许它映射到 42，则必须说明 review(42) 只回规范形式 "42"，不能把 review∘preview 当作对任意字符串恒等。

- 与 Lens 区别: Lens 一定取到，Prism 允许匹配失败;

## Iso 怎样表达无损双向转换？

- 形状: 同一信息的两种等价表示，焦点恰好一个;
- 组成: to 从 S 到 A，from 从 A 回 S;
- 往返律: 两边转过去再转回来，必须回到原值;

例如坐标二元组 `[x, y]` 与对象 `{ x, y }` 互相转换，信息不增不减。

## Traversal 怎样聚焦多个值？

- 形状: 焦点零个、一个或多个，适合集合或过滤子集;
- 操作: getAll 收集焦点，modify 不可变地变换每个焦点;
- 例子: 只把偶数元素乘十，奇数和其他位置保持不变;

这里的 Traversal 是光学结构，不要和 Foldable / Traversable 类型类混为一谈。

## 四种光学结构怎样对照？

| 结构 | 焦点数量 | 适合的数据形状 |
| --- | --- | --- |
| Lens | 恰好 1 个 | 必有字段、积类型 |
| Prism | 0 或 1 个 | 可选分支、和类型 |
| Iso | 恰好 1 个 | 可逆的整体表示转换 |
| Traversal | 0 到多个 | 集合、树、过滤后的子集 |

- 选择: 先问焦点是否必然存在，再看是恰好一个还是多个;
- 组合: 先经 Lens 进记录，再用 Prism 取可选分支;

各函数式库命名和实现不同，先用熟所在项目的库，不必手写全套类型。
