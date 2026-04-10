# rune

> **Forge your AI development harness, one rune at a time.**

`rune` 是一个 Claude Code 插件，通过多 Agent 协作，引导开发团队系统化完成 AI 辅助开发转型——从 CLAUDE.md 编写、Skills 库建设到子 Agent 工作流设计，逐步建立属于自己项目的 AI 开发 Harness。

## 核心理念

**Harness First**：不只是生成文档，而是建立完整的约束 + 工具 + 反馈循环体系。

**Confirm, Don't Generate**：AI 分析项目证据 → 逐条推荐 → 开发者确认，每一行产出都经过开发者决策。

**Compounding Improvement**：每次改进防止一类未来失败，随时间复利增长。

## 安装

```bash
# 克隆到 Claude Code 插件目录
git clone https://github.com/your-org/rune.git ~/.claude/plugins/rune

# 或通过市场安装（配置后）
# /plugin marketplace add https://github.com/your-org/rune
# /plugin install rune@rune-marketplace
```

## 使用方式

| 命令 | 说明 |
|------|------|
| `/rune` | 启动 Rune 转型向导（首次使用） |
| `/rune-status` | 查看当前成熟度与覆盖度看板 |
| `/rune-update` | 基于近期使用反馈持续优化 Harness |

## 支持语言

| 语言 | 状态 |
|------|------|
| Go | ✅ 完整支持 |
| Java / Spring Boot | 🔜 规划中 |
| Python | 🔜 规划中 |

## 插件架构

```
rune/
├── skills/            # 对外暴露的触发入口
├── agents/            # 多 Agent 角色定义
├── skills-library/    # 内置可安装技能库
│   ├── universal/     # 语言无关通用技能
│   └── golang/        # Go 专属技能
├── hooks/             # 生命周期钩子
└── templates/         # CLAUDE.md 生成模板
```

## 多 Agent 设计

- **转型规划师**：扫描项目，制定路线图，协调各专家
- **开发转型专家**：CLAUDE.md + Skills + 开发工作流
- **测试转型专家**：测试策略 + TDD 工作流 + 测试 Harness
- **运维转型专家**：CI/CD 集成 + 部署工作流
- **Go 扫描器**：深度分析 Go 项目结构与约定

## Rune 成熟度等级

| 等级 | 名称 | AI 代码贡献率 |
|------|------|-------------|
| L1 | 初识 | < 10% |
| L2 | 工具化 | 10–25% |
| L3 | 系统化 | 25–40% |
| L4 | 流程化 | 40–60% |
| L5 | 智能化 | 60%+ |
