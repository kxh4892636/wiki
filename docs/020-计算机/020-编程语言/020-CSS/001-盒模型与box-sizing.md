---
id: def603fa-d801-4f63-bb66-96e165849d69
anki: true
---

# CSS 盒模型是什么, box-sizing 改变了什么？

## 常见问题

- 简述 CSS 盒模型
- 简述 box-sizing 属性的使用场景
- CSS 盒模型的百分比尺寸按什么基准计算？

## 概念索引

- 盒模型: 元素占位的四层结构;
- content box: 放内容的区域;
- padding box: 内边距与内容合并后的区域;
- border box: 边框围出的可见外沿;
- margin box: 外边距占住的外部空间;
- content-box 与 border-box: 两种 width 口径, 后者让尺寸可控;
- 百分比基准: width、padding、margin 百分比均相对包含块的行内宽度;

## 盒模型由哪几层组成？

```text
+-----------------------------+  margin box
|  +-----------------------+  |  border box
|  |  +-----------------+  |  |
|  |  |  +-----------+  |  |  |
|  |  |  |  content  |  |  |  |
|  |  |  +-----------+  |  |  |
|  |  |     padding     |  |  |
|  |  +-----------------+  |  |
|  |        border         |  |
|  +-----------------------+  |
|           margin            |
+-----------------------------+
```

- 四层由内到外: content → padding → border → margin;
- 背景范围: 背景默认铺到 border box (可由 `background-clip` 调整), margin 永远透明;
- 默认宽高: `width`/`height` 默认只量 content box, 加 padding 和 border 会撑大盒子;
- 总占位: 等于 content + padding + border + margin, 常规流中相邻 margin 还会合并;
- 内联元素例外: 竖直方向的 padding 与 margin 不推开行盒;
- 规范: 四层盒子的原始定义见 [CSS Box Model](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_box_model);

## 标准盒模型与怪异盒模型有什么区别？

| 项 | 标准盒模型 (`content-box`) | 怪异/替代盒模型 (`border-box`) |
| --- | --- | --- |
| width 的含义 | 内容区宽度 | 边框外沿宽度 |
| 加 padding 后 | 盒子总宽变大 | 内容区被压缩 |
| 可见总宽 | width + padding + border | 等于 width (未超限时) |
| 默认值 | 是 | 否, 需显式设置 |
| 适用 | 历史兼容默认值 | 尺寸可控的组件与栅格开发 |

```css
.a { box-sizing: content-box; width: 100px; padding: 10px; border: 2px solid; }
/* 实际总宽 124px */

.b { box-sizing: border-box; width: 100px; padding: 10px; border: 2px solid; }
/* 实际总宽 100px, 内容区 76px */
```

- 计算口径: border-box 下内容宽 = width - 左右 padding - 左右 border;
- 内容区下限: padding 与 border 之和超过 width 时, 内容区压到 0, 盒子总宽会被撑大到二者之和;

## box-sizing 的使用场景是什么？

- 全局重置: `:root` 设 `border-box`, 后代用 `inherit`, 伪元素一并覆盖;
- 百分比栅格: 50% 宽的两列各加 padding 也不会溢出容器;
- 表单控件: input 加 padding 后宽度仍等于设定值, 多控件容易对齐;
- 组件尺寸: 卡片、按钮的宽高是外部约定, 内部留白不该破坏它;
- 避免混用: 只给个别元素设会让两种模型共存, 一处漏写就错位;

```css
:root { box-sizing: border-box; }
*, ::before, ::after { box-sizing: inherit; }
```

- 选 `inherit` 而不是直接写 `border-box`: 局部想改回 `content-box` 时只需改一处;

## 尺寸与百分比怎么算？

- `width` 百分比: 相对 containing block 的 inline size;
- `padding` 百分比: 四个方向都取父元素 inline size, 与高度无关;
- `margin` 百分比: 同样取父元素 inline size, 常被误以为取高度;
- `min-`/`max-` 约束: 优先于 `width` 生效, 把尺寸夹到区间内;
- 混合单位: `calc(100% - 24px)` 让定宽与流式共存;

- 与 box-sizing 关系: `border-box` 只改变 width 覆盖的层, 不改变百分比参照基准;

```css
.side { width: calc(100% - 240px); padding: 4%; }
```