---
id: 7f851fa0-d5d1-464c-b043-cf1753ab6c95
anki: true
---

# Blob、ArrayBuffer 与文本怎样互转？

## 常见问题

- Blob、File 和 ArrayBuffer 有什么区别？
- 怎样把 Blob 转成文本或下载地址？

浏览器里的二进制有三层：Blob 是文件式数据块，ArrayBuffer 是原始字节区，类型化数组和 DataView 是读写字节的视图。

```mermaid
flowchart TB
  T["字符串"] -->|"TextEncoder"| U["Uint8Array 字节"]
  U -->|"new Blob"| BL["Blob：不可变文件块"]
  BL -->|"arrayBuffer()"| AB["ArrayBuffer 原始字节"]
  AB -->|"Uint8Array 视图"| U
  AB -->|"DataView 指定字节序"| N["多字节数值"]
  BL -->|"text()"| T
```

读图要点：字符串与字节之间由 TextEncoder、TextDecoder 负责 UTF-8 转换；Blob 是不可变的文件式数据块，ArrayBuffer 是原始字节区，真正按整数或小数读写要靠上面的视图。

## Blob 与 File 表示什么？

- Blob: 不可变的原始数据块，带大小和类型;
- 创建: 传入由字符串或字节块组成的数组;
- File: 带文件名和修改时间的 Blob;

见 [MDN Blob](https://developer.mozilla.org/en-US/docs/Web/API/Blob)与 [File](https://developer.mozilla.org/en-US/docs/Web/API/File)。Blob 不可变；File 继承它并多出文件名与最后修改时间，通常来自文件选择或拖放。

## Blob 怎样读取、切片与流式处理？

- 整体读取: 转文本、转缓冲都返回 Promise;
- 切片: slice 生成片段，适合分片上传;
- 流式: stream 返回可读流，大文件分块读;

见 [MDN Blob](https://developer.mozilla.org/en-US/docs/Web/API/Blob)。Blob 可以按文本、二进制或流读取；它本身不可变，想改内容只能切片后重新拼一个新的。

## Object URL 与 Data URL 怎么选？

- 本地地址: 直接指向 Blob，不编码、加载快;
- 释放: 用完要及时撤销，否则可能占着内存;
- 内嵌编码: 数据进字符串，只适合小资源;

见 [MDN createObjectURL](https://developer.mozilla.org/en-US/docs/Web/API/URL/createObjectURL_static)。Object URL 是指向 Blob 的临时本地地址，用完要主动撤销，否则可能一直占着内存；Data URL 把数据直接写进地址，通常用 Base64，体积会膨胀约三分之一，大文件编码还耗 CPU 和内存，所以下载和预览大数据优先 Object URL。

## btoa、atob 与 Unicode 怎样互转？

- 限制: 只能处理每字符一字节的字符串;
- 中文: 不能直接传入，要先转成字节;
- 正路: 文本先编码成字节，再按需转 Base64;

btoa 把只含单字节字符的二进制字符串编成 Base64，atob 反向解码，见 [MDN btoa](https://developer.mozilla.org/en-US/docs/Web/API/Window/btoa)。直接传中文等 Unicode 字符会报错，要先经 TextEncoder 转成 UTF-8 字节。Base64 只是编码不是加密，别用来保护秘密。

## ArrayBuffer 与 TypedArray 是什么关系？

- 缓冲区: 定长原始字节区，需要通过视图读写;
- 类型化数组: 把字节解释为定宽整数或小数;
- 共享: 多个视图可看同一段字节，改动互相可见;

见 [MDN ArrayBuffer](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/ArrayBuffer)。TypedArray 是多种具体视图的统称，例如 Uint8Array 按字节读写，Float64Array 按双精度读写；它们只提供对底层字节的解释，不复制数据。

## DataView 与类型化数组怎么选？

- 平台序: 类型化数组按运行平台解释多字节值;
- 可控序: DataView 读写时可指定大小端;
- 选择: 同构数组用视图，混合格式用 DataView;

见 [MDN DataView](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DataView)。写整数视图越界会按位宽回绕，Uint8Array 写 256 得到 0；需要截断范围考虑 Uint8ClampedArray。

例：字节序列 `[0x12, 0x34]` 放到 ArrayBuffer 后，用 DataView 的 getUint16(0) 默认按大端读出 `0x1234`；第二参传 true 改按小端，结果变成 `0x3412`。若用 Uint8Array 逐字节读，则只是两个独立的 18 和 52。

## 文本与字节怎样互转？

- 编码: 文本转成 UTF-8 字节;
- 解码: 字节默认按 UTF-8 解成文本;
- 分块: 多字节字符可能被切开，要流式解码;

TextEncoder 只支持 UTF-8。TextDecoder 默认按 UTF-8 解码，也可指定旧编码标签；遇到非法字节时默认替换为 U+FFFD，把 fatal 设为 true 则抛错。见 [MDN TextDecoder](https://developer.mozilla.org/en-US/docs/Web/API/TextDecoder)。逐块读网络流时，多字节字符可能被分块边界切开，要用流式解码记住尾字节，否则汉字可能变成替换字符。

## FileReader 还要用吗？

- 定位: 早期的异步读文件接口，靠事件返回结果;
- 替代: 新代码优先用 Promise 式读取方法;
- 保留: 需要 Data URL 或进度事件时再用;

FileReader 提供 readAsDataURL 等方法，并有 progress、error 等事件，见 [MDN FileReader](https://developer.mozilla.org/en-US/docs/Web/API/FileReader)。Worker 里还有同步版 FileReaderSync，主线程不要做同步大文件读取。

## 大文件上传与安全随机数

- 分片: 用 slice 切块上传，服务端记录已收偏移;
- 进度: 浏览器只报本地发送量，服务端还要校验;
- 安全随机: 用 crypto 接口填满字节数组;
- 标识: randomUUID 生成随机 v4 标识;

用 crypto.getRandomValues 填入密码学安全随机数，randomUUID 生成随机 v4 UUID 且仅在安全上下文可用，见 [MDN getRandomValues](https://developer.mozilla.org/en-US/docs/Web/API/Crypto/getRandomValues)与 [randomUUID](https://developer.mozilla.org/en-US/docs/Web/API/Crypto/randomUUID)。不要用 Math.random 生成令牌、盐或会话 ID。
