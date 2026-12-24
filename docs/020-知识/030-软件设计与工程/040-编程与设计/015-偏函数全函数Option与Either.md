---
id: a5974791-0b72-4689-9aca-1d4e6cf3bb70
anki: true
---

# 偏函数怎样变成全函数，Option 和 Either 怎么选？

## 常见问题

- 偏函数为什么难以推理？
- 怎样把偏函数改成全函数？
- Option 如何消除遗漏检查？
- chain 怎样串联可能失败的读取？
- Either 如何同时保留失败原因？
- Option 和 Either 应该怎么选？

偏函数没有为类型允许的每个输入都定义有效结果，失败藏在运行时。全函数为所有输入给出合法返回；Option 和 Either 把“可能没有值”或“可能失败”写进返回类型，让调用方不能装作成功总会发生。

## 偏函数为什么难以推理？

- 定义: 某些合法输入没有有效结果，可能抛错或永不终止;
- 例子: 空数组求和抛 TypeError，取首元素得 undefined;
- 难点: 失败边界不在签名里，调用方只能记住隐藏前提;

漏掉一次检查，错误常在离原因很远的位置出现。

## 怎样把偏函数改成全函数？

- 默认值: 给归约单位元，如空数组求和得到 0;
- 守卫: 为递归写明终止条件，保证向下推进;
- 显式返回: 用 Option 把“可能没有”变成正常返回值;

全函数对类型允许的每个输入，都返回声明返回类型的结果。

```js
const sum = (xs) => xs.reduce((a, b) => a + b, 0);
const first = (xs) => (xs.length > 0 ? Some(xs[0]) : None());
sum([]); // 0
first([]); // None()
```

## Option 怎样消除遗漏检查？

- 形态: Some(value) 有值，None 无值，两者构成和类型;

`Some(1).map(f)` 对内部值应用 `f`；`None().map(f)` 直接返回 `None()`，不执行回调。

- 收益: 返回类型提示可能缺失，后续只能经 map 或 chain 处理;

```js
const maybeProp = (key, obj) => (obj[key] === undefined ? None() : Some(obj[key]));
const getPrice = (cart) => maybeProp("item", cart).chain((item) => maybeProp("price", item));
getPrice({}); // None()
getPrice({ item: { price: 9.99 } }); // Some(9.99)
```

```mermaid
flowchart LR
  A["购物车 cart"] --> B{"有 item 吗?"}
  B -- 没有 --> N["None，后续跳过"]
  B -- 有 --> C{"item 有 price 吗?"}
  C -- 没有 --> N
  C -- 有 --> S["Some(price)"]
```

读图要点：链条上任何一步取不到值就落到 None，后面的读取函数不再执行；全部命中才得到 Some。

## chain 怎样串联可能失败的步骤？

- 问题: 下一步也返回 Option 时，map 会得到嵌套 Some(Some(...));
- chain: 接受返回 Option 的函数，成功展开、失败短路;
- 短路: 任一步为 None，后续读取函数不再执行;

适合连续取嵌套字段、先查找再解析等每步可能缺失的流程。

## Either 怎样保留失败原因？

- 形态: Left(error) 记录失败，Right(value) 记录成功;
- 行为: map 与 chain 只在 Right 上继续，Left 透传错误;
- 对比: 比 Option 多携带失败原因和类别;

例如解析 JSON 时用 `try/catch` 捕获异常，成功返回 `Right(obj)`，失败返回 `Left(error.message)`。

```js
const parseJson = (text) => {
  try {
    return Right(JSON.parse(text));
  } catch (error) {
    return Left(error.message);
  }
};
parseJson("bad").map((obj) => obj.user); // Left(...)
```

## Option 和 Either 怎么选？

- 只要有没有: 不需要原因时，Option 或无值返回更简单;
- 需要原因: 要展示、重试或分类处理失败时用 Either;
- 异常边界: 异常留给程序错误，可预期的失败作返回值;

JavaScript 没有内置 Option 或 Either，通常用库或轻量自实现；异步失败仍由 Promise 拒绝表达。
