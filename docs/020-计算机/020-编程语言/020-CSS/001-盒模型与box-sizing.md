---
id: def603fa-d801-4f63-bb66-96e165849d69
anki: true
---

# CSS 盒模型是什么, box-sizing 改变了什么？

## 常见问题

- 简述 CSS 盒模型
- 简述 box-sizing 属性的使用场景
- CSS 盒模型的百分比尺寸按什么基准计算？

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

- 四层: content、padding、border、margin;
- 宽高: `width`/`height` 默认只算内容区，padding/border 撑大;
- 背景: 默认铺到 border box，可调 `background-clip`;
- margin: 永远透明，常规流中相邻 margin 会合并;
- 总占位: 四层相加; 内联元素竖直 padding/margin 不推行盒但背景溢出;
- 规范: 见 [CSS Box Model](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_box_model); DevTools 盒模型图看各层;

## 标准盒模型与怪异盒模型有什么区别？

| 项 | 标准盒模型 (`content-box`) | 怪异/替代盒模型 (`border-box`) |
| --- | --- | --- |
| width 含义 | 内容区宽度 | 边框外沿宽度 |
| 加 padding 后 | 盒子总宽变大 | 内容区被压缩 |
| 可见总宽 | width + padding + border | 等于 width（未超限时） |
| 默认值 | 是 | 否，需显式设置 |
| 适用 | 历史兼容默认值 | 尺寸可控的组件与栅格开发 |

```css
.a { box-sizing: content-box; width: 100px; padding: 10px; border: 2px solid; }
/* 实际总宽 124px */

.b { box-sizing: border-box; width: 100px; padding: 10px; border: 2px solid; }
/* 实际总宽 100px, 内容区 76px */
```

- 计算: border-box 内容宽 = width 减内边距与边框;
- 下限: padding+border 超 width 时内容区为 0，总宽撑到两者之和;
- 取舍: border-box 让 width 等于可见宽度，组件更可控;
- 注意: `box-sizing` 只改 width/height 层，不改百分比基准;

## 尺寸与百分比怎么算？

- `padding` 百分比: 四向取父 inline size，top 也按宽算;
- `margin` 百分比: 同样取父 inline size，不是高度;
- `width` 百分比: 相对包含块的 inline size;
- 约束: min-/max- 优先夹区间; `calc(100% - 24px)` 混合流式;

```css
.side { width: calc(100% - 240px); padding: 4%; }
```

- 验证: DevTools computed 核对百分比，注意父 padding/滚动条;
