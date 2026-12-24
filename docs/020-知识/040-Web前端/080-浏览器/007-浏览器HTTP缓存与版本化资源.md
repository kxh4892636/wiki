---
id: a36576db-35d0-4edd-899e-acc4b84e8c66
anki: true
---

# 浏览器缓存怎样命中，版本化发布怎样避免加载旧资源？

## 常见问题

- 浏览器里的 HTTP 缓存和 Cache API 有什么区别？
- 怎样确认静态资源真的命中了缓存？
- 为什么带哈希的资源可以长缓存，HTML 入口不行？

浏览器可能同时有 HTTP 缓存、Cache API 等多种存储，它们不是同一回事。新鲜度、验证器、Vary 与 304 的协议规则统一见 [HTTP 强缓存与协商缓存](../../010-计算机基础/020-计算机网络/017-HTTP强缓存与协商缓存.md)；本篇只讲浏览器侧落点、命中判断与版本化发布。

```mermaid
flowchart TB
  R["页面请求资源"] --> S{"被 Service Worker 拦截?"}
  S -- "脚本命中 Cache API" --> C["返回存储的 Response"]
  S -- "未处理或继续 fetch" --> H["浏览器 HTTP 缓存"]
  H -- "可复用" --> U["交给页面使用"]
  H -- "需回源或验证" --> N["网络请求与响应"]
  N --> U
  C --> U
```

读图要点：Service Worker 可先于 HTTP 缓存接管请求，是否使用 Cache API 由脚本决定；脚本回退 fetch 时，浏览器仍可能用 HTTP 缓存。

## 浏览器里有哪些不同的缓存？

- HTTP 缓存: 浏览器按协议管理响应副本，页面不能挑内存或磁盘;
- Cache API: 脚本显式存取请求响应，不自动遵守新鲜度;
- 其他: bfcache 保留整页供历史导航，Push Cache 已退场;

HTTP 响应放内存还是磁盘由浏览器决定，容量压力、隐私窗口与用户清除都会影响留存。Cache API 与 HTTP 缓存相互独立，同一 URL 可能一边是新版本、一边还是旧版本，需要确定版本时应自行管理缓存键与清理。

## 怎样确认资源真的命中了缓存？

- 网络面板: 看请求是否来自缓存、实际传输字节是否变小;
- 304: 是回源验证，不是免请求的强缓存命中;
- 分层: 先看 Cache API 是否返回，再看 HTTP 缓存与网络;

服务端或 CDN 日志是否收到请求可作旁证；Age 只说明响应经过缓存，不能单独证明本次命中。DevTools 的禁用缓存、硬刷新会改变实际行为，只适合对比诊断，不能当正常用户路径。发现旧资源时先确定来自 Service Worker、HTTP 缓存还是 CDN，再决定更新哪层；见 [MDN 缓存指南](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching)与 [Cache API](https://developer.mozilla.org/en-US/docs/Web/API/Cache)。

## 版本化发布怎样配合浏览器缓存？

- 哈希资源: 内容变 URL 就变，可设长期强缓存;
- 入口 HTML: 每次验证或短缓存，负责指向当前资源;
- 发布顺序: 先传新哈希资源并确认可用，再切入口;

例：v1 入口引用 app.aaa.js，发布 v2 先生成并上传 app.bbb.js，再把 HTML 指向 bbb。缓存旧入口的用户仍能拿到 aaa，新入口用 bbb，两个版本短暂并存也不互相污染；若直接覆盖 app.js 又设长期强缓存，用户就会看到不确定的版本。旧 HTML 在发布窗口内不能失去旧资源，浏览器外的 CDN 也要同步刷新入口或等过期。Service Worker 预缓存应按版本命名，激活新版本后再清旧条目。

## 条件写入与断点续传和缓存验证差在哪？

- 条件写入: 修改前确认版本，失败返回 412，不是缓存;
- 断点续传: If-Range 校验不匹配时改回完整资源;
- 边界: 只表达版本条件，写权限与幂等仍由应用负责;

见 [MDN 条件请求](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Conditional_requests)。把 304、412、206 分清：它们分别属于缓存验证、前置条件失败与部分内容，不能都当作缓存命中。
