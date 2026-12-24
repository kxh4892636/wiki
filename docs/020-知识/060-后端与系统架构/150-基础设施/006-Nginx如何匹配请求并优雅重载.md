---
id: 27a2296f-3307-4c0e-bcc6-39a970c3cdb5
anki: true
---

# Nginx 如何按配置处理请求，reload 为什么通常不中断服务？

## 常见问题

- nginx 教程
- 改完 nginx.conf 为什么没有生效？
- reload 后为什么还有旧 worker？

Nginx 由管理配置的 master 和处理请求的 worker 组成。请求先按监听地址端口和 Host 选虚拟主机，再按 URI 选 location；reload 让 master 校验新配置并换上新 worker，旧 worker 把已有连接服务完再退出。

## master 和 worker 各做什么？

- 分工：master 管配置和进程，worker 处理请求。
- 并发：worker 用事件驱动，不必每个连接常驻一个进程。
- 默认：只开 1 个 worker；官方建议可从可用 CPU 核数起步。[文档](https://nginx.org/en/docs/ngx_core_module.html#worker_processes)

## worker_connections 限制的是什么？

- 含义：每个 worker 的连接数上限，默认 512。[文档](https://nginx.org/en/docs/ngx_core_module.html#worker_connections)
- 范围：这个计数包含到上游服务器的连接，不只是客户端连接。
- 容量：还受打开文件数限制，实际并发不等于 worker 乘上限。

## 配置块为什么不能乱放？

| 配置块 | 主要职责 |
| --- | --- |
| main（最外层） | 进程级全局设置 |
| events | 连接处理相关设置 |
| http | HTTP 整体设置，可含多个 server |
| server | 一台虚拟主机的监听地址、端口与名字 |
| location | 按 URI 分流并选择处理方式 |

- 作用域：指令只能放在允许的上下文，子块可继承上层设置并覆盖。
- 校验：`nginx -t` 检查语法并尝试打开引用文件，不验证路由意图。[文档](https://nginx.org/en/docs/switches.html)
- 易错：把 server_name 当监听地址，或把 location 放到不合适的层。

## listen 和 server_name 各决定什么？

- listen：管在哪些地址和端口接受连接，不匹配域名。[文档](https://nginx.org/en/docs/http/ngx_http_core_module.html#listen)
- server_name：在同一地址端口内，按 Host 头选虚拟主机。[文档](https://nginx.org/en/docs/http/request_processing.html)
- 兜底：名字没匹配到就用该端口的默认 server，通常是第一台。

## location 的优先级怎样判断？

- 前缀：先找前缀 location，记住最长匹配的那个。
- 正则：按顺序试，首个命中即用；常见配置未中才回退前缀。[文档](https://nginx.org/en/docs/http/ngx_http_core_module.html#location)
- 修饰符：最长前缀带 `^~` 时跳过正则；`=` 精确命中直接结束。
- 例：前缀带 `^~ /images/` 时，图片不再走 png 正则。

```mermaid
flowchart TD
  A["请求到达 IP:端口"] --> B["按 listen 找地址端口"]
  B --> C["按 Host 匹配 server_name"]
  C --> D["记住最长前缀 location"]
  D --> E{"最长前缀带 = 或 ^~？"}
  E -->|"是"| F["直接使用该 location"]
  E -->|"否"| G{"首个命中的正则？"}
  G -->|"有"| H["用正则 location"]
  G -->|"没有"| I["回退记住的前缀 location"]
```

读图: 先按地址端口和 Host 选 server，再按前缀与正则的优先级选 location；修饰符会改变是否继续试正则。

## reload 时 master 做了什么？

- 重载：改文件后向 master 发 HUP 或执行 reload 才生效。[文档](https://nginx.org/en/docs/control.html)
- 校验：master 先检查新配置，再尝试应用并打开所需资源。[文档](https://nginx.org/en/docs/control.html)
- 回滚：应用失败就继续用旧配置；成功才启动新 worker。

## 为什么 reload 通常不中断已有连接？

- 并存：新 worker 接新连接，旧 worker 继续服务已有客户端。[文档](https://nginx.org/en/docs/control.html)
- 观察：长连接会让旧 worker 收缩变慢，看到两批不一定是失败。
- 区别：`stop` 立即关，`quit` 优雅关；reload 换的是 worker。

```mermaid
sequenceDiagram
  participant C as 客户端
  participant M as master
  participant O as 旧 worker
  participant N as 新 worker
  M->>M: 收到 reload，校验并应用新配置
  alt 配置应用失败
    M->>O: 回滚，保持旧配置服务
  else 配置成功
    M->>N: 启动带新配置的 worker
    M->>O: 停止接新连接并优雅退出
    C->>N: 新连接
    C->>O: 已有连接继续完成
    O-->>M: 服务完才退出
  end
```

读图: 配置失败时旧 worker 继续服务；成功时新旧短暂并存，旧 worker 把已有连接排空后才退出。

