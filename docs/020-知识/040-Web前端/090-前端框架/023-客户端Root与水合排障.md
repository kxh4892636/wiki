---
id: 679bdda7-a226-4231-b543-0ee4bbd4ef09
anki: true
---

# 客户端 root 与水合为何会出错，怎样排查？

## 常见问题

- 什么是水合（Hydration），为什么容易出错？
- createRoot 与 hydrateRoot 有什么区别？

## createRoot 与 hydrateRoot 差在哪？

- createRoot: 浏览器从零生成首屏 DOM;
- hydrateRoot: 接管服务端 HTML，绑定事件并建立客户端初始状态;
- 共同: 两者都要执行客户端 React;

## root.render 与 unmount 有什么语义？

- 再次 render: 更新同一 root，能匹配的组件保留 state;
- 不等同: 不是重建整个应用，下一行也不保证 Effect 已跑;
- 卸载: root.unmount 清理组件、Effect 与事件，已卸载不能再 render;

## 启动时有哪些注意？

- 容器: 目标节点已解析，客户端 JS 已执行;
- 水合前: 不要先调 createRoot 或 root.render，否则会清掉服务端内容;
- 多 root: 各自用不同 identifierPrefix 防 useId 冲突;
- 一致: 同一应用的服务端与客户端用相同前缀;

## 水合不匹配是什么？

- 定义: 客户端首次渲染输出与服务端 HTML 不一致;
- 后果: React 告警，并可能丢弃服务端 DOM 重新渲染;
- 常见源: 时间、随机数、语言、主题、错误分支或不同数据;

```mermaid
sequenceDiagram
  participant S as 服务端渲染
  participant H as 首屏 HTML
  participant C as 浏览器 hydrateRoot
  S->>H: 输出占位文本
  H-->>C: 先显示静态首屏
  C->>C: 首次渲染也输出占位，内容匹配
  Note over C: 水合完成，绑定事件
  C->>C: useEffect 读取当前时间并 setState
  C->>H: 只更新时间文本为真实时间
  Note over S,H: 若首屏直接输出当前时间，两端不一致会告警或重渲染
```

读图: 首次输出必须两端一致；浏览器专属的真实时间放到水合后的 Effect 再产生。

## 怎样让首次输出一致？

- 确定: 服务端与客户端首次都输出同一占位或初始状态;
- 延后: 浏览器专属数据放 Effect，或水合后再更新;
- 环境错误: 首次渲染访问 window、document、localStorage 会报错;

## 怎样处理纯浏览器内容？

- 新 API: React 19.3 的 use(browser()) 可在服务端挂起该组件;
- 要求: 组件须是 Client Component，服务端最近 Suspense 输出 fallback;
- 兼容: 旧版本可先用挂载标记，升级前核对实际导出;

```jsx
function Clock() {
  const [now, setNow] = useState("--:--:--");
  useEffect(() => {
    setNow(new Date().toLocaleTimeString());
  }, []);
  return <time>{now}</time>;
}
```

读例: 服务端与客户端首次都渲染 `--:--:--`，不会因时区不同而不匹配；水合完成后 Effect 才换成真实本地时间。

## 水合告警怎样排查？

- 先查差异: 服务器与浏览器的时区、语言、存储或扩展注入;
- 无痕窗口: 个别告警先排除浏览器扩展改写 DOM;
- 数据: 首屏 props 应一致，服务端取好的数据随 HTML 安全传递;

## 测试与观察用什么？

- 告警: 开发模式控制台会指出不匹配位置;
- 回调: hydrateRoot 的 onRecoverableError 可记录可恢复错误;
- 禁止: 不用抑制属性或跳过水合来掩盖结构差异;

出处: React [hydrateRoot](https://react.dev/reference/react-dom/client/hydrateRoot)、[createRoot](https://react.dev/reference/react-dom/client/createRoot) 与 [browser](https://react.dev/reference/react-dom/browser)。
