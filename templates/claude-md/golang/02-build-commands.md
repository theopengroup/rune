## 构建与运行

{buildTool} 是本项目的唯一构建入口，不要直接用 `go` 命令代替。

| 操作 | 命令 |
|------|------|
| 运行测试 | `{testCmd}` |
| 构建 | `{buildCmd}` |
| 启动服务 | `{runCmd}` |
| 代码检查 | `{lintCmd}` |
{additionalCmds}

**单独测试某个包**：`go test ./{pkgPath}/... -run {TestName} -v`

<!-- rune:module:build-commands -->
