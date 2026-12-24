---
id: 939aefc2-09fd-4b96-895c-69fedea0f242
anki: true
---

# 切片和 map 有什么区别，nil 时能直接用吗？

## 常见问题

- slice和map有什么区别？
- 对一个nil的map进行读和写操作分别会发生什么？
- nil 切片可以直接 append 吗？

切片是按顺序排列的序列，map 是按可比较的键查找值的映射。两者零值都是 nil，但可用操作不同：nil 切片能读、能遍历、能 append；nil map 能读、能删，写入会 panic。

## 切片和 map 各自解决什么问题？

- 切片: 有序同类元素序列，用整数下标访问;
- map: 键到值的无序映射，按键查找;
- 选择: 关心顺序用切片，按键关联用 map;

## map 的键和遍历有哪些限制？

- 键: 必须可比较，不能是切片、函数或 map;
- 遍历: 顺序未指定，不能依赖某次输出次序;
- 查找: `v, ok := m[k]` 区分不存在与零值;

接口类型也能作键，但运行时才比较动态键值；动态键不可比较时会触发 panic。规则见 [Go 规范的 map 类型](https://go.dev/ref/spec#Map_types)。

```go
m := map[string]int{"zero": 0}
v, ok := m["zero"]   // 0 true
v, ok = m["missing"] // 0 false
fmt.Println(v, ok)   // 0 false
```

读例要点：取值结果都是 0，只有 ok 能说明键是否存在，所以判断存在性不能靠值是否为零。

## nil 切片能做什么？

- nil 切片: 长度和容量为 0，可用 `len`、`range`、`append`;
- append: 返回新切片，原来的 nil 变量本身不会改变;
- 禁止: `s[i]` 会 panic，非 nil 空切片也一样;

```go
var s []int
fmt.Println(s == nil, len(s), cap(s)) // true 0 0
s = append(s, 1)                           // [1]
```

## nil map 能做什么？

- 读取: `m[k]` 返回零值，`len` 为 0，`range` 不迭代;
- 删除: `delete(m, k)` 是空操作，不会 panic;
- 写入: `m[k] = v` 会 panic，必须先初始化;

```go
var m map[string]int
v, ok := m["x"]            // 0 false
fmt.Println(v, ok, len(m)) // 0 false 0
m["x"] = 1 // panic: assignment to entry in nil map
```

## nil map 为什么不能写入？

- 原因: nil map 没有可写入的哈希表，元素无处存放;
- 规范: nil map 等价于空 map，只是不能添加元素;
- 修正: 用 `make(map[K]V)` 或字面量初始化后再写;

## nil 与空值在编码时一样吗？

- 区别: nil 切片与空切片、nil map 与空 map 是不同值;
- v1 API: nil 切片和 nil map 编码为 `null`;
- 空值: 非 nil 的空切片编为 `[]`，空 map 编为 `{}`;

依据见 [encoding/json 文档](https://pkg.go.dev/encoding/json)。Go 1.27 直接使用 v2 时，nil 切片默认编为 `[]`，nil map 默认编为 `{}`，并会拒绝重复对象名与非法 UTF-8；v1 API 则保留历史行为，见 [Go 1.27 发布说明](https://go.dev/doc/go1.27)。

## 并发访问有哪些边界？

- 切片: 并发写同一元素或扩容区域，需要同步;
- map: 普通 map 无同步并发读写，可能致命退出;
- 做法: 用锁保护，或按 `sync.Map` 的适用模式使用;

[sync.Map 文档](https://pkg.go.dev/sync#Map) 列出的典型场景是：键基本只写一次而多次读，或多个 goroutine 操作互不相交的键集。多数情况仍是普通 map 加锁更清楚。
