---
id: 3e2efb1e-b82a-4e53-89a6-be627851d790
anki: true
---

# Go 的标识符如何导出，internal 边界在哪？

## 常见问题

- 首字母大写就一定能被其他包访问吗？
- `internal` 目录的限制是谁执行的？
- `pkg` 目录和 `cmd` 目录是语言强制的吗？

## 知识点清单

- 导出: 首字母为 Unicode 大写字母的包级名字、字段、方法可跨包访问;
- 未导出: 首字母小写只限包内可见，用于封装不变量;
- internal: 由 Go 工具链强制限制导入范围，cmd 与 pkg 只是约定。

## 导出规则到底怎样判断？

- 字符: 首字符是 Unicode 大写字母才导出，如 `Name` 导出;
- 位置: 适用于包块声明、结构体字段与方法名;
- 局部: 函数内局部变量不会因大写就变成包 API;

以下划线开头或首字符没有大小写之分的名字不算大写，因此不会导出。

## 封装为什么按 package 而不是文件？

- 粒度: 未导出标识符对同包所有文件可见，不是文件私有;
- 手段: 隐藏字段并暴露方法，可在赋值时检查约束;
- 代价: 导出字段允许调用方直接读写，后续改动更受兼容约束;

```go
package user
type Profile struct {
    Name string // 导出：包外可见
    age  int    // 未导出：仅 user 包内可见
}
func (p *Profile) SetAge(age int) {
    if age >= 0 { p.age = age } // 通过方法维护约束
}
```

## internal 目录的边界怎样算？

- 规则: 含 internal 的包只能被 internal 父路径下的代码导入;
- 示例: `example.com/m/foo/internal/baz` 仅 `example.com/m/foo` 子树可导入;
- 范围: 按导入路径前缀判断，不是看物理文件是否同盘;

```mermaid
flowchart LR
  FOO["example.com/m/foo 及其子包"] -->|"允许导入"| INT["foo/internal/baz"]
  BAR["example.com/m/bar"] -.->|"禁止导入"| INT
```

读图：判断依据是导入路径是否位于 internal 的父路径之下。

## cmd 与 pkg 目录是强制的吗？

- internal: 由 Go 工具链强制检查，越界导入直接失败;
- cmd: 多个可执行程序入口的常见约定，单命令项目可放根目录;
- pkg: 部分项目约定放公共包，Go 工具不要求，简单项目不必照搬;

依据：[cmd/go 文档](https://pkg.go.dev/cmd/go#hdr-Internal_packages)、[Organizing a Go module](https://go.dev/doc/modules/layout)。

## 相关

- [Go 包名、导入路径与导入方式有什么区别？](./059-Go包名导入路径与导入方式有什么区别.md) — 导入语法与包名作用域
