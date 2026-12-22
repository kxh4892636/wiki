---
id: bf19448e-2514-400b-acd0-c71eb820efbf
anki: true
---

# React Router 怎样把 URL 变成界面，守卫为何不能代替鉴权？

## 常见问题

- React Router 怎样把 URL 映射为嵌套界面？
- 前端路由守卫能代替服务端鉴权吗？

## 有哪几种使用模式？

- 声明式: 用 BrowserRouter、Routes 与 Route;
- 数据路由: createBrowserRouter 配合 loader/action;
- 框架模式: Vite 插件管路由模块、分包与渲染策略;
- 提醒: 不同模式 API 不能混用，下文以声明式为主;

## Router 组件怎样选？

- BrowserRouter: History 路径，需服务器回退到入口 HTML;
- HashRouter: 路径在 hash，无需服务端逐路径回退;
- MemoryRouter: 历史栈放内存，用于测试或无地址栏;
- StaticRouter: 按请求 location 输出，不做客户端导航;

## 怎样定义嵌套路由？

- path/element: Route 给路径与界面；:id、* 匹配动态段;
- 布局: 父路由渲染 Outlet，子路由才出现在该位置;
- index: 表示父路径本身的默认内容，不再写 path;

```mermaid
flowchart LR
  U["地址 /dashboard/messages"] --> M["匹配链：Dashboard 布局 → Messages"]
  M --> L["DashboardLayout 渲染外壳与 Outlet"]
  L --> O["Outlet 位置渲染 Messages"]
```

读图: 父路由提供持久外壳，子路由只替换 Outlet 位置；访问 `/dashboard` 时由 index 路由提供默认子界面。

## 路由对象与 JSX 怎么选？

- useRoutes: 接收对象数组并返回元素，仍需 Router 上下文;
- 对应: path、element、children 与 Route 嵌套同义;
- 取舍: 选团队更易维护的表达，不必两套并写;

## Link、NavLink 与 useNavigate 怎么分工？

- Link: 真实 href 加客户端导航，保留新标签与复制链接;
- NavLink: 提供 isActive 等状态定制当前项样式;
- useNavigate: 登录等事件后跳转；replace 可跳过中间页后退;

## 怎样读取位置与参数？

- useLocation: 读 pathname、search、hash 与 state;
- useParams/useSearchParams: 读路径与查询，别手工拼 URL;
- 原则: URL 本身就是状态，不必存副本再同步;

## matchRoutes 能做什么？

- 作用: 用路由配置与 location 求匹配链和元数据;
- 场景: 面包屑、页面标题、独立导航判断;
- 边界: 匹配本身不执行鉴权，也不加载数据;

## 前端守卫怎样写？

- 等待: 检查完成前显示检查中，别把未加载当未登录;
- 跳转: 未登录时跳登录页，可记录允许的站内返回位置;
- 边界: 守卫只控制界面，服务端接口仍须独立鉴权;

```jsx
function RequireAuth({ children }) {
  const { user, loading } = useSession();
  if (loading) return <p>检查登录状态……</p>;
  if (!user) return <Navigate to="/login" replace />;
  return children;
}
```

读例: `loading` 为真时先显示检查中，不能把“还没查到”当成“未登录”；未登录只控制界面跳转，接口仍由服务端独立鉴权。

## 数据路由与框架模式注意什么？

- loader/action: 可提前加载或提交，但数据接口仍要授权;
- 组织: 路由负责位置、布局与入口，业务组件收明确数据;
- 避免: 把路由状态扩散到所有底层组件;

## 手写路由最小模型看什么？

- 外部订阅: 监听 popstate；pushState 后要主动通知订阅者;
- Link: 保留 href，只接管未阻止的同源普通左键点击;
- 边界: 只匹配 pathname 的模型不能直接上生产;

出处: React Router [官方文档](https://reactrouter.com/) 与 [v8 发布说明](https://remix.run/blog/react-router-v8)。
