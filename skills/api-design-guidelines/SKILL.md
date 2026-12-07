---
name: api-design-guidelines
description: "团队 API 设计规范：RESTful 命名、统一响应结构、错误码与分页约定。在设计接口或review API 代码时使用。"
---

# API 设计规范

团队所有 HTTP API 的设计约定。

## URL 命名

- 资源用复数名词：`/users`、`/orders`，不用 `/getUser`
- 层级不超过 3 层：`/users/{id}/orders`
- 动作类操作用 POST + 子资源：`POST /orders/{id}/cancel`

## 统一响应结构

```json
{
  "code": 0,
  "message": "ok",
  "data": {}
}
```

- `code: 0` 表示成功，非 0 为业务错误码
- 错误时 `data` 为 `null`，`message` 给出可读原因

## 分页

- 请求参数：`page`（从 1 开始）、`pageSize`（默认 20，最大 100）
- 响应结构：`{ list: [], total: 100, page: 1, pageSize: 20 }`

## 错误码

- `40001` 参数校验失败
- `40101` 未登录
- `40301` 无权限
- `40401` 资源不存在

## 输出检查清单

- [ ] 所有接口有统一响应包装
- [ ] 列表接口有分页
- [ ] 错误场景有明确错误码
