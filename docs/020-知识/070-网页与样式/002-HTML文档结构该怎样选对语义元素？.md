---
id: 9308f0ef-c5e3-4927-99fb-42a4b33f708e
anki: true
---

# HTML 文档结构该怎样选对语义元素？

## 常见问题

- HTML 文档的基本结构是什么？

一篇 HTML 文档先有正确的骨架，再用语义元素描述内容角色。语义不会自动带来某种样式，它的收益在于让机器、辅助技术和后来者都能读懂结构。

## 标准文档骨架包含什么？

- `<!DOCTYPE html>`: 触发标准模式，避免旧怪异模式差异;
- `html`: 根元素，用 `lang` 声明页面语言;

## head 与 body 各放什么？

- `head`: 放字符编码、标题、视口和资源引用;
- `body`: 放用户可见的页面内容;

```html
<!DOCTYPE html>
<html lang="zh-CN">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>页面标题</title>
  </head>
  <body>
    <main>正文</main>
  </body>
</html>
```

## 文档头部哪些声明会影响体验？

- `meta charset="utf-8"` 应尽早声明，避免乱码;
- `title` 给出具体页面名，标签页、书签和读屏都会用;
- `lang` 帮助读屏选发音、浏览器断词和翻译;

## 视口与缩放怎样设？

- `width=device-width, initial-scale=1` 对齐设备宽度;
- 不要用 `user-scalable=no` 禁止用户放大，保留缩放能力;

## 块级与行内元素有什么区别？

- 块级如 `div`、`p`，默认独占一行、可设宽高;
- 行内如 `span`、`a`，与文字同行，宽高通常不生效;

## display 能改变标签角色吗？

- CSS `display` 可以改变布局角色，标签默认值不是命运;
- 元素能包含什么由各自内容模型决定，不能只背“行内不包块”;

## div、span、br、hr 各负责什么？

- `div`: 无语义的块级容器，适合布局分组;
- `span`: 无语义的行内容器，适合给文字片段加钩子;

## br 与 hr 只负责换行和分隔吗？

- `br`: 只表示真实换行，如地址或诗句，不拿来拉间距;
- `hr`: 表示主题转换的段落级分隔，不只是画一条线;

## main、nav、header、footer 如何表达地标？

- `main`: 页面唯一的主要内容，每份可见文档至多一个;
- `nav`: 一组主要导航链接，多个导航区应各自可区分;
- `header`、`footer`: 可属于整页，也可属于某个文章或区块;

## aside 与地标用法有哪些边界？

- `aside`: 与主内容相关但可独立的补充内容，如注释或侧栏;
- [main 元素](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/main)直接映射地标，优先原生语义而非 ARIA;
- 地标太多会稀释导航价值，装饰性分组用 `div` 即可;

## article 与 section 怎么区分？

- `article`: 能独立分发或复用的完整内容，如帖子、卡片、评论;
- `section`: 按主题分组的一段内容，通常应有标题;

## 怎么判断该用 article 还是 section？

```mermaid
flowchart TD
  A["要标记一块内容"] --> B{"能独立分发或复用？"}
  B -->|"是"| C["article"]
  B -->|"否"| D{"只是按主题分组？"}
  D -->|"是"| E["section，配标题"]
  D -->|"否"| F["div 只做布局容器"]
```

读图：先问内容能否独立成立，再问是否为有标题的主题分组，都不满足才退回无语义的 `div`。

- 单独拿出去仍成立用 `article`，只是某主题章节用 `section`;
- 只为套样式就用 `div`，不要把每个块都叫 `section`;

## 标题和段落怎样组织才清楚？

- `h1` 到 `h6` 表示标题层级，不是字号快捷键;
- 每页通常一个描述主主题的 `h1`，再按层级下分;

## 标题层级与段落有哪些规范？

- 多 `h1` 并非一律非法，但不推荐且别用嵌套绕过层级;
- 正文用 `p`，源码换行不等于新段落;
