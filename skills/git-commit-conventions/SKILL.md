---
name: git-commit-conventions
description: "团队 Git 提交信息规范：Conventional Commits 格式与中文描述约定。在写 commit message 或 review 提交历史时使用。"
---

# Git 提交规范

团队使用 Conventional Commits，描述用中文。

## 格式

```
<type>(<scope>): <中文描述>

<正文，可选>

<脚注，可选>
```

## type 取值

- `feat`：新功能
- `fix`：修复 bug
- `docs`：文档变更
- `refactor`：重构，不改变行为
- `test`：测试相关
- `chore`：构建、依赖、工具配置

## 示例

```
feat(order): 增加订单取消功能

支持用户在支付前取消订单，释放库存。

Closes #123
```

```
fix(api): 修复分页参数越界导致的 500 错误
```

## 规则

- 标题不超过 50 字，不加句号
- scope 用模块名，如 `order`、`api`、`auth`
- 破坏性变更在脚注写 `BREAKING CHANGE: ...`
