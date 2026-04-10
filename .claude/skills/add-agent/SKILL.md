---
name: add-agent
description: |
  Use this skill when adding a new agent to rune's agents/ directory.
  Invoke when user says "add a new agent", "create an agent for X", "we need an agent that...",
  or when adding language-specific scanner agents (e.g., java-scanner, python-scanner).
origin: rune
---

# 向 agents/ 新增 Agent

## 在写任何文件之前，先完成架构分析

### Step 1：明确 Agent 的角色定位

回答以下问题后再动手：

| 问题 | 意义 |
|------|------|
| 这个 Agent 是 orchestrator 还是 specialist？ | orchestrator 用 opus，specialist 用 sonnet |
| 谁会调用它？（哪个 Agent 或 Skill） | 需要同步更新调用方的指令 |
| 它会调用其他哪些 Agent？ | 需要在指令中明确传递的上下文格式 |
| 它需要写文件还是只读？ | 决定 tools 列表是否包含 Write/Edit |

**模型选择规则**：

| Agent 类型 | 模型 |
|-----------|------|
| 总协调器（如 transformation-planner） | `claude-opus-4-6` |
| 语言扫描器、代码审查、规格审查 | `claude-sonnet-4-6` |
| 简单信息提取、格式化 | `claude-haiku-4-5-20251001` |

**Tools 最小权限原则**：只声明 Agent 实际需要的工具。
- 只读分析：`["Read", "Grep", "Glob"]`
- 需要运行命令（扫描）：加 `"Bash"`
- 需要写文件：加 `"Write"` 或 `"Edit"`

### Step 2：确认交接协议

如果这个 Agent 会被其他 Agent 调用，明确：
- **输入**：调用方会传入什么上下文（JSON 结构或文本格式）
- **输出**：这个 Agent 完成后产出什么（报告格式、状态文件、结束状态）

这两点必须在 Agent 的指令中明确写出，并同步更新调用方的指令。

---

## 执行步骤

### Step A：创建 Agent 文件

在 `agents/{name}.md` 写入，**frontmatter 4 个字段全部必填**：

```markdown
---
name: {name}
description: |
  {触发条件或调用时机，英文，供路由判断}.
  Invoked by {调用方} when {条件}.
model: claude-sonnet-4-6
tools: ["Read", "Grep", "Glob"]
---

你是 {角色描述}。

## 核心职责

{职责列表}

## {主要工作流程}

{具体的步骤和格式}

## 输出格式

{输出的具体结构}

## 结束状态

- `SUCCESS`：...
- `FAIL`：...
```

**关键原则**：
- `description` 用英文（Claude Code 路由系统依赖此字段做 Agent 选择）
- Agent 正文用中文（和 rune 其他 Agent 保持一致）
- 明确写出「结束状态」，让调用方能可靠处理返回值

### Step B：更新 plugin.json

在 `.claude-plugin/plugin.json` 的 `agents` 数组中添加：

```json
"./agents/{name}.md"
```

### Step C：更新调用方（如有）

如果这个 Agent 会被其他 Agent 调用，找到调用方（通常是 `transformation-planner.md`），在其指令中：
1. 添加对新 Agent 的调用说明
2. 明确传递的上下文格式
3. 明确处理新 Agent 返回结果的方式

---

## 完成后的自检

- [ ] `agents/{name}.md` 存在，frontmatter 含 name + description + model + tools
- [ ] `description` 是英文的触发/调用时机描述
- [ ] `model` 选择符合复杂度原则（orchestrator → opus，specialist → sonnet）
- [ ] `tools` 遵循最小权限（不包含不需要的写权限）
- [ ] `.claude-plugin/plugin.json` 的 agents 数组已添加此文件路径
- [ ] 调用方 Agent 的指令已同步更新（如有调用关系）
