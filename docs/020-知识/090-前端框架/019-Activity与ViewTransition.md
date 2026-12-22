---
id: 6babc97a-d32c-449f-b60e-3c598ef11147
anki: true
---

# Activity 与 ViewTransition 各解决什么体验问题？

## 常见问题

- Activity 隐藏组件时，状态和副作用会怎样？
- ViewTransition 为什么普通 setState 不触发动画？

## Activity 怎样隐藏而不丢状态？

- 作用: 用 `mode="hidden"` 隐藏子树，切回可见恢复 state;
- 默认: 不传 mode 时是 visible;
- 对比: 条件渲染移除子树会卸载并丢失局部 state;

## 隐藏时 Effects 与 DOM 怎样变化？

- DOM: 通常用 `display:none` 隐藏，保留节点;
- Effects: 隐藏时销毁，再显示时重新建立;
- 后台: 隐藏子树仍以较低优先级响应新 props，不是完全冻结;

```mermaid
flowchart LR
  subgraph A["Activity：隐藏再显示"]
    V1["visible：DOM 在，Effects 已建立"] -->|"hidden"| H["display:none：state 保留，Effects 清理"]
    H -->|"visible"| V2["恢复原 state，Effects 重建"]
  end
  subgraph B["条件渲染：false 再 true"]
    S1["挂载：state 与 Effects 建立"] -->|"false"| U["卸载：state 销毁，DOM 移除"]
    U -->|"true"| S2["重新挂载：按初始值新建"]
  end
```

读图: Activity 留下 DOM 与 state、停掉 Effects；条件渲染把整个实例卸载，返回时状态从头开始。

## Activity 能提前准备内容吗？

- 提前渲染: 可预渲染用户接下来可能访问的区域;
- 收益: 数据、样式与界面工作可提前完成，返回时更快;
- 代价: 保留 DOM 与内存，别把所有页面永久隐藏;

## Activity 隐藏时媒体会暂停吗？

- 不自动: 保留 DOM 不代表浏览器会暂停音视频;
- 做法: 在 Effect cleanup 中暂停播放或断开外部资源;
- 边界: 普通 Effect 取数在隐藏状态不会照常运行;

## Activity 版本与适用？

- 版本: React 19.2 起稳定，见 [19.2 说明](https://react.dev/blog/2025/10/01/react-19-2);
- 适合: 很可能再次打开的侧栏、表单或页面;
- 不适合: 大量低复用内容常驻隐藏，会挤压内存;

## ViewTransition 是什么？

- 作用: 用浏览器 View Transition API 对界面切换做快照动画;
- 触发: Transition、Suspense 或延迟值引起的更新;
- 不触发: 普通紧急 setState 不自动动画，目前仅支持 DOM;

## 版本与默认效果？

- 版本: React 19.3 起稳定，见 [19.3 说明](https://react.dev/blog/2026/09/09/react-19-3);
- 默认: 不加定制时使用平滑交叉淡变;
- 名称: 进入、退出、更新、共享分别对应 enter、exit、update、share;

## 怎样按原因选动画？

- 类型: 在 startTransition 中调 `addTransitionType` 标记业务原因;
- 映射: enter、exit 等可按类型选择动画类;
- 注意: Transition 类型每次提交后重置，别依赖跨提交保留;

```tsx
function Tabs({ tab, setTab }) {
  return (
    <>
      <button onClick={() => startTransition(() => setTab("details"))}>详情</button>
      <button onClick={() => setTab("home")}>立即切换</button>
      <ViewTransition default="none" update="auto">
        <section>{tab}</section>
      </ViewTransition>
    </>
  );
}
```

读例: 点“详情”是在 Transition 中更新，可触发视图过渡；点“立即切换”是紧急更新，界面立刻反映但不做动画。

## 与 Suspense 搭配要注意什么？

- 原则: fallback 立即出现，内容揭示时再动画;
- 避免: 已缓存内容重显也反复动画，可设 default 为 none 只保留更新动画;
- 提醒: React 自主协调视图过渡，不要同时手动调用 startViewTransition;

出处: React [Activity](https://react.dev/reference/react/Activity) 与 [ViewTransition](https://react.dev/reference/react/ViewTransition)。
