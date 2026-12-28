---
id: 01542576-933d-4f41-bd44-e1ec567f6c06
anki: true
slug: /知识/术语中转站/01542576-933d-4f41-bd44-e1ec567f6c06
---

# Bearer 令牌、不透明句柄与 introspection 怎么选？

## 常见问题

- Bearer token 是什么？
- 不透明令牌和 JWT 有什么区别？
- introspection 和 user_info 是一回事吗？
- 资源服务怎样校验不透明令牌？

## 知识点清单

- Bearer: 持有即可访问的凭据;
- 不透明句柄: 服务端查表才知道含义;
- JWT: 自包含声明，可本地验签;
- introspection: 向授权服务器查令牌状态;
- user_info: 取用户资料，不校验令牌.

## Bearer 令牌是什么？

- 定义: 持有令牌即可访问资源;
- 风险: 泄露即可被使用，需 HTTPS 与限权;
- 存放: 不放 URL、日志或 localStorage；句柄等同凭证.

## 不透明句柄和 JWT 怎么选？

- 不透明句柄: 服务端保存状态，撤销即时;
- JWT: 本地验签快，但载荷只编码不加密;
- 取舍: 句柄要查表，JWT 撤销要额外状态.

## introspection 怎样工作？

- 调用: 资源服务向授权服务器查令牌状态;
- 缓存与失败: 可短期缓存；查询失败按拒绝;
- 边界: introspection 查令牌，user_info 取资料.

## 为什么 user_info 不能代替 introspection？

- user_info: 用访问令牌获取用户声明;
- 非标准校验: 返回正常不等于 introspection 或 JWT;
- 核对: 按授权服务器约定的方式校验令牌.

## 常见误区有哪些？

- 把签名当加密: 签名只防篡改;
- 把有令牌当有权限: 还要查受众与 scope;
- 忽略撤销: 句柄失效后缓存也要感知.
