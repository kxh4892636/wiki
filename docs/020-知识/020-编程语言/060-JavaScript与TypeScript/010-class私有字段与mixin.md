---
id: 5f517323-84be-4555-a1e4-e2b41af86b3e
anki: true
---

# class、私有字段与 mixin 如何组织可复用的对象行为？

## 常见问题

- class 和构造函数有什么区别？
- 私有字段真的私有吗，WeakMap 模拟差在哪？
- 一个类只能 extends 一个父类，怎样叠加能力？

class 提供更清晰的构造、继承与封装语法，底层仍是原型和函数。真正私有、受保护约定、外部元数据与横向能力组合是不同需求，应各用合适的机制。

## class 与普通构造函数差在哪？

- 本质: 是构造函数的语法形式，typeof 仍为 function。
- 限制: 必须用 new，方法不可枚举，类体代码自动严格。
- 继承: extends 同时连实例原型链与静态成员链。

```mermaid
flowchart TB
  r["Rabbit 实例"] --> rp["Rabbit.prototype"]
  rp --> ap["Animal.prototype"]
  R["Rabbit 类"] --> A["Animal 类"]
  A --> F["Function.prototype"]
```

读图要点：上半条是实例查方法的原型链，下半条是子类查静态成员的类原型链；extends 同时建立两条关系。

class 方法里的 this 仍由调用时的接收者决定，把方法借给别的对象会改变 this。需要固定接收者时，可在构造器 `bind` 共享方法，或用类字段箭头；后者每实例各建一份函数。

## 实例成员、原型方法和静态成员分别放哪？

| 位置 | 写法 | 归属与用途 |
| --- | --- | --- |
| 实例字段 | `name = "x"` 或构造器里 this 赋值 | 每个实例自己的状态 |
| 原型方法 | `greet() {}` | 所有实例共享行为 |
| 静态成员 | `static create() {}` | 挂在类构造器上，供整类使用 |

- 静态: static this 指向调用它的类构造器。
- 继承: 子类可沿自身原型链查父类静态成员。
- 访问器: get/set 校验写入；缺 setter 时只读。

## 私有成员有哪几种实现，差别是什么？

- # 字段: 语言强制私有，外部访问是语法错误。
- 下划线: 只是团队约定，运行时完全公开。
- WeakMap: 模块级弱表保存私有数据，访问需查表。
- 取舍: 要真私有用 #；需子类复用就暴露方法。

```js
class Counter {
  #count = 0; // 每个实例自己的私有字段，类外不能读写
  increment() { return ++this.#count; }
}
const counter = new Counter();
counter.increment(); // 1
// counter.#count; // SyntaxError：私有名称只能在声明它的类体里访问
```

子类不能直接读父类私有字段，只能使用父类公开接口。因此“private 方便”不等于“所有字段都该 private”：可继承的协作点要明确设计成公开或受保护协议。

## mixin 如何叠加多种能力？

mixin 是提供一组方法的对象，不属于继承层次。把它的方法复制进目标原型，就能让多个互不相关的类拥有同一能力；组合式工厂 `Mixin(Base)` 则返回继承 Base 的新类，还能继续使用 super。

- 复制: 把 mixin 的方法拷进目标原型即可复用。
- 风险: 同名覆盖与共享状态要明确约定。
- super: 依赖创建时的 HomeObject，不随复制改变。
- 选型: 单一抽象用 extends，横切能力才用 mixin。

```js
const EventMixin = {
  on(name, fn) { (this.handlers ??= {});
    (this.handlers[name] ??= []).push(fn); },
  emit(name, value) { this.handlers?.[name]?.forEach(fn => fn(value)); },
};
class Menu {}
Object.assign(Menu.prototype, EventMixin);
```

## super 的调用限制与 mixin 的 HomeObject 是什么？

子类若自定义 constructor，必须在访问 this 前调用 super(...args)，因为父类负责初始化 this；不写 constructor 时默认构造器自动转发 super(...args)。在实例方法中 super.method() 沿父类原型查找方法并以当前 this 调用，在静态方法中沿父类构造器查找静态成员。super 的查找起点由方法创建时所在对象即 HomeObject 固定，不受方法被复制到哪里影响；因此 mixin 之间可通过原型链连接，让一个 mixin 方法的 super 调用到其上游 mixin 的同名能力，而不是调用宿主任意原型。若只把方法复制到目标原型而没有这种链式关系，super 仍依原所在对象的原型。
