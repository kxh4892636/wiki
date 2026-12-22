---
id: b0613dd3-3f00-4b16-b229-d7538abb010b
anki: true
---

# PM2 的 reload 为什么不一定零中断，fork 和 cluster 怎么选？

## 常见问题

- PM2 教程
- reload 与 restart 差在哪？
- fork 和 cluster 怎么选？

PM2 是 Node.js 应用的守护进程管理器，本身不提升单进程性能。要利用多核且尽量不中断，需要 cluster 多实例、可靠的就绪与优雅退出；否则 reload 也可能超时回退成普通重启。

## PM2 到底替应用做了什么？

- 定位：后台守护并管理生命周期，不是新的运行时。[文档](https://pm2.keymetrics.io/docs/usage/quick-start/)
- 能力：统一启停、查看状态与日志、监控资源、异常自动重启。
- 纠错：旧教程装的是 nodemon，不是 PM2；官方用 npm 全局安装。[文档](https://pm2.keymetrics.io/docs/usage/quick-start/)
- 边界：后台守护不等于日志自动轮转或开机自启，二者要另配。
- 时效：旧配置里的实验性 Node 解析参数已被移除，升级后不要照抄。[公告](https://nodejs.org/en/blog/announcements/v19-release-announce)

## fork 和 cluster 各适合什么？

- fork：单进程托管，类似直接运行脚本，其他语言也能用。[文档](https://pm2.keymetrics.io/docs/faq/index.html)
- cluster：网络型 Node/Bun 应用多实例共享监听端口，由 PM2 分发。[文档](https://pm2.keymetrics.io/docs/usage/cluster-mode/)
- 边界：其他语言走 fork；多实例内存独立，不共享本地变量。

## restart 和 reload 差在哪？

- restart：杀掉再重启，会短暂中断，两种模式都可用。
- reload：cluster 的零停机重载，新 worker 就绪才换旧 worker。[文档](https://pm2.keymetrics.io/docs/faq/index.html)
- 回退：重载超时或失败会退回 restart，仍可能中断。[文档](https://pm2.keymetrics.io/docs/usage/cluster-mode/)

## 零停机 reload 依赖哪些应用条件？

- 就绪：新 worker 能接连接后才替换旧 worker，可用信号确认。[文档](https://pm2.keymetrics.io/docs/usage/signals-clean-restart/)
- 排空：捕获 SIGINT 后停接新活，排空请求、关连接再退出。
- 截止：超时未退出会被强杀，文档称默认可等约 1.6 秒。
- 调整：`kill_timeout` 要按排空需要调大，不能只调数值。

```mermaid
sequenceDiagram
  participant P as PM2
  participant O as 旧 worker
  participant N as 新 worker
  P->>N: 启动新实例
  N-->>P: 已监听或报告 ready
  P->>N: 新连接开始进入新实例
  P->>O: 发 SIGINT，准备退出
  O-->>P: 排空请求并关闭连接后退出
  Note over P,O: 超过 kill_timeout 会被强杀，reload 可能回退为 restart
```

读图: 先确保新 worker 真能服务，再让旧 worker 排空；若一直不退出，截止时间到了会被强杀。

## 多实例后为什么会出现会话问题？

- 隔离：worker 之间内存独立，本地会话对象别人看不到。
- 现象：请求落到不同实例，可能忽然掉登录或长连接异常。
- 做法：会话放 Redis 或数据库共享，应用无状态更易重载。

