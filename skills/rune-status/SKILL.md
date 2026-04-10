---
name: rune-status
description: |
  Use this skill when the user wants to check their current Rune transformation progress,
  view the maturity dashboard, or runs /rune-status.
  Shows maturity level, coverage metrics, pressure test pass rates, and next improvement actions.
  Invoke when user says: "Rune进展", "查看成熟度", "/rune-status", "我的AI编码配置怎么样了", 
  "show Rune dashboard", or similar.
---

# Rune 状态看板

## 执行流程

1. 读取项目根目录的 `.claude/rune-state.json`
2. 如果文件不存在，提示用户先运行 `/rune` 完成初始化
3. 解析状态数据，渲染以下看板

## 看板格式

```
📊 Rune 成熟度看板
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

当前等级：L{level} - {levelName}
上次更新：{lastUpdated}
实践版本：{practicesVersion}

总体覆盖度：{overall}%
  {coverageBar}

维度详情：
  开发转型   {devBar}  {devScore}%  {devStatus}
  测试转型   {testBar} {testScore}% {testStatus}
  运维转型   {opsBar}  {opsScore}%  {opsStatus}

Harness 层级分析：
  🟢 维护层   {maintenanceScore}%  （CLAUDE.md + Hooks + 基础 Skills）
  🟡 架构层   {architectureScore}% （Sub-agent 工作流 + 架构约定）
  🔴 行为层   {behavioralScore}%   （代码质量 + 团队习惯适配）

技能概况：
  已安装：{installedSkills} 个
  压力测试：{passingTests}/{totalTests} 通过

对标行业基准：
  你的 AI 代码贡献率约 {aiContribRate}%
  行业平均：25%  优秀团队：40-60%

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
待改进项（按 ROI 排序）：
{improvementItems}
```

## 状态文件路径

`.claude/rune-state.json`（项目根目录，可 commit 追踪）

## 改进建议逻辑

- 压力测试失败 → 提示强化对应 CLAUDE.md 措辞
- Harness 架构层 < 60% → 提示完善子 Agent 工作流
- AI 代码贡献率低于行业均值 → 提示使用频率不足，给出使用建议
- 有可用的 `practicesVersion` 升级 → 提示一键升级
