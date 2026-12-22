---
id: d40839a2-fec6-4f3e-95fc-9d8ac33c0abe
anki: true
---

# TypeScript 的类型系统能给 JavaScript 加什么保证，边界在哪？

## 常见问题

- TypeScript 会在运行时检查类型吗？
- any、unknown、never 与 void 怎么选？
- type 与 interface 有什么区别？
- enum 与 as const 对象如何取舍？

TypeScript 是 JavaScript 的类型检查层：编译期检查代码是否遵守类型契约，随后擦除类型生成普通 JavaScript。它能减少类型误用，但不验证外部数据真实形状，也不替代运行时校验。

## TypeScript 的检查发生在何时？

- 时机: 类型只在编译期检查，运行时仍是 JS。
- 擦除: 注解、接口、泛型等被擦除，不生成校验代码。
- 断言: as 只改编译器看法，不转换值也不验证值。

因此从网络、存储或用户输入进入的数据应先运行时解析或校验，再把结果交给类型系统。`as User` 不会验证 JSON 是否真是 User，它只影响编译期。

```typescript
const raw: unknown = JSON.stringify({ id: "oops" });
const user = JSON.parse(raw as string) as { id: number };
// user.id.toFixed(); // 编译通过；运行时 id 实际是字符串，调用 toFixed 会抛 TypeError
```

## 原始与特殊类型怎么选？

| 类型 | 含义 | 适用边界 |
| --- | --- | --- |
| any | 关闭检查，可赋给任意类型 | 迁移遗留代码，不应扩散到新模块 |
| unknown | 可接收任意值，使用前必须收窄 | 外部输入与 catch 错误的首选 |
| never | 没有任何值，常用于抛错函数与穷尽检查 | 不应出现在正常返回值 |
| void | 函数返回值不被使用 | 回调或副作用函数，不代表值一定是 undefined |
| undefined / null | 缺值与显式空值 | strictNullChecks 开启后须显式纳入联合类型 |

- any: 放弃检查并向外传播，边界输入优先 unknown。
- unknown: 能接收任意值，但使用前必须收窄或断言。
- never: 没有值能赋给它，用于抛错与穷尽检查。

void 表示函数不返回值，调用方不应依赖结果。

## 对象、接口、type 与结构类型是什么关系？

TypeScript 是结构类型：兼容性看成员形状，不要求显式 implements 或继承同一个名字。`interface` 和 `type` 都能给对象类型命名，现代用法可按团队风格选择。

- 结构: 兼容性看成员形状，不要求继承同名类型。
- interface: 可重复声明合并，适合开放扩展契约。
- type: 可命名联合、元组、条件等任意类型。

属性后的 ? 表示可缺省，readonly 只在编译期防改写。

```typescript
interface Point { x: number; y: number }
function show(p: Point) { return p.x + p.y; }
show({ x: 1, y: 2 }); // 结构匹配即可，不要求显式 implements Point

type ID = string | number;
type ReadonlyPoint = Readonly<Point>;
```

[官方手册](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html) 说明两者很相似，主要区别是 interface 可重新打开合并，而 type 不能再声明同名添加属性；需要联合、条件等类型运算时只能用 type。

## 字面量、联合、交叉与类型收窄怎样配合？

- 字面量联合: 把状态、事件等有限取值变成编译期约束。
- 判别联合: 各分支带共同字段，判断后自动收窄。
- 守卫: typeof、in、instanceof 与 is 谓词可收窄。

交叉 A & B 要求同时满足，联合 A | B 满足其一。

```typescript
type Result =
  | { ok: true; data: string }
  | { ok: false; error: Error };
function read(r: Result) {
  if (r.ok) return r.data;       // 已收窄为成功分支
  return r.error.message;        // 已收窄为失败分支
}
```

`is` 谓词只告诉编译器“若返回真，则参数是某类型”，它不会自动检查运行时条件。谓词写错或不完整时类型仍会被误导，必须保证实现真的验证了承诺的成员。

## 类的访问修饰符与 abstract 约束什么？

- 编译期: private、protected、readonly 只在类型检查生效，输出仍是普通 JS。
- 运行时私有: 要真正不可访问，用 JavaScript 自身的 # 私有字段。
- abstract: 抽象类不能直接实例化，子类必须实现抽象成员。

```typescript
abstract class Shape { abstract area(): number; }
class Circle extends Shape {
  constructor(private readonly radius: number) { super(); }
  area() { return Math.PI * this.radius * this.radius; }
}
// new Shape(); // 编译错误：抽象类不能直接实例化
```

类可用 implements 声明自己满足多个接口，编译器只检查公开实例成员是否齐全；接口 extends 类则取该类的实例形状，不含静态成员与构造器。

## enum 与 as const 对象如何取舍？

- enum: 同时产生类型与运行时对象，数值枚举可反向映射。
- as const: 保留字面量类型，运行时仍是普通对象。
- 取舍: 要普通 JS 与可擦除语法，优先 as const 对象。

```typescript
const Status = { Idle: "idle", Busy: "busy" } as const;
type Status = (typeof Status)[keyof typeof Status]; // "idle" | "busy"

enum Direction { Up, Down } // 会生成运行时对象，并带方向名反向映射
```

[官方手册](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html) 提醒 enum 不只是类型层新增，而是给语言加了运行时特性，应了解后再决定是否采用。as const 不是唯一替代，也可用字面量联合或现有常量对象。

## 函数重载与 satisfies 什么时候有用？

- 重载: 写多个调用签名加实现，外部只看公开签名。
- satisfies: 检查符合目标类型，同时保留精确推断。
- 泛型: 输入输出联动时用类型参数，少写重载。

```typescript
// 重载只描述允许的调用形状；实现仍要对返回值的真实类型负责
function parse(x: string): string[];
function parse(x: number): number;
function parse(x: string | number) { return typeof x === "string" ? [x] : x; }

const routes = { home: "/", user: "/users/:id" } satisfies Record<string, string>;
routes.home.toUpperCase(); // 仍知道 home 是 string，而不是收窄后的所有键的松散类型
```

实现签名对外不可见，必须兼容每个重载。非空断言 `map!` 只是在类型层去掉 null 与 undefined，不会在运行时检查是否为空；运行期仍要用条件或可选链兜底。类型断言 `value as Target` 同样只影响编译器，`as unknown as Target` 这种双重断言会绕过相关性检查，风险更高。

## 联合、数组与元组在概念上有什么区别？

联合 A | B 的值只保证属于其中至少一支，未收窄前只能访问各成员共有的属性与方法；string 与 number 都能用继承自 Object 的 toString 等共有成员，但 toFixed 只属于 number、trim 只属于 string，所以不能直接对 string | number 调用它们，必须用 typeof 等守卫缩小到具体分支，这与交叉 A & B 表示同时满足两边不同。数组类型描述同质、可变长的元素序列，如 number[] 或 `Array<number>`；元组描述固定长度且各位置可有不同类型的序列，如 [string, number] 表示第一项字符串第二项数字，常用于有位置含义的键值对或函数返回。元组初始化必须按序给足、不能多也不能少；直接用越界数字字面量 entry[2] 访问会编译报错；只有用 number 类型变量作下标读取越界位置时，编译器才近似推断为各元素类型的联合，如 string | number，这仍只是编译期近似，运行时没有长度或类型保证。

```typescript
type ID = string | number;
function formatId(id: ID) { return typeof id === "number" ? id.toFixed(0) : id.trim(); }
const entry: [string, number] = ["age", 18]; // 固定两项且类型不同
// entry[2]; // 编译错误：越出静态已知的元组长度
```

## 类访问修饰符的边界如何理解？

类的成员未写修饰符默认 public；private 只允许声明它的类内部访问，protected 允许声明类及子类内部访问，外部都不能直接读。它们只存在于 TypeScript 编译期，输出 JavaScript 没有对应访问控制，运行时仍可被绕过；需要真正私有用 JavaScript 的 # 字段。abstract 类不能直接实例化，子类要完成抽象成员；readonly 只在声明处或构造器可赋值，同样不提供运行时不可变。核心差别是编译期契约与运行时隔离不是同一层保证。
