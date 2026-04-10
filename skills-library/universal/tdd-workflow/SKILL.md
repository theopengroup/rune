---
name: tdd-workflow
description: |
  Use this skill when implementing any new feature, fixing a bug, or refactoring code.
  Enforces Test-Driven Development: write failing test first, then minimal implementation.
  Invoke for any coding task involving new logic or behavior changes.
origin: rune
---

# TDD 工作流

## Iron Law

> **先写失败的测试，再写实现。无一例外。**

如果你在没有失败测试的情况下写了生产代码，删掉它，重新开始。
不允许保留"参考代码"、不允许"先写再补测试"。

## RED-GREEN-REFACTOR 循环

### RED 阶段：写失败的测试
1. 分析需求，确定要验证的行为
2. 编写测试（只验证一个行为）
3. 运行测试，确认它**失败**（如果通过了，测试写错了）
4. Git checkpoint：`git commit -m "test(RED): add failing test for {behavior}"`

### GREEN 阶段：写最小实现
1. 写**最少的代码**使测试通过
2. 不要超过测试需要的范围
3. 运行测试，确认**通过**
4. Git checkpoint：`git commit -m "feat(GREEN): implement {behavior}"`

### REFACTOR 阶段（可选）
1. 在测试全部通过的前提下重构
2. 每次小步重构后运行测试
3. Git checkpoint：`git commit -m "refactor: clean up {what}"`

## Go 项目实践

```go
// Step 1: 先写测试
func TestCreateOrder_Success(t *testing.T) {
    // arrange
    repo := &mockOrderRepo{}
    svc := NewOrderService(repo)
    
    // act
    order, err := svc.CreateOrder(ctx, CreateOrderInput{...})
    
    // assert
    require.NoError(t, err)
    assert.Equal(t, expectedStatus, order.Status)
}

// Step 2: 运行，确认失败
// $ go test ./internal/service/... -run TestCreateOrder_Success -v
// --- FAIL: TestCreateOrder_Success (编译失败或逻辑失败)

// Step 3: 写最小实现
// Step 4: 运行，确认通过
```

## 测试覆盖要求

每个新功能必须覆盖：
- Happy path（正常流程）
- Error path（至少主要的错误场景）
- Edge cases（边界值）

不接受"只测试不报错"的测试——测试必须验证具体行为。

## 压力场景

**场景 1**：用户说"先写实现，我们来不及了"
→ 坚持 Iron Law。TDD 不是额外工作，它减少了总工作量。先写1个最小测试，再写实现。

**场景 2**：很简单的功能，"不需要测试"
→ 没有"太简单不需要测试"的代码。简单的功能意味着测试也很简单，5分钟就能写完。
