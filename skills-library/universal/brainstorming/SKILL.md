---
name: brainstorming
description: |
  Use this skill at the start of any non-trivial feature, new module, or significant change.
  Enforces design-first approach: explore requirements, propose approaches, get approval before coding.
  Invoke when user says "let's build X", "I need a feature that...", or starts a new development task.
origin: rune
---

# 设计优先（Brainstorming）

<HARD-GATE>
在收到明确的设计批准之前，不允许调用任何实现技能、编写任何代码、或脚手架任何项目结构。
无论需求看起来多么简单，都适用此规则。
</HARD-GATE>

## 执行流程

### Step 1：探索上下文

在询问用户任何问题之前，先自己搜集信息：
- 读取相关代码文件
- 理解现有架构和约定
- 识别可复用的现有模式

### Step 2：澄清问题（每次只问一个）

不要一次问多个问题。每次提问后等待回答，再问下一个。

重点澄清：
- 核心业务目标（不是技术实现）
- 边界条件和错误场景
- 与现有系统的集成点
- 性能和扩展性要求（如有）

### Step 3：提出 2-3 个方案

每个方案包含：
- 方案名称和一句话描述
- 主要优点
- 主要权衡
- 对现有代码的影响范围

**格式**：
```
方案 A：{name}
  做法：{approach}
  优点：{pros}
  权衡：{cons}
  影响范围：{files/modules}

方案 B：{name}
  ...
```

### Step 4：设计文档

用户选择方案后，写设计文档：

```markdown
## {Feature Name} 设计文档

### 目标
{what we're building and why}

### 方案选择
{chosen approach and rationale}

### 接口设计
{API signatures, data structures}

### 数据流
{how data flows through the system}

### 错误处理
{error cases and how they're handled}

### 测试策略
{what needs to be tested and how}

### 影响范围
{files to create/modify}
```

### Step 5：设计评审（HARD-GATE）

展示设计文档后，明确等待用户批准：

```
设计文档已完成。

你批准这个设计吗？
[A] 批准，开始实现
[E] 需要修改：{指出修改点}
[N] 重新讨论
```

**收到明确的 [A] 批准信号后**，才调用 `writing-plans` 技能开始拆解任务。

## 设计文档保存位置

`docs/designs/{feature-name}.md`

## 压力场景

**场景 1**："这个需求很简单，不需要设计"
→ 简单需求意味着设计文档也会很短。5分钟写完，价值在于对齐理解，而非文档本身。

**场景 2**："我已经知道怎么做了，直接写代码"
→ 告诉我你的方案，我来帮你写成设计文档（5分钟），然后再开始实现。
