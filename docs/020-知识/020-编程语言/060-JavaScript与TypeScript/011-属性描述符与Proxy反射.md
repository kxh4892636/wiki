---
id: 87fd3053-d825-4c7c-8cca-4926fb256820
anki: true
---

# 属性描述符、不可变对象以及 Proxy 与 Reflect 各自改变了什么？

## 常见问题

- 数据属性和访问器属性差在哪？
- Object.freeze 为什么不能冻结嵌套对象？
- Proxy 和 Reflect 分别负责什么，代价是什么？

对象属性不只是键值对：还带着可写、可枚举、可配置等元信息，也可以是读写时运行的访问器。Proxy 则在对象外层拦截语言操作，Reflect 提供这些操作的默认实现，两者常配合做校验、日志与响应式追踪。

## 属性描述符包含哪些信息？

| 类型 | 字段 | 决定什么 |
| --- | --- | --- |
| 数据属性 | value、writable、enumerable、configurable | 存什么值，能否改写、枚举、删除或重定义 |
| 访问器属性 | get、set、enumerable、configurable | 读写时调用哪个函数，可只提供一侧 |
| 普通赋值产生的属性 | 默认四个标志都为 true | 可写、可枚举、可配置 |
| defineProperty 新建属性 | 缺省 flags 为 false，value 为 undefined | 容易误建成只读或不可枚举 |

- 读取: 用 getOwnPropertyDescriptor 查自身属性。
- 枚举: 只有 enumerable 为真才被遍历到。
- 访问器: get/set 的 this 是当前接收者。

## 冻结、密封、防扩展差在哪？

| 操作 | 可加新属性 | 可删已有属性 | 可改已有属性值 |
| --- | --- | --- | --- |
| preventExtensions | 否 | 是 | 是 |
| seal | 否 | 否 | 是 |
| freeze | 否 | 否 | 否，数据属性变只读 |

- 浅层: 三者都只约束第一层，嵌套值仍可改。
- 深冻结: 要递归冻结对象图，并处理共享引用与循环。
- 严格: 对冻结对象写入或删除在严格模式抛 TypeError。

```js
const user = { profile: { name: "Ann" } };
Object.freeze(user);
user.profile.name = "Bob"; // 可以：profile 引用的内部对象没有被冻结
// user.profile = {}; // 严格模式抛 TypeError：顶层属性已只读
console.log(user.profile.name); // "Bob"：外层冻结没有冻结嵌套对象
```

## 访问器属性为什么适合数据劫持？

`Object.defineProperty` 可把已有属性改成 getter/setter，在读写时记录依赖或通知更新。Vue 2 一类实现用它遍历属性；新增和删除属性需要专门 API 才能被察觉，因此后来更多框架改用 Proxy。

```js
const state = { count: 0 };
let inner = 0;
Object.defineProperty(state, "count", {
  get() { return inner; },
  set(v) { inner = v; console.log("changed", v); },
  enumerable: true,
});
state.count = 2; // 输出 changed 2，实际写入闭包变量
```

它是在替换一个已存在属性的访问方式，不是给任意对象加宏观的只读保护。要限制整个对象，用冻结或代理。

## Proxy 与 Reflect 如何配合？

- Proxy: 用 handler 的 trap 拦截目标上的语言操作。
- Reflect: 用同名方法执行默认行为，常在 trap 中转发。
- 边界: 代理与原对象不是同一引用，违规会抛错。

```js
const target = { n: 1 };
const proxy = new Proxy(target, {
  get(obj, key, receiver) {
    console.log("read", String(key));
    return Reflect.get(obj, key, receiver);
  },
});
proxy.n; // 先记录 read n，再返回 1
```

## 代理有哪些适用边界？

- 适合: 日志、校验、虚拟属性、响应式追踪等基础库。
- 内部槽: Map、Date 等被代理后不能直接调用原生方法。
- 代价: 每次操作多一层拦截，热路径成本高且难追踪。

私有字段同样要求真正的接收者，代理转交的 this 可能不被接受。`Proxy.revocable` 可生成能撤销的代理，撤销后访问会抛错。

trap 结果还必须满足规范不变量，例如不能把不可配置属性谎报为可配置，否则引擎抛 TypeError。
