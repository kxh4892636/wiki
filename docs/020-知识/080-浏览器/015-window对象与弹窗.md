---
id: 3397f921-dd24-441d-a7b6-5bdcc1b5627c
anki: true
---


# window 对象能做什么，弹窗为什么会被拦截？

## 常见问题

- window 对象有哪些常用成员？
- window.open 为什么会被拦截？
- 内置对话框有什么代价？

window 是浏览器当前窗口的全局对象，既是脚本全局作用域，也提供窗口、视口、对话框和弹窗 API。很多能力受用户手势和浏览器策略限制。

```mermaid
sequenceDiagram
    participant U as 用户
    participant P as 业务页面
    participant W as 新窗口
    U->>P: 点击按钮
    P->>W: 在点击回调里同步调用 window.open
    alt 允许打开
        W-->>P: 返回窗口引用
        P->>W: 同源可写文档，跨源用 postMessage
    else 被拦截
        W-->>P: 返回 null
    end
```

读图要点：打开动作要发生在用户手势的同步调用栈中，先等异步请求再 open 常被拦截；加 noopener 时即使成功也只返回 null。

## window、self、parent、top 是什么关系？

- self: 指向当前窗口自身;
- parent 与 top: 父窗口与最顶层窗口;
- 顶层页面: 三者都指向同一个窗口;

window.self === window 恒成立；在 iframe 里 parent 是外层窗口，top 一直指到最顶层。

## 窗口尺寸与位置有哪些成员？

- 视口: innerWidth、innerHeight 描述页面可视区域;
- 外部几何: outerWidth 与 screenLeft 等描述窗口外部特征;
- 像素比: devicePixelRatio 给物理像素与 CSS 像素的比值;

moveTo、resizeTo 等移动缩放方法受防滥用策略限制，通常只在脚本打开的独立小窗上有效，不能当可靠能力。

## 三个内置对话框各自返回什么？

| 方法 | 界面 | 确定时返回 | 取消时返回 |
| --- | --- | --- | --- |
| alert | 提示文本与确定 | undefined | 无取消按钮 |
| confirm | 提示与确定/取消 | true | false |
| prompt | 提示、输入框与确定/取消 | 输入的字符串 | null |

- 模态: 对话框打开时脚本暂停，页面不能交互;
- 代价: 外观位置不可控，生产界面用自建弹层或 dialog;

例：prompt 用户输入空字符串再点确定，返回空字符串而不是 null；点取消才返回 null。所以应判断 `name === null`，不要写成 `if (!name)`，否则空输入会被当成取消。

## window.open 为什么会被拦截？

- 前提: 必须在点击等瞬时用户激活中调用;
- 拦截: 不在手势中或超时会被拦截，返回 null;
- 写法: 先同步开窗口，再加载内容，别等请求结束才 open;

见 [MDN window.open](https://developer.mozilla.org/en-US/docs/Web/API/Window/open)。现代浏览器要求每次调用都对应直接用户输入。

## window.open 的参数与 opener 怎样用？

- 返回: 成功时拿到新窗口引用，可导航或操作同源文档;
- 反向引用: 子窗口通过 opener 指向来源，跨源只剩有限能力;
- 安全: 不需要反向引用就加 noopener，此时返回 null;

用 popup 等窗口特性可请求独立小窗，但界面由浏览器决定。见 [MDN opener](https://developer.mozilla.org/en-US/docs/Web/API/Window/opener)。

## window.close 与焦点控制有什么限制？

- 关闭: 通常只能关由脚本打开的窗口，不能随意关用户标签页;
- 状态: 用户可能随时关窗，操作前先检查 closed;
- 焦点: 聚焦和移动窗口受用户手势与浏览器策略限制;

见 [MDN window.close](https://developer.mozilla.org/en-US/docs/Web/API/Window/close)。不要设计依赖强行聚焦或移动窗口的流程。

## 为什么生产环境少用内置对话框和弹窗？

- 体验: 阻塞脚本与页面交互，样式和位置不可控;
- 弹窗: 易被拦截，移动端体验差;
- 替代: 用页内模态或新标签链接；必须弹窗时明确目标源并用 noopener;

