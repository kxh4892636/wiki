---
id: 4ff5449a-6c42-4c1a-82f0-acf1d2fadaaf
anki: true
---

# Canvas 2D 怎样绘制、变换和导出图像？

## 常见问题

- Canvas 2D 怎样绘制和导出图片？
- 为什么 Canvas 上的图片有时导不出来？

Canvas 是一块由脚本逐像素绘制的位图，不保留“矩形、圆形”等对象模型。理解像素尺寸、状态栈和同源限制，才能画得清、导得出。

```mermaid
flowchart TB
  A["初始绘图状态"] -->|"save()"| B["压栈保存样式与变换"]
  B --> C["改颜色、线宽并绘制图形"]
  C -->|"restore()"| D["恢复保存前的状态"]
  C -.->|"已画像素不受恢复影响"| P["位图内容"]
```

读图要点：save 和 restore 只保存或恢复绘图设置，不会撤销已经画上去的像素；要把图形擦掉得清屏或重画。

## Canvas 与 DOM、SVG 有什么不同？

- 模型: Canvas 是位图，画完只留像素，不保留图形对象;
- 修改: 要移动一个图形，通常要清屏后整体重画;
- 适用: 游戏、可视化、像素处理；以文本和交互为主的内容更适合 DOM;

见 [MDN Canvas API](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)。Canvas 本身不暴露所绘对象的信息，需要给屏幕阅读器和无绘图环境提供替代内容。

## 画布大小与 CSS 大小为什么不同？

- 位图尺寸: canvas 的宽高属性决定像素缓冲区;
- CSS 尺寸: 样式只决定显示大小，拉伸位图会模糊;
- 高清屏: 放大位图后再缩回坐标，避免高分屏模糊;

见 [MDN canvas 元素](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/canvas)与[高清屏适配说明](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Optimizing_canvas)。

例：canvas 属性宽 300、高 150，CSS 却显示成 600px × 300px 时，位图仍只有 300×150 个像素，只是被放大两倍；在高分屏上应把属性设为显示宽乘以像素比，再用 `ctx.scale` 把绘图坐标映射回来。

## 上下文与绘图状态怎样管理？

- 二维上下文: 调用 getContext 的 2d 模式取得接口;
- 状态栈: save 把当前状态压栈，restore 弹出并恢复;
- 保存内容: 样式、线宽、变换与裁剪等，不保存屏幕像素;

见 [MDN Canvas API](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)。局部改样式或变换前 save，完成后 restore，可避免状态影响后续绘制。

## 路径、填充与描边怎样配合？

- 路径: 先开始新路径，再添加线段或圆弧;
- 绘制: fill 用填充样式填，stroke 用描边样式画;
- 闭合: closePath 闭合当前子路径，再统一填充或描边;

```js
ctx.beginPath();
ctx.arc(100, 100, 60, 0, Math.PI * 2);
ctx.fillStyle = "#4f7cff";
ctx.fill();
ctx.stroke();
```

beginPath 用来丢弃旧路径；忘了它会意外把之前累积的路径一起重画。

## 变换、透明度与合成怎么理解？

- 变换: 平移、旋转、缩放修改坐标矩阵，影响后续绘制;
- 透明度: globalAlpha 控制整体不透明度;
- 合成: 用合成模式决定新旧像素如何叠加;

变换作用于绘制坐标系，不是直接修改已有像素。先设置好变换再画图，或先画图再用合成模式混合。

## 文本与像素读写怎么用？

- 文本: 先设字体与对齐，绘制前可用接口测宽;
- 读像素: 取得 RGBA 数组，可逐像素处理;
- 写像素: 把处理后的像素数组写回画布;

见 [MDN Canvas API](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)。逐帧读写整张位图开销大，滤镜、缩放等优先用上下文变换、合成或离屏预渲染。

## 为什么 Canvas 的图有时导出失败？

- 同源策略: 画入跨源图片或媒体而未获 CORS 批准，画布会被污染;
- 后果: 再读取像素或导出图像会抛 SecurityError;
- 解决: 开启 CORS 加载，由服务端允许跨源;

见 [MDN 在 canvas 中使用跨源图片](https://developer.mozilla.org/en-US/docs/Web/HTML/How_to/CORS_enabled_image)。污染是单向的：画上去能显示，但脚本不能把像素读回来。

## toBlob 与 toDataURL 怎么选？

- toDataURL: 同步返回编码字符串，小图或直接预览方便;
- toBlob: 异步回调给 Blob，适合上传或下载大图;
- 动画: 每帧用动画帧回调重绘，静态背景可预画;

见 [MDN toBlob](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement/toBlob)。大画布同步编码字符串会卡主线程，优先异步拿 Blob，再配合 Object URL 下载。

## 性能上还要注意什么？

- 减少状态切换: 批量画同样式图形，别每个图元反复改样式;
- 预渲染: 重复且不变的图形先画到离屏画布，再整块贴回;
- 坐标: 尽量用整数坐标，减少子像素渲染与不必要的缩放;

见 [MDN 优化 Canvas](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Optimizing_canvas)。每帧先清屏或重设尺寸，再画新帧；停止动画时取消后续回调。
