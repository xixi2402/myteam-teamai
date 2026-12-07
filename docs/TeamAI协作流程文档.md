# TeamAI 团队协作流程

> 基于 Tencent/teamai-cli 搭建团队共享 Agent 资源的完整指南
> 团队仓库：https://github.com/xixi2402/myteam-teamai

---

## 目录

1. [核心概念](#1-核心概念)
2. [环境准备](#2-环境准备)
3. [管理员：从零搭建团队](#3-管理员从零搭建团队)
4. [成员：加入团队](#4-成员加入团队)
5. [日常使用](#5-日常使用)
6. [资源类型与发布方式](#6-资源类型与发布方式)
7. [常见问题与踩坑记录](#7-常见问题与踩坑记录)
8. [命令速查表](#8-命令速查表)

---

## 1. 核心概念

### 两个仓库的关系

这套方案涉及两个完全独立的 GitHub 仓库，理解它们的分工是第一步：

| 仓库 | 定位 | 谁维护 | 存什么 |
|------|------|--------|--------|
| `Tencent/teamai-cli` | **工具（引擎）** | 腾讯官方开源 | CLI 源码，提供 `teamai` 命令 |
| `xixi2402/myteam-teamai` | **数据仓库（内容）** | 你自己 | `teamai.yaml`、`skills/`、`rules/`、`members/` 等团队资源 |

**类比**：`teamai-cli` 相当于 Git 软件本身，`myteam-teamai` 相当于用 Git 管理的一个项目仓库。引擎负责把内容送到每个成员那里，但两者是分开的。

### 三层能力

TeamAI 基于 Git 提供三层能力：

- **Team Execution**：skills、rules、culture、agents、hooks、MCP、workflows、env、models
- **Team Context**（beta）：learnings、代码知识图谱、teamwiki
- **Team Improvement**（beta）：usage、sessions、scorers、benchmarks

### 关键原则

- 团队仓库**只放 Agent 资源**，不放业务代码
- 成员本机只保留一份同步副本
- 一次初始化，后续会话自动同步最新资源

---

## 2. 环境准备

### 必需组件

| 组件 | 版本要求 | 本机状态 |
|------|----------|----------|
| Node.js | ≥ 20 | v22.23.4 ✓ |
| teamai CLI | 最新 | v0.31.0 ✓ |
| gh CLI（GitHub 命令行） | 任意 | v2.106.1 ✓（手动安装） |

### 安装命令

```bash
# 安装 teamai CLI
npm install -g teamai-cli

# 验证
node --version
teamai --version
```

### gh CLI 登录（关键）

`teamai init` 需要 GitHub 命令行凭证，网页登录不够。两种方式：

**方式 A：设备码登录（推荐，无需令牌）**
```bash
gh auth login --web --git-protocol https
```
运行后会给出一次性验证码和网址，在浏览器批准即可。

**方式 B：Personal Access Token（代理受限时的备选）**
1. 打开 https://github.com/settings/tokens/new
2. 勾选权限：`repo`、`read:org`、`gist`
3. 生成令牌后：
```bash
echo "你的令牌" | gh auth login --with-token
```

> ⚠️ 本机实测：设备码登录被代理拦截，且申请的 PAT 缺少 `read:org`，最终通过直接写入 `hosts.yml` 持久化认证。详见[踩坑记录](#7-常见问题与踩坑记录)。

---

## 3. 管理员：从零搭建团队

### 步骤 1：创建空仓库

在 GitHub 新建空仓库，建议命名 `<团队名>-teamai`。

- **不要**勾选初始化 README / .gitignore
- 保持仓库完全为空

### 步骤 2：初始化

```bash
cd /path/to/your-workspace

# 工作区级（推荐，资源只在本项目生效）
teamai init https://github.com/你的账号/你的团队仓库

# 或用户级（所有项目都能用团队资源）
teamai init https://github.com/你的账号/你的团队仓库 --scope user
```

初始化会完成：
- 创建 `.teamai/config.yaml` 配置
- 克隆团队仓库到 `.teamai/team-repo/`
- 注册你为团队成员
- 创建 `teamai.yaml` 默认配置并推送到远端
- 注入各 AI 工具的 hooks

### 步骤 3：验证

```bash
teamai status      # 查看配置与资源状态
teamai doctor      # 诊断配置与 hooks
teamai hooks list  # 查看各工具 hook 安装情况
```

### 步骤 4：邀请成员

在 GitHub 仓库设置里给成员**分支写权限**，主干保持保护。然后发送邀请话术：

```
加入我们的 TeamAI 团队，仓库地址 https://github.com/你的账号/你的团队仓库
请发送：/teamai 帮我加入团队的 TeamAI，仓库地址是 https://github.com/你的账号/你的团队仓库
```

---

## 4. 成员：加入团队

### 前置条件

- 已安装 Node.js ≥ 20 和 teamai CLI
- 已获得管理员提供的仓库地址和写权限
- 已登录 GitHub CLI

### 加入命令

```bash
teamai init https://github.com/你的账号/你的团队仓库
```

### 重要说明

`teamai init` **不会**立即复制团队资源。资源在以下时机到达：
- 下次打开 AI 工具会话时自动同步
- 或手动运行 `teamai pull`

---

## 5. 日常使用

### 核心命令

```bash
teamai pull        # 同步团队资源到本地 AI 工具
teamai push        # 发布本地资源到团队
teamai status      # 查看本地与团队差异
teamai doctor      # 诊断配置问题
teamai list        # 列出资源（skills|rules|docs|env|agents|hooks|mcp）
teamai recall <q>  # 搜索团队已沉淀的知识
```

### 会话中直接使用

在 WorkBuddy / Claude Code 等工具里，直接用自然语言：

```
/teamai 帮我管理团队
/teamai 帮我把 xxx skill 分享给团队
/teamai 打开 TeamAI 看板
/teamai Uninstall TeamAI
```

### 改动保护机制

- `teamai pull` 会保留你改过的 skill/rule 副本（命名为 `Kept <path>`）
- 想发布改动用 `teamai push`
- 想放弃改动接受团队版本：删掉本地副本后 `teamai pull --force`

---

## 6. 资源类型与发布方式

### 发布 Skill

1. 在工作区工具目录创建 skill：
```
.claude/skills/my-skill/SKILL.md
```

2. Skill 文件格式：
```markdown
---
name: my-skill
description: "一句话说明做什么、何时用"
---

# My Skill

给 AI 执行的步骤说明。
```

3. 发布：
```bash
teamai push --skill .claude/skills/my-skill
# 或放到共享根目录
teamai push --skill .claude/skills/my-skill --shared
```

### 发布 Rule

在工作区创建 `.claude/rules/xxx.md`（可用 `paths:` frontmatter 限定路径），然后 `teamai push`。

### 发布 Learning（经验沉淀）

```bash
teamai contribute --file ./my-learning.md --title "问题描述"
```

文档会进入团队的 `learnings/`，并可通过 `teamai recall` 搜索。

### 已发布的示例

`code-review-checklist` — 结构化代码审查清单，包含 5 个审查维度（正确性、边界条件、安全性、可维护性、性能）和分级输出格式。

---

## 7. 常见问题与踩坑记录

> 以下为本机实际搭建过程中遇到的问题和解决方案，具有参考价值。

### 问题 1：git 走代理持续 502

**现象**：`git clone` / `git pull` / `git fetch` 报 `CONNECT tunnel failed, response 502`，但 GitHub 网页和 API 可访问。

**原因**：本机代理（127.0.0.1:11499）对 `github.com` 的 git 请求不稳定，间歇性 502。

**解决**：
- 多次重试，等待代理恢复
- 或用 GitHub API 直接操作文件（见问题 3）

### 问题 2：gh 设备码登录失败

**现象**：`gh auth login --web` 报 `Post "https://github.com/login/device/code": Bad Gateway`。

**原因**：代理拦截 POST 请求。

**解决**：改用 PAT 令牌方式，或直接写入 gh 配置文件：

```yaml
# C:\Users\<用户名>\AppData\Roaming\GitHub CLI\hosts.yml
github.com:
    oauth_token: ghp_你的令牌
    user: 你的用户名
    git_protocol: https
```

### 问题 3：teamai push 因网络无法刷新仓库

**现象**：`teamai push` 提示 `Cannot place new skills: the team repo could not be refreshed`。

**解决**：用 GitHub API 直接发布文件，绕过 git：

```bash
content=$(base64 -w 0 path/to/SKILL.md)
gh api --method PUT "repos/owner/repo/contents/skills/my-skill/SKILL.md" \
  -f message="feat: add my-skill" \
  -f content="$content" \
  -f branch="main"
```

### 问题 4：WorkBuddy hooks 注入被拒

**现象**：`teamai doctor` 显示 `teamai hooks in workbuddy settings` 失败。

**原因**：系统权限策略拒绝写入 `.workbuddy/settings.json`。

**影响**：不影响 TeamAI 核心功能，只是 WorkBuddy 不会在会话启动时自动触发同步，手动 `teamai pull` 仍可用。

### 问题 5：PAT 权限不足

**现象**：`gh auth login --with-token` 报 `missing required scope 'read:org'`。

**原因**：申请 PAT 时只勾选了 `repo`。

**解决**：重新生成 PAT，勾选完整权限：`repo`、`read:org`、`gist`。

### 🔐 安全提醒

本次搭建过程中，PAT 令牌曾明文出现在对话中并写入配置文件。建议：
1. 在 https://github.com/settings/tokens 撤销旧令牌
2. 重新生成并更新本地配置
3. 不要把令牌发给任何人或提交到仓库

---

## 8. 命令速查表

| 命令 | 用途 |
|------|------|
| `teamai init <url>` | 初始化团队（管理员/成员通用） |
| `teamai pull` | 同步团队资源到本地 |
| `teamai push` | 发布本地资源到团队 |
| `teamai push --skill <path>` | 发布指定 skill |
| `teamai status` | 查看资源状态 |
| `teamai doctor` | 诊断配置问题 |
| `teamai list skills` | 列出 skills |
| `teamai recall <q>` | 搜索团队知识 |
| `teamai contribute --file <f>` | 发布 learning |
| `teamai hooks inject` | 重新注入 hooks |
| `teamai skill get core` | 加载核心工作流指引 |
| `teamai dashboard` | 打开团队看板 |

---

## 附录：本机配置清单

| 项目 | 值 |
|------|-----|
| 工作区 | `C:/Users/14183/WorkBuddy/2026-12-07-15-08-52` |
| 工具源码 | `teamai-cli/`（commit `8ed952d4`） |
| 团队配置 | `.teamai/config.yaml` |
| 团队仓库副本 | `.teamai/team-repo/` |
| 工具目录 | `.claude/skills/`、`.workbuddy/skills/` |
| 团队仓库 | https://github.com/xixi2402/myteam-teamai |
| 当前成员 | xixi2402（管理员） |
| 已发布 skill | code-review-checklist |

---

*文档版本：2026-12-07*
