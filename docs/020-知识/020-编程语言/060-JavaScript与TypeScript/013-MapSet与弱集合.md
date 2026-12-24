---
id: 80bfc6b0-970b-4dce-8434-374423904a53
anki: true
---

# Map、Set 与 WeakMap、WeakSet 如何选择，弱引用改变了什么？

## 常见问题

- Map 与普通对象有什么区别？
- Set 如何去重，能进行哪些集合运算？
- WeakMap 的键有哪些限制，为什么不可遍历？

Map 与 Set 是可迭代的强引用集合，键按 SameValueZero 判等；WeakMap 与 WeakSet 只弱持有对象或非注册 Symbol，让附加数据随键的生命周期消失。选型的核心是：键是什么类型、要不要枚举、谁决定条目寿命。

## Map 与普通对象怎么选？

- 键: Map 可用任意值，对象键只限字符串与 Symbol。
- 顺序: Map 按插入顺序，对象整数键会排在前面。
- 场景: 频繁增删或键为对象选 Map，固定字段用对象。

Map 有 size，可直接迭代条目；普通对象简洁且能 JSON 序列化。需要按字符串键分组可用 Object.groupBy，需要对象等任意键分组用 Map.groupBy，二者已广泛可用。

## 新版 Map 便捷方法能直接用吗？

`getOrInsert(key, value)` 与 `getOrInsertComputed(key, producer)` 在键缺失时才插入，后者只在需要时计算默认值，适合多值映射与按需缓存。

- 状态: MDN 标 Map.getOrInsert 自 2026 年 2 月新近可用。
- 兼容: 老运行时需用 has/get/set 手写或 polyfill。
- 语义: 缓存值可能为 undefined 时用 has 判缺失。

参考：[MDN Map.getOrInsert](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/getOrInsert) 与 Map.groupBy。不要用 `if (!map.get(k))` 判缺失，它还会把假值当不存在。

## Set 如何判等并做集合运算？

- 判等: SameValueZero 认 NaN，不区分 ±0，对象按引用。
- 顺序: 迭代按插入顺序，values 与 keys 等价。
- 运算: union、intersection 等返回新 Set 或布尔值。


差集、对称差、子集与不相交判断也有对应方法。[MDN 的 Set.union](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/union) 等标为 2024 年起广泛可用，老环境需降级实现。

```js
const a = new Set([1, 2, 2, NaN, NaN]);
a.size;                 // 3：[1, 2, NaN]
new Set([...[1, 2], ...[2, 3]]); // {1, 2, 3}，并集
```

## WeakMap 与 WeakSet 弱在哪里？

- 弱键: 不阻止键被回收；键存活时值仍被条目持有。
- 键限制: 只接受对象或非注册 Symbol，普通原始值不行。
- 边界: 不可枚举、无 size 与 clear，清理时机不确定。

[MDN WeakMap](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WeakMap) 说明了键限制。WeakMap 常存对象元数据或私有实现，WeakSet 用来给对象打临时标记，都随对象回收自动失效。

```js
let key = {};
const wm = new WeakMap();
wm.set(key, "metadata");
key = null; // 无其他强引用时，键与对应值可被回收，无需手工删除
```

Map 的强引用会让键一直存活，适合需要枚举和持久保存的数据；WeakMap 不可枚举，换来的是附加数据不延长对象寿命。生命周期需要确定清理时，显式 delete 的 Map 往往更可控。
