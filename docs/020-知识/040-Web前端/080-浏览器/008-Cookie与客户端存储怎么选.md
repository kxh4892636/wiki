---
id: 8af8ea03-137e-4b20-a3e0-d605674cf37c
anki: true
---


# Cookie、Web Storage 与 IndexedDB 该怎么选？

## 常见问题

- localstorage 与 cookie 的区别是什么？
- sessionStorage 和 localStorage 有什么区别？

选择时先看三件事：数据要不要随 HTTP 请求发给服务端，生命周期多长，以及是否大到会卡主线程。

```mermaid
flowchart TD
  A["要存数据"] --> B{"要随请求自动发给服务端?"}
  B -- "是" --> C["Cookie：小，按域和路径发送"]
  B -- "否" --> D{"只属于当前标签页会话?"}
  D -- "是" --> E["sessionStorage"]
  D -- "否" --> F{"小量字符串且同步开销可接受?"}
  F -- "是" --> G["localStorage"]
  F -- "否" --> H["IndexedDB：异步、结构化、大容量"]
```

读图要点：先问要不要随请求发送，再问生命周期和容量。例：登录态放 HttpOnly Cookie；深色主题偏好放 localStorage；单次多步表单草稿放 sessionStorage；离线文章列表放 IndexedDB。

## 几种存储各适合什么？

| 方案 | 适合存什么 | 范围与生命周期 |
| --- | --- | --- |
| Cookie | 随请求自动带给服务端的小状态，如会话标识 | 按域和路径匹配；可设过期时间 |
| localStorage | 纯前端、跨标签页共享的字符串偏好 | 按源隔离；关闭浏览器后通常仍在 |
| sessionStorage | 单标签页里的多步表单草稿等会话状态 | 按标签页和源隔离；关标签页清空 |
| IndexedDB | 大量结构化数据或离线文件 | 按源隔离；异步事务型对象数据库 |

## Cookie 的属性和安全取舍？

| 属性 | 作用 |
| --- | --- |
| Domain、Path | 限定哪些请求会携带该 Cookie |
| Expires、Max-Age | 决定删除时间；两者都有时 Max-Age 优先 |
| Secure | 只通过 HTTPS 发送 |
| HttpOnly | 脚本读不到，但仍随匹配的请求发送 |
| SameSite | 限制跨站携带；设为 None 时必须同时设 Secure |

见 MDN 的 [Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)。都不写 Expires 和 Max-Age 的是会话 Cookie，但浏览器会话恢复可能让它继续存活；服务端也可靠 Max-Age 减少时钟偏差。

## 关于 Cookie 还有哪些常见误解？

- 容量小: 单个通常约 4KB，每域数量有限;
- 读不到不等于不发: HttpOnly 只挡脚本读取;
- 会话 Cookie: 浏览器恢复会话时可能继续存在;

容量与安全见 [MDN Cookie 指南](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies)。document.cookie 是同步接口，读取大量 Cookie 还可能阻塞主线程，见 [MDN document.cookie](https://developer.mozilla.org/en-US/docs/Web/API/Document/cookie)。

## localStorage 有什么特性和代价？

- 范围: 按源隔离，同源文档共享，通常跨浏览器会话保留;
- 代价: 读写同步，大字符串会阻塞主线程;
- 限制: 只存字符串、无过期机制、同源脚本都能读;

见 [MDN Web Storage](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API)。私有窗口中数据常在最后一个私有标签关闭时清空；浏览器禁用持久化或源不合法时可能抛 SecurityError。

## sessionStorage 与 localStorage 差在哪？

- 生命周期: 刷新仍在，关闭标签页即清空;
- 隔离: 每个标签页独立，同源 iframe 共享当前页存储;
- 复制: 带 opener 打开的新页面会复制一份初始数据;

见 [MDN sessionStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/sessionStorage)。多步表单草稿适合它，长期偏好放 localStorage。

## storage 事件怎样同步多个页面？

- 触发: 另一个文档修改共享存储时触发，修改者自己收不到;
- 范围: localStorage 通知同源标签页；sessionStorage 只通知同页 iframe;
- 用途: 通知其他页面刷新或退出登录，不适合高频传数据;

见 [MDN storage 事件](https://developer.mozilla.org/en-US/docs/Web/API/Window/storage_event)。

## IndexedDB 解决什么问题？

- 定位: 异步事务型对象数据库，可存可结构化克隆的对象;
- 收益: 不阻塞主线程，容量大，还能建索引查询;
- 边界: 接口事件多，仍受同源、配额与淘汰约束;

见 [MDN IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API)。读大文件或离线数据时它比塞进 localStorage 更合适，但不能当唯一备份。

## 浏览器一定能长期保存这些数据吗？

- 默认尽力保存: 配额不足或存储压力大时，浏览器可能淘汰;
- 持久化: 可申请持久存储，获批后只由用户清理删除;
- 备份: 配额按源且因环境而异，重要数据要留服务端副本;

见 [MDN 配额与淘汰](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria)。页面可调 navigator.storage.persist() 申请；Firefox 会弹窗询问，Chrome、Edge 等通常按使用情况自动决定。
