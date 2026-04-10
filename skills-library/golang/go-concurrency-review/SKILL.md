---
name: go-concurrency-review
description: |
  Use when writing or reviewing any Go code involving goroutines, channels, mutexes, or shared state.
  Reviews for data races, goroutine leaks, and common concurrency anti-patterns.
  Invoke when user writes code with `go func`, channels, sync primitives, or concurrent access to shared data.
origin: rune
---

# Go 并发安全审查

## Iron Law

> 不允许在未经并发安全审查的情况下合并含有 goroutine 或共享状态的代码。

## 必须检查的五个维度

### 1. 数据竞争（Data Race）

```go
// ❌ 危险：多 goroutine 读写共享 map
var cache = make(map[string]string)
go func() { cache["key"] = "value" }()  // race condition!
val := cache["key"]

// ✅ 安全：使用 sync.Map 或 Mutex 保护
var cache sync.Map
go func() { cache.Store("key", "value") }()
val, _ := cache.Load("key")
```

**检查方式**：运行 `go test -race ./...`，零容忍 race condition。

### 2. Goroutine 泄漏

```go
// ❌ 危险：goroutine 永不退出
func processItems(items []Item) {
    for _, item := range items {
        go process(item)  // 如果 process 阻塞，goroutine 永远存活
    }
}

// ✅ 安全：使用 context 控制生命周期
func processItems(ctx context.Context, items []Item) {
    for _, item := range items {
        go func(i Item) {
            select {
            case <-ctx.Done():
                return
            default:
                process(i)
            }
        }(item)
    }
}
```

### 3. Channel 方向和关闭

```go
// ✅ 限制 channel 方向
func producer(ch chan<- int) { ch <- 1 }    // 只写
func consumer(ch <-chan int) { v := <-ch }  // 只读

// ✅ 只由发送方关闭 channel
// ❌ 不要在接收方关闭，不要关闭已关闭的 channel
```

### 4. sync.WaitGroup 使用

```go
// ✅ 正确：Add 在 goroutine 启动之前调用
var wg sync.WaitGroup
for _, item := range items {
    wg.Add(1)              // 在 go 之前 Add
    go func(i Item) {
        defer wg.Done()
        process(i)
    }(item)
}
wg.Wait()

// ❌ 错误：Add 在 goroutine 内部调用（可能在 Wait 后才执行）
for _, item := range items {
    go func(i Item) {
        wg.Add(1)  // 危险！
        defer wg.Done()
    }(item)
}
```

### 5. Context 传递

```go
// ✅ 所有需要取消的操作都接受 context
func (s *Service) ProcessOrder(ctx context.Context, id string) error {
    return s.repo.FindByID(ctx, id)  // 传递 context
}

// ❌ 不允许在生产代码中使用 context.Background()（只在 main 和测试中）
func (s *Service) ProcessOrder(id string) error {
    return s.repo.FindByID(context.Background(), id)  // 丢失取消能力
}
```

## 代码审查 Checklist

在提交任何含并发的代码前，确认：

- [ ] 运行过 `go test -race ./...`，无竞态报告
- [ ] 所有 goroutine 都有退出机制（context / channel / WaitGroup）
- [ ] Mutex 加锁范围最小化
- [ ] Channel 方向有明确限制
- [ ] 没有在 goroutine 中捕获循环变量（Go 1.22 前的经典 bug）
