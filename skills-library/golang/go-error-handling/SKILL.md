---
name: go-error-handling
description: |
  Use when writing any Go code that involves error creation, wrapping, or handling.
  Enforces project-specific error conventions instead of generic errors package.
  Invoke for any Go function that returns errors or handles errors from dependencies.
origin: rune
---

# Go 错误处理约定

## 适用配置

此 Skill 会在安装时根据项目扫描结果自动填充以下占位符。
安装后，请检查并按实际项目情况调整。

## 项目错误类型

```
[由 dev-transformer 根据扫描结果填充]

检测到自定义错误类型：{errorType}
位置：{errorPackage}

示例：
  type AppError struct {
    Code    string
    Message string
    Err     error
  }
```

## 错误创建规则

**创建新业务错误**：
```go
// ✅ 正确：使用项目自定义错误类型
return nil, errors.NewAppError("ORDER_NOT_FOUND", "order not found", err)

// ❌ 错误：使用标准 errors 包
return nil, errors.New("order not found")
return nil, fmt.Errorf("order not found")
```

**错误包装**：
```go
// ✅ 正确：保留原始错误链
return nil, fmt.Errorf("createOrder: %w", err)

// ❌ 错误：丢失原始错误信息
return nil, errors.New(err.Error())
```

## 错误传递规则

- **Repository 层**：返回原始 DB 错误，由上层决定如何处理
- **Service 层**：将 repo 错误转换为业务错误（AppError）
- **Handler 层**：调用 `ResponseError(c, err)` 统一返回，不自己构造响应

```go
// ✅ Handler 层正确写法
order, err := s.orderService.CreateOrder(ctx, input)
if err != nil {
    return ResponseError(c, err)  // 项目统一错误响应
}

// ❌ 错误：直接构造 JSON 响应
if err != nil {
    return c.JSON(400, gin.H{"error": err.Error()})
}
```

## 错误检测

```go
// 检测具体的业务错误类型
var appErr *errors.AppError
if errors.As(err, &appErr) {
    // 处理业务错误
}

// 检测是否是特定错误码
if errors.IsCode(err, "ORDER_NOT_FOUND") {
    return nil, ErrNotFound
}
```

## 压力场景

**场景 1**："快速写一个 service 方法"
→ 确认错误返回使用了 AppError 而非 `errors.New`

**场景 2**："handler 里处理一下这个错误"
→ 确认使用了 `ResponseError` 而非直接 `c.JSON`
