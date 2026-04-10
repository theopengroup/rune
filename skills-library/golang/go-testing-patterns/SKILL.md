---
name: go-testing-patterns
description: |
  Use when writing Go tests of any kind: unit tests, integration tests, or benchmarks.
  Enforces project-specific testing patterns, mock strategies, and test organization.
  Invoke for any Go test file creation or modification.
origin: rune
---

# Go 测试模式

## 测试组织（testify/suite）

```go
// ✅ 推荐：使用 suite 组织相关测试
type OrderServiceSuite struct {
    suite.Suite
    svc  *OrderService
    repo *mockOrderRepo
}

func (s *OrderServiceSuite) SetupTest() {
    s.repo = &mockOrderRepo{}
    s.svc = NewOrderService(s.repo)
}

func (s *OrderServiceSuite) TestCreateOrder_Success() {
    // arrange
    s.repo.findByIDFunc = func(...) { return nil, nil }
    
    // act
    order, err := s.svc.CreateOrder(s.ctx(), CreateOrderInput{...})
    
    // assert
    s.NoError(err)
    s.Equal(OrderStatusPending, order.Status)
}

func (s *OrderServiceSuite) TestCreateOrder_DuplicateOrder() {
    // 错误场景也必须测试
    s.repo.findByIDFunc = func(...) { return &Order{}, nil }
    
    _, err := s.svc.CreateOrder(s.ctx(), CreateOrderInput{...})
    s.Error(err)
    s.True(errors.IsCode(err, "ORDER_ALREADY_EXISTS"))
}

// 运行 suite
func TestOrderServiceSuite(t *testing.T) {
    suite.Run(t, new(OrderServiceSuite))
}
```

## Mock 策略

**优先级**：手写 mock > sqlmock > mockery（按复杂度选择）

```go
// 简单情况：手写 mock（最清晰）
type mockOrderRepo struct {
    createFunc func(ctx context.Context, order *Order) error
}
func (m *mockOrderRepo) Create(ctx context.Context, order *Order) error {
    if m.createFunc != nil {
        return m.createFunc(ctx, order)
    }
    return nil
}

// DB 层测试：使用 sqlmock
db, mock, err := sqlmock.New()
mock.ExpectQuery("SELECT").WillReturnRows(rows)

// Redis 测试：使用 miniredis
mr := miniredis.RunT(t)
client := redis.NewClient(&redis.Options{Addr: mr.Addr()})
```

## 测试辅助函数

```go
// 统一放在 internal/testutil/
func (s *BaseSuite) ctx() context.Context {
    return context.Background()
}

func NewTestDB(t *testing.T) *gorm.DB {
    // 初始化测试 DB（使用 sqlmock 或 testcontainers）
}

func MustLoadFixture(t *testing.T, path string) []byte {
    // 加载测试数据文件
}
```

## 运行测试

```bash
# 运行所有测试（必须用 make，不要直接 go test）
make test

# 运行单个 Suite
go test ./internal/service/... -run TestOrderServiceSuite -v

# 运行 Suite 中的单个方法
go test ./internal/service/... -run "TestOrderServiceSuite/TestCreateOrder_Success" -v

# 带竞态检测
go test -race ./...
```

## 测试质量标准

- 每个 public 方法至少1个 happy path + 1个 error path 测试
- 不允许空测试（`t.Log("ok")`）
- 不允许 `time.Sleep` 在测试中（使用 channel 同步）
- 不允许测试间共享状态（每个测试独立 setup）
