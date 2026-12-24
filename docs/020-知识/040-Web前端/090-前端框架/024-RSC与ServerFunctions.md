---
id: f1d2c517-7f0b-4d11-8c27-4d5aa77095d0
anki: true
---

# 服务端组件与 Server Function 怎样改变 React 的边界？

## 常见问题

- Server Components 和 SSR 是一回事吗？
- Server Function 为什么仍需鉴权与校验？

## Server Component 在哪里执行？

- 环境: 与客户端分开的服务器环境，可在构建期或请求时运行;
- 能力: 可直接读数据库或文件，并支持 async/await;
- 产出: 与客户端组件组合的 React 结果;

## 为什么 RSC 不等于 SSR？

- RSC: 决定组件在哪运行、哪些代码发到客户端;
- SSR: 把 React 输出转成初始 HTML;
- 组合: 两者可同时用，客户端组件也会被服务端预渲染成 HTML;

## 哪些能力不能放 Server Component？

- 状态与事件: 不能用 useState、useEffect 或事件回调;
- 浏览器对象: 没有 window、document 与 DOM ref;
- 边界: 需要交互或浏览器能力时交给 Client Component;

## 服务端与客户端怎样组合？

- 服务端父级: 可渲染客户端组件，并传可序列化数据;
- children: 服务端 JSX 可传入客户端容器;
- 导入: 客户端模块不能直接导入依赖数据库的服务端组件;

```mermaid
flowchart LR
  subgraph SRV["服务端环境（构建期或请求时）"]
    DB["数据库或文件"] --> SC["Server Component：取数与渲染"]
    SF["Server Function：鉴权与写库"]
  end
  subgraph CLI["浏览器"]
    CC["Client Component：状态、事件、Effect"]
  end
  SC -->|"可序列化 UI 描述与 props"| CC
  CC -->|"远程调用：可序列化参数"| SF
  SF -->|"公开结果"| CC
```

读图: Server Component 在服务端准备数据与 UI 描述，交互交给客户端；写操作跨越网络到 Server Function，两端只传可序列化值。

## use client 与 use server 各标记什么？

- use client: 标记客户端模块边界，依赖也进入客户端;
- use server: 标记客户端可远程调用的服务端函数;
- 提醒: use client 不等于跳过 SSR;

## 19.3 对 RSC 使用 Context 有什么变化？

- 新能力: Server Component 可直接渲染客户端模块的 Context;
- 限制: Server Components 仍不能自己 createContext;
- 依据: React 19.3 发布说明，见 [19.3](https://react.dev/blog/2026/09/09/react-19-3);

## 怎样缩小客户端边界？

- 位置: 把 use client 放在真正需要交互的叶入口;
- 避免: 给页面最高层盲目加指令会扩大包体;
- 安全: 指令不自动清理敏感字段，跨边界前要选择可公开数据;

## 跨边界能传哪些值？

- 可传数据: 基本值、Date/Map/Set、Promise 等可序列化值;
- JSX 内容: JSX 可作为 UI 内容或 children 传递，但不作为 Server Function 的调用参数;
- 不可传: 普通函数、DOM 节点、自定义类实例不能作为普通数据;
- 注意: 可序列化不等于只能 JSON.stringify;

## Server Function 与 Action 是什么关系？

- 定义: 客户端可调用的服务端异步函数;
- Action: 被用作 action 时才称 Server Action;
- 边界: 不是所有 Server Function 都是 Action;

## 为什么每次都要鉴权与校验？

- 输入不可信: 客户端可构造任意参数，隐藏按钮不是授权;
- 做法: 函数内部验证当前用户、对象权限与参数;
- 输出: 只返回允许公开的字段，不泄露完整数据库对象;

```js
"use server";

export async function rename(formData) {
  const user = await currentUser(); // 从会话确认身份，不信任客户端传来的 userId
  const name = String(formData.get("name") ?? "").trim();
  if (!name) throw new Error("姓名不能为空");
  await db.users.update({ where: { id: user.id }, data: { name } });
  return { ok: true };
}
```

读例: 客户端可以构造任意参数，所以身份从会话取、参数在函数内校验，返回也只给允许公开的结果。

## cache 在服务端缓存什么？

- 作用: cache(fn) 让同参数调用共享结果;
- 范围: 每次服务端请求独立，不是跨用户永久缓存;
- 注意: 参数按 Object.is 比较，优先传稳定 ID;

```js
const getUser = cache(async (id) => db.users.find(id));

async function Header({ id }) {
  const user = await getUser(id); // 第一次调用：查库
  return <h1>{user.name}</h1>;
}

async function Sidebar({ id }) {
  const user = await getUser(id); // 同一请求、同一参数：复用结果或同一个 Promise
  return <p>{user.role}</p>;
}
```

读例: 同一次服务端渲染里，`Header` 与 `Sidebar` 请求同一用户只查一次库；下一次请求缓存重建，不会跨用户或跨请求永久保留。

## cacheSignal 怎样取消工作？

- 版本: React 19.2 起稳定，目前仅用于 Server Components;
- 作用: 渲染结束后中止不再需要的工作;
- 边界: 客户端组件当前返回 null，未来行为可能扩展;

## 采用 RSC 需要什么基础？

- 框架: 需要兼容的打包器、路由与传输协议集成;
- 边界: 应用能力稳定，底层集成 API 可能跨 minor 变化;
- 建议: 框架作者锁版本，普通应用优先用已支持的元框架;

出处: React [Server Components](https://react.dev/reference/rsc/server-components)、[Server Functions](https://react.dev/reference/rsc/server-functions)、[cache](https://react.dev/reference/react/cache) 与 [cacheSignal](https://react.dev/reference/react/cacheSignal)。
