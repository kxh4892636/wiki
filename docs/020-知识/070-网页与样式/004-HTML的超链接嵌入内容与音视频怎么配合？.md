---
id: 03fa5850-bd9e-41ce-88e2-0bd9087a67e0
anki: true
---

# HTML 的超链接、嵌入内容与音视频怎么配合？

## 常见问题

- src 和 href 有什么区别？

- a 与 link 的 href 都会延迟加载吗？

- 音视频怎样提供字幕和兼容格式？

链接是告诉浏览器“去哪”，嵌入是把别处资源当成当前文档的一部分。两者都可能联网，所以不要用“是否立即下载”来区分；先看元素在文档里扮演什么关系。

## href 与 src 的语义差在哪？

```mermaid
flowchart LR
  subgraph REF["href：引用关系"]
    L["link href 样式表"] -->|"立即取回并阻塞渲染"| CSS["CSS 资源"]
    A["a href 目标页"] -->|"用户激活后导航"| P["新页面"]
  end
  subgraph SRC["src：嵌入或替换当前位置"]
    I["img、iframe 的 src"] -->|"取回并放入当前文档"| D["图片或嵌套文档"]
  end
```

读图：`href` 表达引用关系，可能立即取样式，也可能等用户点击才导航；`src` 把资源嵌入当前位置，但加载时机仍由元素决定。

- `href` 指向目标资源引用，如 a、link;
- `src` 用资源替换或嵌入当前位置，如 img、iframe;

## href 一定不会立即加载资源吗？

- stylesheet 链接的 href 会取回 CSS 并阻塞渲染;
- `<a href>` 通常等用户激活才导航，不预先下载目标页;

## a 超链接有哪些使用边界？

- 链接文字应说明目的地或动作，别只写“点这里”;
- `mailto:`、`tel:` 交给对应处理程序，参数要编码;

## 新窗口和键盘激活要注意什么？

- `target="_blank"` 可开新页，但应让用户预期;
- 用 `a` 就要能通过键盘激活，别用点击监听伪装成按钮;

## link 除了样式表还能表达什么？

- stylesheet 关联 CSS，是渲染前重点资源;
- icon 引用站点图标，可给尺寸与 MIME 提示;
- preload 提前取资源，提示错类型会浪费带宽;

## iframe、object、embed 怎么选？

- `iframe`: 嵌入另一份浏览上下文，如地图、支付页、视频;
- 给 `iframe` 写清 `title`，说明其中内容;

## 嵌入内容怎样隔离并兼容旧方式？

- `sandbox` 限制脚本、表单、弹窗等能力，按需逐步开放;
- object、embed 是历史通用嵌入，现代优先具体元素;

## audio 与 video 怎样兼容不同浏览器？

- `controls` 显示控件，`muted` 静音，`loop` 循环;
- `video`: 还可用 `poster` 给封面，`width`、`height` 减布局跳动;
- 标签内放多个 `<source src type>`，浏览器选第一个能播的;

## 音视频如何降级，为何不能随意自动播放？

- 标签内末尾放普通文本，兼容不支持的客户端;
- 带声音通常被拦截，[Mozilla 指南](https://developer.mozilla.org/en-US/docs/Web/Media/Guides/Autoplay)建议静音或等交互;

## track 怎样提供字幕与说明？

- `track`: 放在 `audio` 或 `video` 内，`src` 指向 WebVTT 文件;
- `kind="subtitles"`: 语言翻译或对白转写;
- captions 还包括音效与说话人，服务听障或静音观看;

## track 还有哪些类型、属性和限制？

- `descriptions` 描述画面，`chapters` 章节，`metadata` 供脚本;
- `srclang` 标语言，`label` 菜单名，`default` 设默认轨道;
- [音轨支持](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/track)因浏览器而异，字幕也要可关闭;

```html
<video controls>
  <source src="demo.webm" type="video/webm">
  <track kind="captions" src="captions.vtt" srclang="zh" label="中文">
</video>
```

对照例：captions 补音效与说话人，label 是菜单名；WebVTT 需另提供。
