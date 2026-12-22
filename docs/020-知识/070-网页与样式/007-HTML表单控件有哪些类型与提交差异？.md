---
id: 887f3012-7f09-4978-bf73-a37737cbfceb
anki: true
---

# HTML 表单控件有哪些类型与提交差异？

## 常见问题

- input 与 button、select 与 datalist 该怎么选？

- checkbox 和 radio 提交时有什么区别？

- 密码输入框和 hidden 能保护敏感数据吗？

表单先是一个带名字的数据集合，其次才是控件外观。先理解提交什么、怎么提交，再按数据形状选控件；客户端限制只是体验，不是安全边界。

## form 提交哪些数据、发到哪里？

- `action`: 接收数据的地址，缺省通常提交到当前页;
- `method`: 常用 `get` 与 `post`，未写时默认 `get`;
- `enctype`: 默认 `application/x-www-form-urlencoded`;

```html
<form action="/subscribe" method="post">
  <input name="email" type="email" value="reader@example.com">
  <label><input type="checkbox" name="topics" value="css" checked> 订阅 CSS</label>
  <button type="submit">保存</button>
</form>
```

推演：提交时请求体含 `email=reader%40example.com&topics=css`；若取消勾选，`topics` 这个键根本不出现，而不是提交空字符串。按钮没有 `name`，所以不贡献数据。

## 哪些控件会被提交，文件怎么传？

- 有 `name` 且未被禁用、勾选等状态有效的控件才提交;
- 文件上传统一用 `method="post"` 和 `multipart/form-data`;

## GET 与 POST 的取舍是什么？

- GET: 数据进查询字符串，会留在历史、日志和书签中，适合检索;
- POST: 数据放请求体，适合修改状态、较长内容或文件;

## GET 和 POST 的安全、副作用怎么理解？

- 两者默认都不加密，敏感传输要靠 HTTPS;
- 会改数据的请求别用 GET，避免刷新或预取重复执行;

## 单行文本与密码输入有哪些类型？

- `text`、`search`: 普通文本与搜索框，移动端可给不同按键;
- `email`、`url`: 带格式校验与合适键盘，空值未必报错;
- `tel`: 只给电话键盘提示，不自动保证电话号码合法;

## 密码、hidden、textarea 各有什么边界？

- 密码输入框只遮蔽屏幕输入，提交值不是密文，传输仍需 HTTPS;
- `hidden`: 只在页面不可见，值在源码和请求里都能看到;
- `textarea`: 初始值写在标签之间，可用 CSS `resize` 调整;

## checkbox 与 radio 怎样分组和提交？

- 多个控件用相同 `name` 归为一组;
- checkbox: 可多选；选中提交 `value`，没写 value 时默认 `on`;
- 未选中的 checkbox 不发送值，服务端要区分“没选”与值空;

## radio 与 checked 有哪些关键行为？

- radio: 同组互斥，选中提交 `value`，常用 `fieldset` 分组;
- `checked`: 只设初始选中状态，不替代后端校验;

## select、optgroup、datalist 如何选？

- `select`: 只能从选项中选，适合有限且确定的集合;
- `selected` 设初始选中，`option` 文本可不同于提交值;
- `optgroup` 用 `label` 给选项分组，组不可选;

## datalist 怎样关联，与 select 怎么选？

- `datalist`: 给输入框提供建议候选，用户仍可自由输入;
- `input` 的 `list` 要等于 `datalist` 的 `id`;
- 限定取值用 `select`，允许自由输入用 `datalist`;

## 数字、时间与颜色控件各管什么？

- `number`: 可编辑数值，`min`、`max`、`step` 约束范围步长;
- `range`: 滑块选值，界面常不显示具体数值;
- 用 `<output for="…">` 显示关联控件的结果;

## 日期、颜色等控件有哪些兼容边界？

- `date`、`month`、`week`、`time`、`datetime-local` 有各自值格式;
- `color`: 返回十六进制色值，界面因浏览器而异;
- 不支持的类型常降级成文本框，服务端仍要按目标格式解析;

## button、input 按钮与文件控件要注意什么？

- 未写 `type` 的 `button`、`input` 关联表单时默认为提交;
- 纯交互按钮显式写 `type="button"`，避免误提交;
- `input` 按钮文字只能放 `value`，`button` 可含标签;

## reset、文件上传和按钮覆盖属性怎么用？

- `reset`: 恢复默认值，易误删，不常推荐;
- `file`: `accept` 只是提示，`multiple` 允许多选;
- `formaction`、`formmethod` 让按钮覆盖表单提交设置;

## progress 与 meter 有什么区别？

- `progress`: 表示任务进展，`max` 与 `value` 给进度;
- `meter`: 表示已知范围内的标量，如评分或容量;

## meter 怎样分评价区间，有何呈现限制？

- `meter` 还可用 `low`、`high`、`optimum` 标评价区间;
- 颜色分区是浏览器呈现，不应作为唯一信息，最好配文字值;
