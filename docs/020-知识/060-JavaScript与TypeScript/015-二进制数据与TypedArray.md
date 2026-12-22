---
id: e5f3ef1b-fc30-42b5-b5c1-062d4fe1af91
anki: true
---

# ArrayBuffer、TypedArray 与 DataView 如何正确读写二进制数据？

## 常见问题

- ArrayBuffer 能直接读写吗？
- Int8Array 写入超出范围的值会怎样？
- DataView 的字节序参数为什么重要？

ArrayBuffer 是一段定长原始字节，本身不能直接访问；TypedArray 把同一段字节看成同类型数字数组，DataView 则在指定偏移按类型和字节序读写。视图是窗口，不是拷贝。

## ArrayBuffer 与视图是什么关系？

- 缓冲: ArrayBuffer 是定长原始字节。
- 视图: TypedArray、DataView 共享同一缓冲，各自决定解释方式。
- 共享: 多视图改同一缓冲互相可见，slice 才复制。

SharedArrayBuffer 用于跨线程共享内存，浏览器还需跨源隔离。

```js
const buf = new ArrayBuffer(4);
const bytes = new Uint8Array(buf, 0, 2); // 从偏移 0 看前 2 个字节
const words = new Uint16Array(buf);      // 从偏移 0 看 2 个 16 位元素
bytes[0] = 1;
words[0]; // 读同一块内存；结果依赖平台字节序，不宜跨端假设
```

## TypedArray 写入越界会怎样？

TypedArray 有固定元素宽度和取值范围，写入超出范围不会抛错，而按二进制规则截断或回绕；读取越界索引得到 undefined，写入越界索引被忽略。

- 整数: 超范围按二进制截断回绕，如 Uint8 写入 256 得 0。
- 浮点: Float32Array 按单精度舍入。
- 区别: TypedArray 定长定类型无空洞，isArray 为 false。

BigInt64Array、BigUint64Array 只接收 bigint 元素；普通数组可以混类型并且有空洞。

## DataView 为什么需要指定字节序？

同一多字节整数在内存中有高位在前的大端（big-endian）和低位在前的小端（little-endian）。DataView 的 get/setUint16 等方法默认大端，最后一个布尔参数传 true 才按小端。

- 端序: DataView 默认大端，布尔参数 true 改小端。
- 数值: 同一字节按两种端序读，结果可能不同。
- 选型: 解析外部协议用 DataView 显式指定端序。

TypedArray 按宿主平台端序解释原始字节，不能假设跨平台小端。

```js
const view = new DataView(new ArrayBuffer(2));
view.setUint16(0, 0x8001);
view.getUint16(0);        // 0x8001：按大端写也按大端读
view.getUint16(0, true);  // 0x0180：同一字节按小端解释
view.setUint16(0, 0x0002, true); // 小端字节序为 02 00
```

## 二进制数据怎样在程序间传递？

- 编码: 文本与 UTF-8 字节互转用 TextEncoder、TextDecoder。
- 复制: structuredClone 复制缓冲，transfer 转移所有权。
- 选型: 数值序列用 TypedArray，混合字段用 DataView。

转移后原缓冲变 detached；默认复制时副本与原缓冲独立。
