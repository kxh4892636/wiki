---
id: 7b10474d-9220-4021-b33e-9c666fc39570
anki: true
---

# HTTP/1.1 为什么要开多条 TCP 连接，HTTP/2 和 HTTP/3 怎样减少等待？

## 常见问题

- HTTP是怎样实现多个TCP连接的

HTTP 规范不规定浏览器开几条连接。以下区分协议约束、浏览器调度与传输层边界；RFC 9112、9113、9114 均为 2022-06，浏览器行为参考 MDN 连接管理（2026-12-23 查阅）。版本演进见 [HTTP/1.1 改进了什么](012-HTTP1.1相比HTTP1.0改进了什么.md)，HTTP/2 的其他改进见 [HTTP/2 除多路复用外的改进与现状](014-HTTP2除多路复用外还有哪些改进与现状.md)。

## HTTP/1.1 为什么一条连接常常不够？

- 顺序: 同一连接等前一响应后再发下一请求，只省了建连; [RFC9112](https://www.rfc-editor.org/rfc/rfc9112.html)
- 并行: 浏览器常按来源开约 6 条连接并行下载; [MDN 连接管理](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Connection_management_in_HTTP_1.x)
- 边界: 数量随浏览器、协议与站点变化，不是 HTTP 标准;

## 浏览器怎样实现多个 TCP 连接？

- 连接池: 每条连接各自建连、保活，并维护自己的请求队列;
- 调度: 浏览器按资源优先级分派；服务端并发由实现决定;
- 代价: 更多连接增加握手、内存与带宽竞争，并非越多越好;

## 为什么 HTTP/1.1 管线化没救场？

- 规则: 可连续发请求，服务器必须按序回响应; [RFC9112](https://www.rfc-editor.org/rfc/rfc9112.html)
- 阻塞: 队首慢响应挡住后续响应，形成 HTTP 层队头阻塞;
- 现状: 主流浏览器默认不开管线化，改用多连接或 H2 多流; [MDN 连接管理](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Connection_management_in_HTTP_1.x)

## HTTP/2 多路复用怎样改变等待？

- 分帧: 多个带流 ID 的帧可在同连接交错; [RFC9113](https://www.rfc-editor.org/rfc/rfc9113.html)
- 效果: 应用层不必等上一响应回来才发下一请求;
- 流控: 窗口限制各流与连接的在途数据，防快流淹没接收端;
- 边界: 一连接可承载多流，不代表浏览器永不另开连接;

算例：若某个流的发送窗口只剩 4 KB，发送方发满 4 KB 后就要等该流的 `WINDOW_UPDATE`；同连接的其他流若还有窗口额度，仍可继续发送。

## HTTP/2 为什么仍可能被阻塞？

- 共用 TCP: 所有流共用有序字节流，丢包会拖住整条连接;
- 区分: 复用消除 HTTP 排队，不消除 TCP 队头阻塞;

## HTTP/3 和 QUIC 改了什么？

- 换传输: HTTP 改跑 QUIC，底层用 UDP; [RFC9114](https://www.rfc-editor.org/rfc/rfc9114.html)
- 加密: QUIC 集成 TLS 1.3，不再外挂在 TCP 上;
- 按流可靠: 丢包只拖慢对应流，其它流可继续交付; [RFC9000](https://www.rfc-editor.org/rfc/rfc9000.html)
- 代价: UDP 可能被网络阻断，客户端应回退 TCP；仍受拥塞控制;
- 部署: 服务器常用 Alt-Svc 通告 HTTP/3，首包未必已走 QUIC; [RFC9114](https://www.rfc-editor.org/rfc/rfc9114.html)

```mermaid
flowchart TD
    P["HTTP/1.1 管线化"] --> Q["多个请求连续发出"]
    Q --> R["服务器必须按序返回"]
    R --> S["队首响应慢就阻塞后续"]
    S --> T["H2 或 H3 多流交错"]
    T --> U{"底层传输是什么"}
    U -- "TCP" --> V["丢包拖住整条连接"]
    U -- "QUIC" --> W["只拖慢受影响流"]
```

读图：从管线化到多路复用解决的是 HTTP 请求排队；换到按流可靠的 QUIC 后，丢包影响才缩到单个流，TCP 版 HTTP/2 仍会被整连接重传拖住。

## 实际排查与选型看什么？

- 定位: 丢包下仍卡，要分清单流大资源、HTTP/1.1 排队或 TCP 丢包;
- 选型: 公网应用优先协商 H2/H3，保留 1.1 回退；复用减少等待但不保证耗时减半;

## 哪些层次容易混？

- 层次: HTTP/1.1 持久连接、H2 应用层流与 H3 的 QUIC 流不是同一层;
