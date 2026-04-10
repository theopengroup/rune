---
name: subagent-driven-dev
description: |
  Use this skill to execute implementation plans using fresh subagents for each task,
  with two-stage review (spec compliance then code quality) after each task.
  Invoke when a written plan is ready to be executed, especially for multi-task features.
origin: rune
---

# 子 Agent 驱动开发

## 核心设计

每个任务由**独立的新 subagent** 执行，避免上下文污染。
每个任务执行后进行**两阶段审查**：先规格合规，再代码质量。

## 执行流程

```
对计划中的每个 Task：
  1. 派遣 Implementer subagent
  2. 处理 subagent 状态
  3. [PASS] → 派遣 spec-reviewer
  4. [Spec PASS] → 派遣 code-quality-reviewer
  5. [Quality PASS] → 标记 Task 完成，进入下一个
```

## Implementer subagent 规格

每次派遣时传递：
```
任务：{task description}
涉及文件：{files to create/modify}
设计规格：{link to design doc}
项目约定：{key conventions from CLAUDE.md}
完成标准：{acceptance criteria}
```

## Implementer 状态处理

| 状态 | 处理方式 |
|------|---------|
| `DONE` | 进入 spec-reviewer |
| `DONE_WITH_CONCERNS` | 读取关注点，评估是否需要先解决 |
| `NEEDS_CONTEXT` | 提供缺失上下文，重新派遣 |
| `BLOCKED` | 评估阻碍：更多上下文 / 更强模型 / 拆分任务 |

## 模型选择指导

| 任务类型 | 推荐模型 |
|---------|---------|
| 机械实现（1-2个文件，清晰规格） | claude-haiku-4-5（快速省钱） |
| 集成任务（多文件，需要判断） | claude-sonnet-4-6 |
| 架构设计、复杂逻辑 | claude-opus-4-6 |
| 代码审查 | claude-sonnet-4-6 |

## 两阶段审查

**第一阶段：规格审查（spec-reviewer）**
- 只问：实现是否符合设计规格？
- 不评价代码质量
- PASS → 进入第二阶段；FAIL → 修复后重新审查

**第二阶段：代码质量审查（code-quality-reviewer）**
- 只问：代码质量是否达标？
- 只报告置信度 > 80% 的问题
- APPROVE → Task 完成；REQUEST_CHANGES → 修复后重新审查

## 并行执行

当多个任务**完全独立**时（不共享文件、不存在依赖），可以并行派遣：

```
parallel tasks:
  - task-3: 实现 UserRepo interface
  - task-4: 实现 EmailService interface

（这两个任务不共享文件，可以同时执行）
```

并行任务使用 worktree 隔离避免冲突。
