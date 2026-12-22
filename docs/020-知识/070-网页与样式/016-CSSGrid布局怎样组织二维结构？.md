---
id: 4cb9fa55-8213-4585-b00d-871ae75253cd
anki: true
---

# CSS Grid 布局怎样组织二维结构？

## 常见问题

- Grid 与 Flex 有什么区别，什么时候用 Grid？

- fr、repeat()、minmax()、auto-fit 和 auto-fill 怎么理解？

- 怎样用网格线或网格区域放置元素？

Grid 先把容器划成行、列与网格线，再把子项放进格子或跨格。它擅长二维对齐和区域布局；真正要读懂的是轨道如何取尺寸、子项放在哪、内容太宽时谁有权把轨道撑开。

## Grid 的基本模型是什么？

- `display: grid` 让直接子项成为 grid item;
- `grid-template-*` 定义显式行列轨道;
- 轨道之间自动编号，放置子项时用线号或名称定位;

## 隐式轨道和 gap 怎样工作？

- 子项超出显式网格时生成隐式轨道，用 `grid-auto-*` 定大小;
- `gap` 设行列间距，不占首尾;

## fr 与 auto 怎样参与轨道尺寸分配？

- `fr`: 类似按比例分配剩余空间，可写 `1fr 2fr`;
- 先满足 px、百分比等非弹性轨道，再分剩余给 fr;
- `auto`: 更依内容或可用空间，可被内容撑到合适大小;

算例：假设内容最小尺寸不设下限，容器内容宽 600px、两列间 `gap: 20px`，可供分配的剩 580px；`1fr 2fr` 分别得约 193.33px 与 386.67px。

## 1fr 为什么会撑宽，minmax 怎么选？

- 裸 `1fr` 最小值通常不低于内容最小尺寸，长内容会撑宽列;
- `minmax(0, 1fr)` 允许列缩到 0 后换行或滚动;
- `minmax(auto, 1fr)` 保留内容最小约束，避免内容被挤压;

## repeat()、minmax() 怎样生成响应式轨道？

- `repeat()` 重复轨道列表，次数可为整数或自动填充;
- `minmax()` 给轨道最小与最大边界;
- `auto-fill` 保留空的重复轨道;

## auto-fit 与响应式卡片配方是什么？

- `auto-fit` 折叠空轨道，把空间让给有内容的轨道;
- `repeat(auto-fit, minmax(min(100%, 240px), 1fr))` 让卡片自动换列;

```css
.cards {
  display: grid;
  gap: 16px;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 240px), 1fr));
}
```

## 怎样按网格线和跨度摆放子项？

- `grid-column: 2 / 4` 表示占第 2 到第 4 条线之间;
- `-1` 指最后一条线，`1 / -1` 可横跨全部列;
- `span 2` 让子项从自动位置横跨两列;

## 自动放置与 dense 有什么顺序风险？

- `grid-row`: 同样可写起止或 span，控制纵向占位;
- 未定位子项按顺序自动填格，`grid-auto-flow` 调方向;
- `dense` 会回填早先空位，视觉顺序可能偏离 DOM;

## grid-template-areas 怎样画出页面区域？

- 每行一个带引号字符串，字符串内用空格分列;
- 同名单元格连成一个矩形就是一个区域，如 `header`、`sidebar`;
- 用 `.` 表示不命名的格子，每行部分数要能对齐成规则网格;

## grid-area 放置和简写顺序是什么？

- 子项写 `grid-area: header` 即可进入对应区域，改模板就能重排;
- `grid-area: row-start / column-start / row-end / column-end`;

```css
.page {
  display: grid;
  grid-template-columns: 200px 1fr;
  grid-template-areas: "side head" "side main";
}
.head { grid-area: head; }
.side { grid-area: side; }
.main { grid-area: main; }
```

## 轨道内对齐与重叠怎样控制？

- `justify-items`、`align-items` 管子项在格内对齐;
- `justify-content`、`align-content` 管整个网格的分布;
- `justify-self`、`align-self` 覆盖自身在格子里的位置;

## 多重叠放和网格线有哪些边界？

- 多个子项可放进同一格，用 `z-index` 控制叠放，做徽标或叠图;
- 网格线只是布局线，不生成可见元素，也不需要额外包装每一行;

## 子网格与 Flex 怎样分工？

- 嵌套网格设 `grid-template-columns: subgrid` 可复用父网格轨道并对齐;
- [MDN Subgrid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout/Subgrid)记录其自 2023 年 9 月广泛可用，旧环境需回退;
- Flex 排一维，项目大小更自主;

## Grid 适合什么，数据表还该用它吗？

- Grid 适合同时对齐行列、跨格与命名区域;
- Grid 适合布局而不是表达有行列标题的数据表，数据关系仍用 HTML 表格;
