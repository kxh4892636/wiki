---
id: 126d95b9-6792-411d-9e5e-8907920e39f4
anki: true
---

# Node 的 Buffer、流、文件与路径有哪些容易判断错的边界？

## 常见问题

- Buffer 和字符串、Uint8Array 是什么关系？
- 文件读写与流为什么不能只用同步 API 或 data 事件？
- 路径与 URL 在服务端容易混在哪里？

Node 的二进制以字节为中心，而 JavaScript 字符串以 UTF-16 码元为中心；文件系统路径是操作系统概念，URL 是另一套标准。把三者分清，能避开乱码、内存浪费、阻塞与目录穿越。

## Buffer 与字符串、TypedArray 是什么关系？

- Buffer 是 Uint8Array 子类，存定长字节
- from 默认 UTF-8；base64 只是编码不是加密
- 中文常占 3 字节，限额用 byteLength

```js
Buffer.byteLength("你好", "utf8"); // 6，而 "你好".length 为 2
Buffer.from("你好").toString("hex"); // 仅十六进制表示，不是加密
```

依据见 [Node Buffer 文档](https://nodejs.org/api/buffer.html)。

## 怎样安全分配与转换二进制？

- alloc 会清零；allocUnsafe 未写满别发送
- 视图共享内存；Buffer.from(buffer) 才复制
- slice 废弃改 subarray；小 Buffer 共享 slab
- 用 readInt32LE 或 BE 明确字节序，两端约定

文档明确小 Buffer 可能来自内部池，见 [Buffer 文档](https://nodejs.org/api/buffer.html)。`Blob`、`File` 是 Web 标准二进制对象，可经 `arrayBuffer()` 转回 Buffer。

## 文件读写为什么不能全用同步或大缓冲？

- `readFileSync` 阻塞事件循环，请求路径慎用
- `readFile` 整文件进内存，大文件高并发用流
- access 后 open 有竞态，直接操作抓 ENOENT

见 [Node fs 文档](https://nodejs.org/api/fs.html)。确实要删目录树时 `fs.rm` 需显式 `recursive: true`；路径来自用户时必须限制在允许根目录内并防符号链接逃逸。

## 流为什么不能只监听 data 和 end？

```mermaid
flowchart TD
  S["Readable 文件流"] --> T["Transform 压缩或解析"]
  T --> W["Writable 目标"]
  W -.->|"write 返回 false：等 drain"| T
  T -.->|"错误沿 pipeline 传播并销毁"| S
```

- 读图：字节从文件读流向目标流，目标缓冲满时用 drain 向回施加背压。

- write 返回 false 就停写，等 drain 恢复
- pipeline 传播错误并关闭流，别只手写 data/end
- finish 表示写完；gzip 字节别转字符串

依据见 [Node Stream 文档](https://nodejs.org/api/stream.html)。压缩后得到的是二进制字节，不能按 UTF-8 转成字符串再写回，否则会破坏响应。

## 路径与 URL 容易混在哪？

- join 规范化；resolve 从右到左拼绝对路径
- 解析不等于授权，防 `../` 与符号链接逃出根目录
- fileURLToPath 解编码盘符，别直接用 pathname
- set 替换同名值，append 追加；优先 new URL

见 [Node path 文档](https://nodejs.org/api/path.html)与 [URL 文档](https://nodejs.org/api/url.html)。文件地址优先 `pathToFileURL`/`fileURLToPath`，不要手动拼 `file://`。

## 文件监听、readline 与日志输出有哪些边界？

- fs.watch 平台语义不一；watchFile 靠轮询
- readline 用 line 事件或 async iterator 逐行读
- console 无结构化与脱敏，生产用 Pino

依据见 [Node fs](https://nodejs.org/api/fs.html)、[readline](https://nodejs.org/api/readline.html)与 [process I/O 说明](https://nodejs.org/api/process.html#a-note-on-process-io)。
