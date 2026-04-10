## 测试规范

### 测试框架

{testingFrameworks}

### 运行测试

```bash
# 全量测试（必须）
{testCmd}

# 单个 suite
go test ./{testPkg}/... -run {SuiteName} -v

# 竞态检测（并发代码必须）
go test -race ./...
```

### Mock 策略

{mockStrategy}

### 测试质量要求

- 每个 public 方法必须有 happy path + error path 测试
- 测试必须验证具体行为，不接受空测试
- 禁止 `time.Sleep` 在测试中（使用 channel 或 context 同步）
- 测试间不允许共享状态

{customTestingNotes}

<!-- rune:module:testing -->
