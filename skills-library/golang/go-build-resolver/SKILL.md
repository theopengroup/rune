---
name: go-build-resolver
description: |
  Use when Go build or test fails with compiler errors, linker errors, or dependency issues.
  Diagnoses and resolves common Go build failures systematically.
  Invoke when `go build`, `make build`, `go test`, or `make test` fails.
origin: rune
---

# Go 构建失败分析

## 诊断流程

遇到构建失败时，**不要猜测**，按以下步骤系统诊断：

### Step 1：读取完整错误信息

```bash
# 确保看到完整输出
make build 2>&1 | head -100
go build ./... 2>&1
```

完整读取错误信息，不要只看第一行。

### Step 2：错误类型分类

**类型 A：编译错误**
```
# 特征：文件名:行号:列号: error message
./internal/service/order.go:45:10: undefined: OrderStatus
```
→ 直接找到对应文件和行号修复

**类型 B：包导入错误**
```
cannot find package "github.com/xxx/yyy" in any of:
```
→ 检查 go.mod，运行 `go mod tidy`

**类型 C：依赖冲突**
```
ambiguous import: found package ... in multiple modules
```
→ 运行 `go mod graph | grep {package}` 分析依赖树

**类型 D：Wire 生成错误**
```
wire: ... inject ... has no provider for ...
```
→ 检查 wire.go 中的 Provider 是否完整

### Step 3：常见修复策略

| 错误类型 | 修复命令 |
|---------|---------|
| 依赖缺失 | `go get {package}@{version}` |
| 依赖不一致 | `go mod tidy` |
| vendor 不同步 | `go mod vendor` |
| Wire 需要重新生成 | `make wire` 或 `wire ./cmd/api/` |
| 接口未实现 | 查找缺少的方法签名 |
| 循环依赖 | `go build ./... 2>&1 | grep "import cycle"` |

### Step 4：验证修复

```bash
# 修复后验证
make build && echo "✅ Build passed"
make test && echo "✅ Tests passed"
```

## 不要做的事

- 不要随意升级依赖版本来"解决"编译错误
- 不要删除 go.sum 文件
- 不要手动修改 wire_gen.go（它是自动生成的）
- 不要忽略 `-race` 检测到的竞态问题
