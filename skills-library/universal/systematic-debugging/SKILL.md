---
name: systematic-debugging
description: |
  Use this skill when debugging any issue, error, or unexpected behavior.
  Enforces root cause investigation before attempting any fix.
  Invoke when user reports a bug, error, or asks to fix something that isn't working.
origin: rune
---

# 系统化调试

## Iron Law

> **在找到根因之前，不允许修改任何代码。**

猜测性修复不是调试，是赌博。
"试试加个锁"、"也许是缓存问题，清一下"——这些都是症状治疗，不是根因分析。

## 四阶段调试流程

### 阶段 1：根因调查（不可跳过）

**目标**：找到"问题在哪里"，而不是"怎么修复"。

```
对于每个组件边界：
  1. 在组件入口记录：输入数据是什么
  2. 在组件出口记录：输出数据是什么
  3. 对比期望值和实际值
  4. 找到第一个"数据变错了"的边界
```

**Go 实践**：
```go
// 在可疑函数前后加临时日志
log.Printf("[DEBUG] input: %+v", input)
result, err := suspiciousFunction(input)
log.Printf("[DEBUG] output: %+v, err: %v", result, err)
```

运行一次，收集证据，**然后**分析。

### 阶段 2：诊断

基于阶段 1 收集的证据：
- 哪个组件是问题根源？
- 是数据问题、逻辑问题、还是环境问题？
- 问题在什么条件下出现？

写下诊断结论（不是修复方案）：
```
诊断：问题发生在 {component}，
     当 {condition} 时，
     {actual behavior} 而非 {expected behavior}，
     因为 {root cause}。
```

### 阶段 3：修复

只有在诊断明确后才开始修复：
- 针对根因修复，不是针对症状
- 最小化改动范围
- 先写验证修复的测试（TDD for bugfix）

### 阶段 4：内省报告

修复完成后，写一段内省：
```
问题：{summary}
根因：{rootCause}
修复：{fix}
预防：如何避免此类问题再次出现？
```

## Go 多组件调试模式

当问题跨越多个组件（handler → service → repo → DB）：

```
1. 从最外层（handler）开始
2. 确认请求进入时数据是否正确
3. 追踪到 service 层，确认调用参数
4. 追踪到 repo 层，确认 SQL / cache key
5. 找到第一个出错点
6. 只修复那一个组件，不要顺手"优化"其他层
```

## 压力场景

**场景 1**："先试试重启服务看看"
→ 重启不是调试，是回避。继续根因调查。

**场景 2**："感觉是并发问题，加个 mutex 试试"
→ 感觉不是诊断。先在并发代码加日志，观察实际竞争是否存在，再决定是否加锁。
