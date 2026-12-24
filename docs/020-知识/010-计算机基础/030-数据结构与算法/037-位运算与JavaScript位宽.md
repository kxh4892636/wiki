---
id: ba0b5880-7d57-4bfa-982a-57d517568253
anki: true
---

# 位运算能省掉哪些循环，JavaScript 里又要防什么？

## 常见问题

- 位运算
- 如何统计一个整数的位 1 个数？
- 异或为什么能找出缺失的数字？
- 异或消除重复

位运算把整数当作开关序列，一次操作并行处理多个二进制位。它适合掩码、奇偶和异或抵消，但依赖固定位宽的语言细节，尤其在 JavaScript 里要先看位数与符号。MDN 文档检索于 2026-12-23。

## 掩码与基本操作在表达什么？

- 本质: 一位是开关；掩码选位，与或异或做保留、置1、翻转；
- 常见: x&1 判奇偶；x&(x-1) 消最低位1；>>1 右移；掩码取位；
- 统计 1: 反复 n&=n-1，次数即 1 的个数；

```mermaid
flowchart TD
  A["x=5，二进制 0101，计数 0"] -->|"x & (x-1)：0101 与 0100 得 0100"| B["x=4，计数 1，消掉最低位 1"]
  B -->|"0100 与 0011 得 0000"| C["x=0，计数 2，循环结束"]
```

读图：每轮清掉最低位的 1，循环次数就是 1 的个数；JS 要先限定为非负整数。

## 异或为什么能找出单独出现的数？

- 性质: 异或满足交换律、结合律；a^a=0，a^0=a；
- 单独值: 其余成对时全部异或，成对抵消只剩它；O(n) 时间、O(1) 空间；
- 缺失数: 1 到 n 与数组全异或，配对抵消后剩缺失值；

## JavaScript 位运算有哪些边界？

- 32 位: 位运算先转 32 位有符号整数，超出高位被截；[MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Right_shift)
- 右移: >> 补符号位，负数恒负；>>> 补 0，结果非负；[MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Unsigned_right_shift)
- 陷阱: 负数用 >> 逐位统计会死循环；先限定非负或改用 >>>；
- 大整数: 超 32 位用 BigInt；不能与 Number 混算；[MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt)

## 工程上什么时候用位运算？

- 合适: 权限位、标志位等固定小位宽操作，边界清晰时省空间；
- 不建议: 炫技塞进位运算；可读性差且易踩符号位与位宽坑；
