---
id: e61c429a-3cbd-4180-87ff-777c11a679ec
anki: true
---

# 错误边界与 Suspense 如何分别处理“失败”和“等待”？

## 常见问题

- Suspense 的 fallback 和错误提示有什么区别？
- use 读取 Promise 为什么不能每次渲染都新建 Promise？

## 错误边界拾取哪类错误？

- 职责: 捕获后代渲染错误并显示后备界面;
- 粒度: 按用户能理解的恢复区域设置边界;
- 限制: 事件处理器、定时器与普通异步回调不受它保护;

## Action 与 use 的错误呢？

- use 拒绝: 所读 Promise 被拒绝时交给最近错误边界;
- Action: Transition Action 中抛错也可交给边界;
- 区别: Suspense 只管等待，不负责错误提示;

## Suspense 何时显示 fallback？

- 触发: 后代读取尚未就绪的受支持资源时挂起;
- 来源: lazy 组件、use 读取的缓存 Promise、框架数据集成;
- 不触发: Effect 或事件处理器里的普通 fetch;

## lazy 怎样按需加载组件代码？

- 契约: lazy(load) 包装组件，首次尝试渲染才加载代码;
- 缓存: React 缓存加载 Promise 与结果，重渲染不重复加载;
- 声明: 放模块顶层；写在组件体会反复产生新类型并重置状态;
- 等待与失败: Suspense 显示 fallback；失败交错误边界，不一直转圈;
- 取舍: 按用户路径拆大面板；太细增加请求与占位，路由可联合预加载;

## Suspense 边界怎样排布？

- 同边界: 一部分挂起，整个内容区都显示 fallback;
- 嵌套: 外层可先显示，内层继续等待;
- 设计: 按用户可理解的区域划分，不按文件机械拆分;

```mermaid
flowchart TD
  R["错误边界：包住结果区域"] --> S["Suspense：加载中显示 fallback"]
  S --> D{"资源状态"}
  D -->|"等待中"| F["显示加载骨架"]
  D -->|"成功"| C["渲染真实内容"]
  D -->|"拒绝或抛错"| E["交给外层错误边界，显示错误界面"]
```

读图: Suspense 只处理“还没好”的等待态；失败要从等待边界向外交给错误边界。

## fallback 自己再挂起怎么办？

- 规则: 当前边界不能接自己的 fallback，由外层接管;
- 服务端: 若无外层，可能要等它就绪才能输出外壳;
- 识别: fallback 应轻量、可靠，能同步产出;

## use 如何读取 Promise 与 Context？

- Promise: use(promise) 挂起至完成，失败交给错误边界;
- 稳定: Promise 必须来自缓存或 props，不能每次渲染新建;
- Context: use(Context) 读取最近 Provider 的值;
- 差异: use 可在条件分支读 Context；服务端组件暂不支持;
- 条件: use 可在条件中调用，但须在组件或 Hook 内;

```tsx
const messagePromise = fetch("/api/message").then((r) => r.json());
// 在模块层或父级只创建一次 Promise，再通过 props 传入

function Message({ promise }) {
  const message = use(promise);
  return <p>{message.text}</p>;
}

function Page() {
  return (
    <Suspense fallback={<p>加载中……</p>}>
      <Message promise={messagePromise} />
    </Suspense>
  );
}
```

读例: 同一个 Promise 被缓存复用，组件重试时读到同一个结果；若每次渲染新建 Promise，重试会重新挂起，像永远加载不完。

## 怎样在 RSC 中处理浏览器专属内容？

- 约定: React 19.3 提供 `use(browser())` 标记只在浏览器有意义的内容;
- 要求: 在 Client Component 调用，服务端由最近 Suspense 保留 fallback;
- 限制: 无 Suspense 时服务端渲染失败，见 [19.3 发布说明](https://react.dev/blog/2026/09/09/react-19-3);
- 兼容: 旧版本没有该 API，升级前核对实际导出;

## 重试时应恢复什么？

- 重置: 重新发起资源并清空对应错误状态;
- 换实体: 用业务 ID 做 key 重建边界;
- 提示: 面向用户给行动建议，堆栈写日志;

出处: React [Suspense](https://react.dev/reference/react/Suspense)、[use](https://react.dev/reference/react/use)、[lazy](https://react.dev/reference/react/lazy)、[错误边界](https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary) 与 [browser](https://react.dev/reference/react-dom/browser)。
