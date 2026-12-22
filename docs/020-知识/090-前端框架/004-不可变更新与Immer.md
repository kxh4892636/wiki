---
id: 95dd1296-337c-4669-b2dd-08799cad68d2
anki: true
---

# 为什么更新对象和数组要创建新引用，Immer 帮了什么？

## 常见问题

- 为什么直接改对象或数组后界面不更新？
- Immer 的 produce 怎样简化不可变更新？

## 为什么不可变更新？

- 判据: React 用 Object.is 比较新旧值;
- 原地改: 引用没变，通常不会安排重渲染;
- 收益: 新引用保留旧快照，便于回退、比较与调试;

## 对象怎样逐层复制？

- 浅拷贝: 对象展开只复制一层字段;
- 嵌套: 从修改点向根，每一级都要创建新对象;
- 边界: 展开不递归；本次新建未共享对象可先改;

## 怎样更新嵌套对象？

- 更新函数: 在 setter 中展开旧对象并覆盖字段;
- 动态字段: 用 `[name]` 计算属性名覆盖目标字段;
- 深层结构: 可按 ID 扁平化，再评估是否引入 Immer;

```mermaid
flowchart TD
  subgraph old["旧快照"]
    O["user 旧引用"] --> PR["profile 旧对象"]
    O --> T["tags 旧数组"]
  end
  subgraph next["新快照"]
    N["user 新引用"] --> P2["profile 新副本"]
    N --> T
  end
  PR -->|"只复制修改路径"| P2
```

读图: 修改 `profile.city` 只新建根对象与 `profile`，未改的 `tags` 继续共享旧引用。

```js
const oldUser = { name: "Ada", profile: { city: "北京" } };
const nextUser = { ...oldUser, profile: { ...oldUser.profile, city: "上海" } };

console.log(nextUser === oldUser);                 // false：根是新对象
console.log(nextUser.profile === oldUser.profile); // false：修改路径已复制
console.log(nextUser.name === oldUser.name);       // true：未改字段共享
```

读例: 不可变更新只复制根到修改点的路径，旧快照仍保留原来内容；原地改字段会同时篡改旧快照。

## 数组有哪些无副作用操作？

- 添加删除: 用展开、concat 或 filter 返回新数组;
- 替换: map 只为目标新建对象，其余元素复用;
- 陷阱: `[...items]` 只复制数组，元素对象仍共享;
- 排序: 先复制再 sort 或 reverse，重排仍用数据 ID 作 key;

## Immer 的 produce 是什么？

- 模型: 给旧状态一个草稿代理，记录对草稿的修改;
- 结果: 生成不可变的新状态，未改部分共享引用;
- 澄清: 改的是草稿，不是原始 state;

## 怎样接入 React 状态？

- setter: 把柯里化 produce 直接交给更新函数;
- reducer: 返回 produce 生成的完整新状态;
- 边界: 查找条目后先判空；简单状态不必引入依赖;

```js
setTodos(produce((draft) => {
  const todo = draft.find((item) => item.id === changedId);
  if (todo) todo.done = !todo.done;
}));
```

读例: 只改草稿上的目标条目；先判空避免缺失 ID 抛错，最终得到共享未改部分的新状态。

出处: React [更新对象](https://react.dev/learn/updating-objects-in-state) 与 [更新数组](https://react.dev/learn/updating-arrays-in-state)；Immer 的草稿模型见其 [官方仓库](https://github.com/immerjs/immer)。
