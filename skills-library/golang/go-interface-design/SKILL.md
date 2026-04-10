---
name: go-interface-design
description: |
  Use when designing or implementing Go interfaces, repositories, or service layers.
  Enforces Go interface best practices: interface belongs to consumer, small interfaces, implicit satisfaction.
  Invoke when creating new services, repositories, or any type that needs an interface.
origin: rune
---

# Go 接口设计规范

## 核心原则：接口属于调用方

```go
// ✅ 正确：interface 定义在使用它的包（service 层）
// internal/service/order_service.go
type OrderRepository interface {
    FindByID(ctx context.Context, id string) (*Order, error)
    Save(ctx context.Context, order *Order) error
}

// internal/repo/order_repo.go（实现，不引用 interface）
type orderRepo struct { db *gorm.DB }
func (r *orderRepo) FindByID(...) {}  // 隐式满足 interface
func (r *orderRepo) Save(...) {}

// ❌ 错误：interface 定义在实现方的包（Java 风格）
// internal/repo/order_repo.go
type OrderRepository interface { ... }  // 不要这样做
type orderRepo struct{}
func (r *orderRepo) FindByID(...) {}
```

## 接口粒度

```go
// ✅ 好：小而专注的接口
type OrderReader interface {
    FindByID(ctx context.Context, id string) (*Order, error)
    FindByUserID(ctx context.Context, userID string) ([]*Order, error)
}

type OrderWriter interface {
    Save(ctx context.Context, order *Order) error
    Delete(ctx context.Context, id string) error
}

// ❌ 差：大而全的接口（难以 mock，难以测试）
type OrderRepository interface {
    FindByID(...)
    FindByUserID(...)
    Save(...)
    Delete(...)
    Update(...)
    Count(...)
    // ...
}
```

## 依赖注入

```go
// ✅ 正确：通过 interface 注入依赖
type OrderService struct {
    repo   OrderRepository  // interface，不是具体类型
    cache  OrderCache
    logger *zap.Logger
}

func NewOrderService(repo OrderRepository, cache OrderCache, logger *zap.Logger) *OrderService {
    return &OrderService{repo: repo, cache: cache, logger: logger}
}

// ❌ 错误：直接依赖具体实现
type OrderService struct {
    repo *repo.OrderRepo  // 具体类型，无法 mock
}
```

## Mock 策略

使用 interface 的最大价值是测试时可以 mock：

```go
// 直接手写 mock（推荐，简单明了）
type mockOrderRepo struct {
    findByIDFunc func(ctx context.Context, id string) (*Order, error)
}

func (m *mockOrderRepo) FindByID(ctx context.Context, id string) (*Order, error) {
    return m.findByIDFunc(ctx, id)
}
```

## Wire 集成

如果项目使用 Wire，新增依赖时：
1. 在 interface 定义文件中添加 interface
2. 在 `cmd/api/wire.go` 中添加 Provider
3. 运行 `make wire` 重新生成

不要手动 `new()` 或使用全局变量注入。
