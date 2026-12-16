---
id: 1ab2fcf8-97e2-4c3c-b3ff-0bf4589d7a92
anki: true
---

# Flex 布局的原理是什么, 如何用它实现两栏与三列布局？

## 常见问题

- 简述 Flex 布局的原理和使用场景
- flex 常用的属性有哪些？flex: 1 1 0 是什么意思？
- 如何使用 flex 实现两栏布局？
- CSS 实现两列布局
- CSS 实现三列布局
- 实现自适应两栏布局
- CSS 多列布局（multi-column）与 flex 有什么区别？

## Flex 布局的原理是什么？

![flex 容器: 主轴与交叉轴的起止点, 主尺寸与交叉尺寸](./images/flex-axes.jpg)

- 轴与布局: 主轴/交叉轴垂直; `flex-direction` 定主轴，换行每行独立，见 [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout/Basic_concepts_of_flexbox);
- 分配: 先按 `flex-basis` 定基准，再放大或收缩;
- 收缩: 正剩余按 `flex-grow` 分，负溢出按 shrink×basis;
- 对齐: `justify-content` 主轴，`align-items` 交叉轴;
- 覆盖: `align-self` 单独覆盖某个 item;
- 场景: 导航条、表单行、卡片列表、两栏三栏、垂直居中;

```mermaid
flowchart LR
  A[容器主轴长度] --> B[减去各项 flex-basis]
  B --> C{剩余空间}
  C -- 正 --> D[按 flex-grow 比例放大]
  C -- 负 --> E[按 flex-shrink 与 basis 收缩]
  D --> F[按 justify-content 分配]
  E --> F
```

## flex 常用属性有哪些, flex: 1 1 0 是什么意思？

- 容器: `display: flex` 建上下文，另有方向、换行、对齐、`gap`;
- item: `grow`、`shrink`、`basis`、`align-self`、`order`;
- 书写顺序: `flex: grow shrink basis`; `1 1 0` 基准归零;
- 常见坑: item 默认 `min-width: auto`，长文本需设 `min-width: 0`;
- 间距: 现代浏览器支持 `gap`，无需负 margin 做项间距;

| 简写 | 等价写法 | 效果 |
| --- | --- | --- |
| `flex: 1` | `1 1 0%` | 各 item 最终等宽，与内容多少无关 |
| `flex: auto` | `1 1 auto` | 先按内容定基准，再分剩余空间 |
| `flex: none` | `0 0 auto` | 不放大也不收缩 |
| `flex: 0 0 240px` | 同左 | 固定 240px，不参与伸缩 |

## 如何用 flex 实现两栏布局？

- 目标: 侧栏定宽，主区吃满剩余宽度;
- 写法: 侧栏 `flex:0 0 240px`，主区 `flex:1` 加 `min-width:0`;
- 方向: `order` 可调视觉顺序，但与键盘、读屏顺序不一致;
- 变体: 两侧定宽加中间 `flex: 1` 就是三栏;
- 等高: flex 默认拉伸 item，配 `min-height`;

```css
.layout { display: flex; gap: 8px; min-height: 100vh; }
.side { flex: 0 0 240px; }
.main { flex: 1; min-width: 0; }
```

## 如何实现两列与三列布局？

- 两列等宽: 两个 item 用 `flex:1 1 0` 加 `min-width:0`;
- 三列: 左右 `flex: 0 0 200px`，中间 `flex: 1`;
- 圣杯: 外层纵向 flex 排页眉、主体、页脚，主体内横向三栏;
- 替代: 浮动/绝对定位靠 margin 让位，要清浮动或定高;
- 选型: 一维用 flex，二维行列对齐用 grid;

## 多列布局与 flex 有什么区别？

- 本质: 多列切同一内容流; flex 排独立 item;
- 能力: `column-count`/`column-width` 定列数或列宽，另有间距分隔线;
- 防拆断: 卡片或图片加 `break-inside: avoid`;
- 选型: 正文分栏用多列，组件或卡片排布用 flex 或 grid;
