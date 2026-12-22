---
id: 6423890e-dbb0-441c-baa6-64da9b57358e
anki: true
---

# 接口数据该放 useState 还是 TanStack Query，默认刷新行为是什么？

## 常见问题

- 把接口数据放进 useState 有什么问题？
- TanStack Query 的默认刷新行为是怎样的？

## 它管理哪类状态？

- 服务端状态: 数据归服务器所有，本地只是缓存副本;
- 区别: 不需要提升到全局 store，也不该手工同步副本;
- 适用: 列表、详情等需要缓存、刷新、重试的请求;
- 边界: 请求库只管缓存与同步，表单本地状态仍可放 useState;

## queryKey 与 queryFn 怎么设计？

- key: 数组唯一标识查询，包含所有依赖变量;
- 哈希: 对象键顺序不影响相等，数组元素顺序会影响;
- fn: 接收 queryKey、signal 等上下文，失败就抛出;

```tsx
useQuery({ queryKey: ["todos", { status, page }], queryFn: fetchTodos });
useQuery({ queryKey: ["todos", { page, status }], queryFn: fetchTodos });
// 对象键顺序不同，两个 key 哈希相同，共享同一缓存条目

useQuery({ queryKey: ["todos", status, page], queryFn: fetchTodos });
useQuery({ queryKey: ["todos", page, status], queryFn: fetchTodos });
// 数组元素顺序不同，是两个不同查询
```

读例: key 是数据的地址；把所有影响结果的变量按稳定顺序放进数组，对象内部键顺序不影响相等。

## useQuery 的状态字段怎么读？

- status: pending、error、success 表示有没有数据;
- fetchStatus: fetching、paused、idle 表示当前是否在请求;
- isPending: 还没有缓存数据；它与正在请求可以同时成立;
- isFetching: 后台重新请求时也可能为真，不等于无数据;

```mermaid
flowchart TD
  U["useQuery 挂载或触发重取"] --> C{"有缓存且未超过 staleTime？"}
  C -->|"是"| D["先用缓存数据渲染"]
  C -->|"否"| F["调用 queryFn，isFetching 为真"]
  F -->|"成功"| S["写入缓存，status 为 success"]
  F -->|"失败"| E["记录 error，isError 为真，旧 data 可能保留"]
  S -->|"无订阅后经过 gcTime"| G["从内存回收缓存"]
```

读图: status 看有没有可用数据，fetchStatus 看是否正在请求；后台重取时两者可以同时是 success 与 fetching。

## 默认刷新策略是什么？

- staleTime: 默认 0，取到的数据立即被视为陈旧;
- 自动重取: 挂载与窗口聚焦默认会重取，但只在数据陈旧时;
- gcTime: 不活跃缓存默认保留 5 分钟，服务端渲染可为 Infinity;
- 取舍: 关掉自动刷新是项目选择，不是官方默认;

## useMutation 怎样处理写操作？

- 用途: 新增、修改、删除等有副作用的请求;
- 生命周期: 可分别处理发起、成功、失败与收尾，用来保持缓存与界面一致;

## 写成功后怎样同步缓存？

- 失效: invalidateQueries 标记匹配查询陈旧并后台重取;
- 直接写: setQueryData 可把响应写入缓存，必须返回新对象;
- 选择: 能可靠推导就局部更新，否则失效重取更稳;

## 乐观更新怎样回滚？

- 思路: onMutate 取消相关查询并保存旧缓存，先写新值;
- 失败: onError 用保存的上下文恢复旧值;
- 收尾: onSettled 使相关查询失效，最终以服务端为准;

版本与出处: TanStack Query 当前 [useQuery 参考](https://tanstack.com/query/latest/docs/framework/react/reference/useQuery)（核查日 5.108.9）与 [useMutation 参考](https://tanstack.com/query/latest/docs/framework/react/reference/useMutation)。
