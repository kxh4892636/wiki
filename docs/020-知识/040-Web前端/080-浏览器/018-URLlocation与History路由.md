---
id: bc5fd97a-9764-46cc-9316-efe0ba9971c8
anki: true
---


# URL、location 与 History API 怎样配合路由？

## 常见问题

- URL 对象与 location 有什么区别？
- pushState 和 hash 路由有什么不同？

URL 用于解析和拼接地址，location 代表当前文档的地址并触发导航，History API 则允许脚本修改会话历史而不刷新页面。

```mermaid
sequenceDiagram
    participant U as 用户
    participant A as 单页应用
    participant H as 会话历史
    U->>A: 点击站内链接
    A->>H: pushState 改地址并存 state
    A->>A: 自己渲染新视图，不触发 popstate
    U->>H: 按浏览器后退
    H-->>A: popstate 事件
    A->>A: 读 location 与 event.state 恢复视图
```

读图要点：pushState 只是登记历史条目和地址，界面切换要应用自己做；前进后退时才由 popstate 通知恢复。

## URL 对象怎样解析与拼接？

- 构造: 传入地址与可选基准，能解析相对地址;
- 改组件: 改路径或查询只改对象，不会导航;
- 查询参数: searchParams 可增删改查多个键值;

见 [MDN URL](https://developer.mozilla.org/en-US/docs/Web/API/URL)。URL 构造器会自动对路径和参数做百分号编码，非法地址会抛 TypeError；searchParams 提供 get、set、append、delete 等方法。

例：当前地址是 `https://example.com/list?page=1&tag=a`，执行 `url.searchParams.append("tag", "b")` 后查询串变成 `page=1&tag=a&tag=b`，get 读到 a，getAll 得到两项；此时页面还没有导航，赋给 location.href 才会跳转。

## URLSearchParams 与字符串编码要注意什么？

- 重复键: get 取首个，getAll 取全部;
- 编码规则: 序列化时空格会变成加号;
- 手拼: 每个参数值都要单独编码;

见 [MDN URLSearchParams](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams)与 [encodeURIComponent](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURIComponent)。手拼时参数值用 encodeURIComponent，整条 URL 才用 encodeURI；否则用户名里的 & 会多加一个参数。

## location 与 URL 是什么关系？

- 绑定: location 对应当前文档，赋值即导航;
- 纯值: URL 对象怎么改都不影响页面;

| 方法 | 行为 |
| --- | --- |
| assign | 加载新文档并新增历史条目 |
| replace | 用新文档替换当前条目 |
| reload | 重新加载当前文档 |

```js
const url = new URL(location.href);
url.searchParams.set("page", "2");
location.href = url; // 自动转成字符串再导航
```

见 [MDN Location](https://developer.mozilla.org/en-US/docs/Web/API/Location)。URL 里的用户名和密码会出现在日志与历史里，不要把凭据拼进地址。

## History API 怎样做无刷新路由？

- 新增: pushState 改地址并新增历史，不刷新页面;
- 替换: replaceState 替换当前条目，不改历史长度;
- 限制: 地址必须同源，状态必须可序列化;

见 [MDN pushState](https://developer.mozilla.org/en-US/docs/Web/API/History/pushState)。浏览器不会在调用后请求新 URL，但用户刷新或重启后可能去加载它，所以服务端必须把深层路由回退到入口 HTML，否则会 404。

## 为什么 pushState 后收不到事件？

| 动作 | popstate | hashchange |
| --- | --- | --- |
| pushState、replaceState | 不触发 | 不触发 |
| 前进、后退或 history.go | 触发 | 片段确实变化时触发 |
| 点击锚点改变片段 | 可能伴随触发 | 触发 |

- 处理: 改完自己渲染，回退时按地址恢复视图;

见 [MDN popstate](https://developer.mozilla.org/en-US/docs/Web/API/Window/popstate_event)与 [hashchange](https://developer.mozilla.org/en-US/docs/Web/API/Window/hashchange_event)。

## popstate 状态怎样恢复？

- 数据: history.state 保存当前条目的状态;
- 时机: popstate 触发时地址已经更新;
- 滚动: 可关闭自动恢复，改为自行管理位置;

状态对象可能写不进磁盘或被浏览器裁剪，地址才是可靠入口；刷新后应能只靠 URL 还原页面。history.scrollRestoration 设为 manual 可接管滚动恢复。

## navigator 与 screen 能提供什么？

- 能力查询: navigator 是浏览器信息入口;
- 注意: userAgent 被缩减且可伪造，别依赖它;
- screen: 显示器尺寸不等于浏览器视口大小;

见 [MDN userAgent](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/userAgent)与 [screen](https://developer.mozilla.org/en-US/docs/Web/API/Screen)。优先检测具体功能是否存在，而不是按 UA 分支。
