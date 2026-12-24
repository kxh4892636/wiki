---
id: 9e6b31e7-ce09-4888-81df-ecb5bbec39bd
anki: true
---

# TypeScript 的泛型、keyof、条件类型与工具类型怎样把类型当参数编程？

## 常见问题

- 泛型约束 extends 与类继承有什么区别？
- keyof、T[K] 与映射类型怎样联动？
- 条件类型与 infer 何时按联合逐项计算？

泛型让函数与容器在具体类型未知时仍保留输入输出关系；`keyof`、索引访问与映射类型把对象形状当数据来变换；条件类型再按可赋值性做分支，这三层构成类型级编程。

## 泛型如何保留类型关系？

- 类型参数: 调用时绑定具体类型，一份逻辑保留输入输出关系。
- 推断: 通常由实参推断 T，不必每次显式指定尖括号。
- 对比: any 丢失类型关系；重载则为每种签名重复声明。

```typescript
function first<T>(items: T[]): T | undefined { return items[0]; }
const word = first(["a", "b"]); // 推断为 string | undefined
const nums = first([1, 2]);     // 推断为 number | undefined，不丢元素类型
```

TSX 中箭头泛型 `<T>` 可能与 JSX 标签混淆，可写 `<T,>` 或改用函数声明。泛型类在 new 时绑定类型参数，静态成员不能引用类的类型参数；泛型接口可把类型参数写在调用签名上，让每个实现独立决定 T。

## extends 在泛型里约束什么？

- 约束: 要求 T 至少具备指定类型的成员。
- 保留: 返回 T 仍是具体类型，不退化为约束。
- 默认: 声明类型参数时可给默认类型兜底。

```typescript
function longest<T extends { length: number }>(a: T, b: T): T {
  return a.length >= b.length ? a : b;
}
const s = longest("ab", "c"); // T 推断为 string，返回值仍是 string 而非 { length: number }
```

约束保证函数体内能安全访问指定成员，同时把更具体的类型带回给调用方；这与类继承复用实现不是同一用途。

## keyof 与索引访问类型如何联动？

- keyof: 得到类型公共属性名组成的联合。
- 索引访问: T[K] 取出属性 K 的类型。
- 约束: K 必须是 keyof T 的子集。

```typescript
interface User { id: number; name: string }
function get<T, K extends keyof T>(obj: T, key: K): T[K] { return obj[key]; }
const id = get({ id: 1, name: "Ann" }, "id"); // id 推断为 number
```

K 为字面量时 T[K] 是精确成员类型；K 为多个键的联合时，结果是这些成员类型的联合。若 key 是运行期动态字符串，需先用类型守卫或显式校验确认它属于对象，而不是靠断言跳过约束。

## 映射类型与内置工具类型怎样减少重复？

映射类型遍历键的集合生成新对象类型，`in` 像类型层面的循环，可加 `?`、`readonly` 或减修饰符。工具类型就是常用变换的封装。

| 工具 | 作用 | 典型用途 |
| --- | --- | --- |
| `Partial<T>` | 全部属性变可选 | 更新补丁对象 |
| `Required<T>` | 全部属性变必需 | 补齐后的配置 |
| `Readonly<T>` | 全部属性只读 | 防误改的接口视图 |
| `Pick<T,K>` / `Omit<T,K>` | 取部分键 / 排除部分键 | 列表摘要、对外投影 |
| `Record<K,T>` | 键来自 K，值为 T | 枚举键的映射表 |
| `Exclude<T,U>` / `Extract<T,U>` | 从联合过滤或保留可赋值成员 | 排除已处理的状态 |
| `ReturnType<F>` / `Parameters<F>` | 取函数返回类型或参数元组 | 包装函数、事件接口 |

- 映射: 遍历键集合生成新对象类型，可加减修饰。
- 工具: 内置工具类型封装常用变换，按需组合。
- 代价: 过度嵌套会让错误难读、编译变慢。

## 条件类型什么时候逐项计算？

- 基础: 按 T 能否赋给 U 选择两个分支之一。
- 分布式: 裸类型参数遇联合会逐成员判断。
- 阻止分发: 把联合包进元组再比较。
- infer: 模式匹配时提取参数、返回值等类型。

基础语法写作 `T extends U ? X : Y`；把 T 包成 `[T]` 比较可阻止分发，infer 可提取 Promise 或函数的内层类型。

```typescript
type IsString<T> = T extends string ? true : false;
type R = IsString<"a" | 1>; // true | false：分别判断后合并

type Unwrap<T> = T extends Promise<infer U> ? U : T;
type Value = Unwrap<Promise<number[]>>; // number[]
```

`Exclude` 就利用分布式条件过滤联合成员。`never` 是空联合，分发时结果也是 never，这在工具类型里常被用作过滤副产品。

## 类型推断何时变宽，怎样保留精确信息？

- 推断: 初始化、默认值与返回语句都可推断类型。
- 变宽: let 与可变属性常推为更宽类型。
- 只读: as const 阻止字面量类型被放宽。
- 边界: 开 noImplicitAny 让推断失败暴露。

回调参数可借上下文类型推断；`typeof` 能从值取出类型形状，两者都减少手写注解。

```typescript
const req = { method: "GET", url: "/api" } as const;
type Method = typeof req["method"]; // "GET"，不是 string
```

需要返回类型随字面量参数变化时，泛型加索引访问或条件类型通常比多个重载更省重复；若映射关系是少量固定键值，也可用接口查表配合 `K extends keyof Table` 得到精确返回类型。

## 最佳通用类型与上下文类型怎样减轻标注？

数组字面量混合不同类型时，编译器寻找能兼容所有元素的候选类型作为最佳通用类型，例如 [0, 1, null] 通常推成 (number | null)[]，为空数组且无上下文时需显式标注。上下文类型则从使用位置反推回调参数类型：传给期望点击处理器的 addEventListener 时，事件参数 e 可被推为对应事件类型，因此能检查 e.clientX。若缺乏上下文或推断不足可能得到隐式 any，开启 noImplicitAny 会把这种缺口暴露为错误，此时应补显式参数注解。

```typescript
declare const button: HTMLButtonElement;
const values = [0, 1, null]; // 推断为 (number | null)[]
button.addEventListener("click", (event) => { event.clientX; }); // event 获得 MouseEvent 的上下文类型
function onEach(items: string[], callback: (item: string, index: number) => void) {}
onEach(["a", "b"], (item, index) => { item.toUpperCase(); index.toFixed(); }); // 参数由回调位置推得类型
```
