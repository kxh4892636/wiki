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
- 宽高: width/height 默认只算内容区，padding 与 border 会撑大盒子;
- 背景: 默认铺到 border box，可调 background-clip;
- margin: 永远透明，常规流中相邻 margin 会合并;
- 总占位: 四层相加; 内联元素竖直 padding/margin 不推行盒但背景会溢出;
- 规范: 见 [CSS Box Model](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_box_model); DevTools 盒模型图看各层;

## 标准盒模型与怪异盒模型有什么区别？

| 项 | 标准盒模型 (`content-box`) | 怪异/替代盒模型 (`border-box`) |
| --- | --- | --- |
| width 含义 | 内容区宽度 | 边框外沿宽度 |
| 加 padding 后 | 盒子总宽变大 | 内容区被压缩 |
| 可见总宽 | width + padding + border | 等于 width（未超限时） |
| 默认值 | 是 | 否，需显式设置 |
| 适用 | 历史兼容默认值 | 尺寸可控的组件与栅格开发 |

- 数字示例: width 100px 加 padding 10px 与 border 2px，content-box 总宽 124px，border-box 仍 100px、内容区 76px;
- 下限: padding 与 border 之和超过 width 时内容区为 0，总宽仍撑到两者之和;
- 取舍: border-box 让 width 等于可见宽度，组件与栅格更可控，是多数项目的重置起点;
- 继承: box-sizing 不继承，统一 border-box 需在根或通配选择器重置;
- 注意: box-sizing 只改 width/height 的计量层，不改百分比基准;

## 尺寸与百分比怎么算？

- padding 百分比: 四向都取包含块的 inline size，top 也按宽算;
- margin 百分比: 同样取包含块的 inline size，不是高度;
- width 百分比: 相对包含块的 inline size，高度百分比要父级有确定高度;
- 约束: min-/max- 优先夹出区间，calc(100% - 24px) 混合流式与固定值;
- 验证: DevTools computed 核对实际百分比，注意父级 padding 与滚动条;
