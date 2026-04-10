---
name: rune-setup
description: |
  Use this skill when the user wants to set up AI-assisted development (Rune) for their project,
  start an Rune transformation, run /rune, or mentions wanting to improve their AI coding setup.
  This is the main entry point for the full Rune transformation wizard.
  Invoke immediately when user says: "setup AI coding", "Rune转型", "配置 Claude", "/rune", 
  "improve my AI development setup", or similar.
---

# Rune 转型向导

<HARD-GATE>
在做任何代码修改或生成任何配置文件之前，必须先完成项目扫描和开发者访谈。
绝对不允许在未经开发者逐条确认的情况下直接生成 CLAUDE.md 或安装 Skills。
</HARD-GATE>

## 执行流程

启动时，立即调用 `transformation-planner` agent，传递以下上下文：

```
任务：启动 Rune 转型向导
当前工作目录：[pwd]
用户输入：[用户的原始输入]
模式：首次 setup
```

`transformation-planner` 将负责：
1. 静默扫描项目（调用 `go-scanner` 或对应语言的扫描器）
2. 评估当前 Rune 成熟度
3. 展示覆盖度看板和转型路线图
4. 按 Phase 顺序调用领域专家 agent（dev / test / ops）
5. 最终生成 `rune-state.json` 并汇总成果

## 重要约定

- 每一条推荐必须附带「发现依据」（扫描到的具体证据）
- 开发者对每条推荐的选择（接受/修改/跳过）必须被记录
- 每完成5条约定，插入即时压力测试验证有效性
- 不允许批量生成——始终逐条确认
