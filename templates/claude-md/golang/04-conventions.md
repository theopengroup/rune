## 代码约定

### 错误处理

{errorHandlingConventions}

### 依赖注入

{diConventions}

### 日志

{loggingConventions}

### Context 传递

所有涉及 IO 操作的函数必须接受并传递 `context.Context` 作为第一个参数。
禁止在非 main/test 代码中使用 `context.Background()` 或 `context.TODO()`。

{customConventions}

<!-- rune:module:conventions -->
