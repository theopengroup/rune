# rune — Claude Code Plugin Harness

## 项目概述

rune 是一个 **Claude Code 插件**，通过多 Agent 协作引导开发团队系统化完成 AI 辅助开发转型。核心产出是为目标项目建立完整的 Harness：CLAUDE.md + Skills + Agent 工作流。

这个仓库本身是插件的**源码仓库**，不是目标项目。修改此仓库等同于修改"向导本身"，每次变更都会影响所有通过 rune 服务的开发者。

**安装路径**：`~/.claude/plugins/rune/`  
**触发命令**：`/rune`、`/rune-status`、`/rune-update`

---

## 目录结构与职责

```
rune/
├── skills/                   # 对外暴露的 Claude Code 技能入口（3个）
│   ├── rune-setup/           # /rune 主入口，启动转型向导
│   ├── rune-status/          # /rune-status 成熟度看板
│   └── rune-update/          # /rune-update 持续演进
├── agents/                   # 多 Agent 角色定义（7个）
│   ├── transformation-planner.md  # 总协调，扫描+路线图+状态维护
│   ├── dev-transformer.md         # 开发转型：CLAUDE.md + Skills + 工作流
│   ├── test-transformer.md        # 测试转型：测试策略 + TDD
│   ├── ops-transformer.md         # 运维转型：CI/CD + 部署
│   ├── go-scanner.md              # Go 项目深度扫描，输出结构化 JSON
│   ├── spec-reviewer.md           # 需求/规格审查
│   └── code-quality-reviewer.md   # 代码质量审查
├── skills-library/           # 可安装到目标项目的技能库
│   ├── catalog.json          # Skills 目录，权威来源（版本 + 安装逻辑）
│   ├── universal/            # 语言无关通用技能（5个）
│   └── golang/               # Go 专属技能（5个）
├── hooks/                    # 生命周期钩子（可执行脚本）
│   ├── hooks.json            # 钩子注册表
│   ├── session-start         # 注入 Rune 状态
│   ├── block-no-verify       # 阻止 git commit --no-verify
│   └── post-write-hint       # 写文件后提示运行测试
├── templates/                # CLAUDE.md 生成模板（按语言分模块）
│   └── claude-md/golang/     # 01-07 模块，按重要性排序
└── .claude-plugin/
    ├── plugin.json           # 插件元数据（skill + agent 注册表）
    └── marketplace.json      # 市场上架信息
```

---

## 核心约定

### Skill 文件格式

每个 Skill 必须是 `SKILL.md`，放在独立目录下，带有 YAML frontmatter：

```markdown
---
name: skill-name           # 机器可读标识符，用于注册
description: |             # 触发条件描述，供 Claude 判断何时调用
  Use this skill when...
origin: rune               # 来源标记（rune / ecc / superpowers / custom）
---

# Skill 内容
```

- `description` 是触发条件描述，**必须说明何时调用**，不是功能介绍
- 技能正文只写"Claude 应该怎么做"，不写"这个技能能做什么"

### Agent 文件格式

每个 Agent 是独立的 `.md` 文件，带有 frontmatter：

```markdown
---
name: agent-name
description: |
  调用时机描述（英文，供路由判断）
model: claude-opus-4-6      # 复杂协调用 opus，分析用 sonnet
tools: ["Read", "Grep", "Glob", "Bash"]   # 最小权限原则
---

Agent 指令内容（中文）
```

- **orchestrator agent**（如 transformation-planner）用 `claude-opus-4-6`
- **分析类 agent**（如 go-scanner）用 `claude-sonnet-4-6`
- tools 列表遵循**最小权限**：只声明实际需要的工具，写操作（`Write`, `Edit`）需显式声明

### catalog.json 约定

`skills-library/catalog.json` 是 Skills 的权威目录，新增 Skill 必须同步更新：

- `builtin` 块：本地维护的 Skills，`path` 指向本仓库相对路径
- `external` 块：第三方社区 Skills，运行时从网络拉取，**不打包进仓库**
- 每条 Skill 必须有 `solves` 字段（解决什么具体问题）
- Go 专属 Skills 必须有 `autoDetect` 字段（用于项目扫描时自动匹配）

### hooks 约定

钩子脚本放在 `hooks/` 目录，必须是**可执行文件**（`chmod +x`）。注册信息在 `hooks/hooks.json`，格式与 Claude Code `settings.json` 的 hooks 字段一致。

`hooks.json` 中每条钩子必须有唯一 `id`（格式：`rune:{name}`）和 `description`。

---

## 开发约定

### Confirm, Don't Generate 原则

这是 rune 的核心设计原则，也适用于修改 rune 本身：

**不允许**：一次性生成整个模块，然后让用户审阅  
**应该**：每次提议一个明确的变更，说明变更原因，等待确认

### 修改 Agent 时

- 修改 Agent 角色定义前，先理解该 Agent 在整体协作流程中的位置
- Agent 之间的交接协议（传递哪些上下文）需要同时更新上下游
- `transformation-planner` 是主协调器，修改其行为会影响整个转型流程

### 新增 Skill 到 skills-library

1. 在 `skills-library/universal/` 或 `skills-library/golang/` 下新建目录
2. 创建 `SKILL.md`（含 frontmatter）
3. 在 `catalog.json` 对应语言块中添加条目
4. 在 `catalog.json` 的 `practicesChangelog` 中记录变更

### 修改 plugin.json

`plugin.json` 是插件注册表，以下字段与 Claude Code 插件加载机制直接绑定：

- `skills`：数组，每项是 Skill 目录的相对路径（不含 `/SKILL.md`）
- `agents`：数组，每项是 Agent `.md` 文件的相对路径

**新增 Skill 或 Agent 后必须更新此文件**，否则不会被加载。

---

## 禁止操作

- **禁止**批量生成 CLAUDE.md 或 Skills 而不经过逐条确认流程（违反 Confirm, Don't Generate 原则）
- **禁止** `git commit --no-verify`（`block-no-verify` 钩子会阻断，这是有意设计）
- **禁止**直接修改目标项目的文件——rune 是引导工具，所有写入目标项目的操作必须经过用户确认
- **禁止**在没有 `solves` 字段的情况下向 `catalog.json` 添加 Skill（没有明确解决问题的 Skill 不应存在）
- **禁止**将第三方社区 Skill 的内容直接打包进 `skills-library/`——外部 Skill 运行时从网络拉取，源头在原仓库
- **禁止**修改 `hooks/hooks.json` 中 `id` 字段的格式（运行时用于幂等检查）

---

## 关键文件速查

| 文件 | 作用 |
|------|------|
| `skills-library/catalog.json` | Skills 目录权威来源，新增 Skill 必须更新 |
| `.claude-plugin/plugin.json` | 插件注册表，新增 skill/agent 必须更新 |
| `hooks/hooks.json` | 钩子注册表，与 `settings.json` hooks 格式一致 |
| `agents/transformation-planner.md` | 转型主协调器，修改影响全局流程 |
| `agents/dev-transformer.md` | 开发转型核心逻辑，含 CLAUDE.md 引导流程 |
| `templates/claude-md/golang/` | CLAUDE.md 模板分模块（01-07） |
