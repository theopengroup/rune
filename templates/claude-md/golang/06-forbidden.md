## 禁止操作

IMPORTANT: 以下操作在本项目中被明确禁止，遇到相关请求必须拒绝并说明原因。

### 禁止的工具和库

{forbiddenLibraries}

### 禁止的代码模式

{forbiddenPatterns}

### 禁止的操作

- 禁止 `git commit --no-verify`（不允许绕过代码检查）
- 禁止修改自动生成的文件（如 `wire_gen.go`）
- 禁止在生产代码中使用 `context.Background()`
{customForbiddenOps}

<!-- rune:module:forbidden -->
