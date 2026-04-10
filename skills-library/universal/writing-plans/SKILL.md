---
name: writing-plans
description: |
  Use this skill after design is approved to break down implementation into bite-sized tasks.
  Creates a structured plan where each step takes 2-5 minutes and includes test-first approach.
  Invoke after brainstorming approval, or when user asks to plan an implementation.
origin: rune
---

# 任务拆解计划

## 核心原则

每个任务步骤：
- 只做**一件事**
- 预计 **2-5 分钟**完成
- 包含**明确的完成标准**
- 遵循 **TDD 顺序**（测试在前）

## 计划格式

```markdown
## {Feature Name} 实现计划

### Task 1：{Component Name}

**涉及文件：**
- 新建：`internal/service/order_service.go`
- 修改：`internal/service/order_service_test.go:45-80`
- 修改：`cmd/api/wire.go`

**实现步骤：**

- [ ] Step 1：写失败测试 `TestCreateOrder_Success`
      运行：`go test ./internal/service/... -run TestCreateOrder -v`
      确认：测试失败（编译失败或逻辑失败均可）

- [ ] Step 2：实现 `CreateOrder` 最小逻辑
      运行：`go test ./internal/service/... -run TestCreateOrder -v`
      确认：测试通过

- [ ] Step 3：写错误场景测试 `TestCreateOrder_InvalidInput`
      确认：测试失败

- [ ] Step 4：实现错误处理逻辑
      确认：全部测试通过

- [ ] Step 5：提交
      `git commit -m "feat: implement CreateOrder with validation"`

### Task 2：{Next Component}
...
```

## 任务拆解规则

**好的拆法**：
- 按代码层次拆分（先 repo → 再 service → 再 handler）
- 每个接口独立一个任务
- 共享的工具函数单独一个任务

**不好的拆法**：
- "实现整个订单模块"（太大）
- "写所有测试"（测试应该在每个任务内）
- 不按层次随机划分

## 执行前确认

计划写完后，展示给用户审阅：

```
计划包含 {n} 个任务，预计 {total} 分钟。

是否开始执行？
[A] 开始，按顺序执行
[E] 调整计划
[S] 先保存计划，稍后执行
```

执行时，使用 TodoWrite 追踪每个步骤的完成状态。
