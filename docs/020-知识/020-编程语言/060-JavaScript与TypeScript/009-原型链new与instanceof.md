---
id: 85d25e63-797c-4cbe-9c38-15b9e8de0d53
anki: true
---

# 原型链、new 与 instanceof 如何决定对象继承什么？

## 常见问题

- 简述 Javascript 原型以及原型链
- new 和 instanceof 的内部机制
- new 一个函数的过程发生了什么？

JavaScript 对象通过内部原型链接到另一个对象，找不到属性时沿链向上查。构造函数只是负责初始化新对象的普通函数，`new` 负责把两者连起来，`instanceof` 再沿这条链判断关系。

## prototype 与 [[Prototype]] 是一回事吗？

| 项 | prototype | [[Prototype]] |
| --- | --- | --- |
| 归属 | 函数持有的属性，普通函数默认有 | 每个对象都有的内部原型链接 |
| 读取 | F.prototype | Object.getPrototypeOf(obj) |
| 角色 | new 时作为新实例的原型对象 | 属性查找时的下一站 |

- 共享: 方法放原型，同构造器实例共用一份。
- 关联: new 让新对象内部原型指向 F.prototype。
- 替换: 已创建实例仍指向旧原型，不受替换影响。

```mermaid
graph LR
  a["实例 p"] --> b["Person.prototype"]
  b --> c["Object.prototype"]
  c --> d["null"]
```

读图要点：实例 p 自己没找到的属性，会沿 Person.prototype 再到 Object.prototype 查找，最终到 null 结束；修改共享原型上的方法，链上的实例都能看到。

## 原型链如何查找和赋值？

- 读取: 先查自身，再沿原型链向上直到 null。
- 写入: 普通赋值建自有属性，遮蔽原型同名值。
- 特例: 原型的 setter 或只读属性会改变赋值结果。

修改内置原型会影响该运行时里的所有相关对象，业务代码不要这样做。

```js
const proto = { name: "proto" };
const obj = Object.create(proto);
obj.name;        // "proto"：沿原型找到
obj.name = "own";
proto.name;      // "proto"：原型未被改写
Object.hasOwn(obj, "name"); // true：遮蔽属性在实例自身
```

## new 一个函数时发生了什么？

`new F(...args)` 先创建一个以 `F.prototype` 为原型的新对象，再以该对象为 this 执行 F，最后决定返回哪个值。它不是把原型上的方法复制进实例；实例只是链到共享原型。

- 创建: 新建对象以其原型为 this，再调用 F。
- 返回: 构造器返回对象或函数才采用，原始值被忽略。
- 限制: 箭头函数不能 new，class 不带 new 会报错。

```js
function Person(name) { this.name = name; }
Person.prototype.greet = function () { return "hi " + this.name; };
const p = new Person("Ann");
Object.getPrototypeOf(p) === Person.prototype; // true
p.greet(); // "hi Ann"：方法来自共享原型
p instanceof Person; // true
function F() { return { custom: true }; }
new F(); // { custom: true }：构造器返回对象时覆盖默认新实例
```

## instanceof 在检查什么，何时会失真？

- 原理: 沿原型链查找 C.prototype，命中即真。
- 盲区: 原始值恒为 false，跨 iframe 的内建判断会失真。
- 替代: 数组用 Array.isArray，内置类型用 toString。

构造器还可用 `Symbol.hasInstance` 自定义判断，覆盖默认逻辑。

## 旧式继承模式为什么被 class 取代？

| 模式 | 做法 | 主要问题 |
| --- | --- | --- |
| 原型链继承 | 子原型指向父实例 | 引用属性被实例共享，难给父构造器传参 |
| 盗用构造函数 | 子构造器里调用父构造器 | 父原型方法继承不到，每实例重复函数 |
| 组合继承 | 属性靠构造器，方法靠原型链 | 父构造器调用两次，原型多出冗余实例属性 |
| 寄生组合继承 | 实例属性用构造器，原型用 Object.create(父原型) | 样板多，但无冗余属性 |

现代 `class extends` 在语言层面建立实例与静态两条原型链，等价目标正是寄生组合式结构。读旧代码要能识别这些模式，新代码优先 class；只需共享行为或创建字典时用原型与 `Object.create` 即可。

## 替换原型或自定义 hasInstance 怎样改变判断？

instanceof 沿右侧构造器的当前 prototype 查找。若执行 `Rabbit.prototype = {}` 整体换成新对象，替换前创建的旧实例内部原型仍指向旧对象，因此旧实例 instanceof Rabbit 变成 false；新实例才指向新原型。构造器还可定义静态 `[Symbol.hasInstance](value)` 完全接管 instanceof 的判断，返回任意布尔结果，此时不再沿原型链检查，可用于按能力形状或自定义品牌判断，但应保证规则明确且可预测。

```js
function Rabbit() {}
const oldRabbit = new Rabbit();
Rabbit.prototype = {};
oldRabbit instanceof Rabbit; // false：旧实例仍指向旧原型
class Tagged { static [Symbol.hasInstance](value) { return value?.tag === "tagged"; } }
({ tag: "tagged" }) instanceof Tagged; // true：由静态方法决定
```
