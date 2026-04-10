---
name: validate-consistency
description: |
  Use this skill to validate that rune's registry files are consistent with the actual filesystem.
  Invoke when user asks "check consistency", "validate the harness", "are catalog and filesystem in sync",
  or before committing changes that touch agents/, skills-library/, skills/, or plugin.json.
origin: rune
---

# Rune 一致性校验

## 校验范围

1. **catalog.json ↔ skills-library/**：每个 builtin skill 目录都在 catalog 中有条目
2. **plugin.json ↔ agents/**：每个 agents/*.md 都在 plugin.json 中注册
3. **plugin.json ↔ skills/**：每个 skills/*/ 都在 plugin.json 中注册
4. **hooks.json ↔ hooks/**：每个注册的钩子脚本都存在且可执行

---

## 执行步骤

### Step 1：catalog.json ↔ skills-library/

```bash
# 找出 skills-library 中所有实际存在的 Skill 目录
find skills-library/universal skills-library/golang -name "SKILL.md" 2>/dev/null \
  | sed 's|/SKILL.md||' | sort
```

对比 `catalog.json` 中 `builtin.universal` 和 `builtin.golang` 数组的 `path` 字段（去掉 `./` 前缀后与上面结果对比）。

**报告格式**：
```
catalog.json ↔ skills-library/ 检查
  ✅ 已注册：{n} 个
  ❌ 目录存在但未注册（需补充 catalog 条目）：
     - skills-library/golang/go-xxx
  ❌ catalog 条目但目录不存在（需删除 catalog 条目或补充目录）：
     - skills-library/universal/xxx
```

验证每个已注册条目的必填字段：
- `id`：非空且唯一
- `solves`：非空（有具体解决的问题）
- `path`：对应目录实际存在
- Go Skill：`autoDetect` 数组非空

### Step 2：plugin.json ↔ agents/

```bash
# 所有实际存在的 agent 文件
find agents -name "*.md" | sort

# plugin.json 中注册的 agents
cat .claude-plugin/plugin.json | python3 -c "import json,sys; d=json.load(sys.stdin); [print(a) for a in d.get('agents',[])]"
```

对比两者，报告差异。

**报告格式**：
```
plugin.json ↔ agents/ 检查
  ✅ 已注册：{n} 个
  ❌ 文件存在但未注册：
     - agents/xxx.md
  ❌ 注册但文件不存在：
     - ./agents/xxx.md
```

### Step 3：plugin.json ↔ skills/

```bash
# 所有顶层 Skill 入口
find skills -mindepth 2 -maxdepth 2 -name "SKILL.md" | sed 's|/SKILL.md||' | sort

# plugin.json 中注册的 skills
cat .claude-plugin/plugin.json | python3 -c "import json,sys; d=json.load(sys.stdin); [print(s) for s in d.get('skills',[])]"
```

### Step 4：hooks.json ↔ hooks/ 脚本

```bash
# 检查每个注册的钩子命令是否存在且可执行
cat hooks/hooks.json | python3 -c "
import json, sys, os, stat
d = json.load(sys.stdin)
for event, hooks_list in d.get('hooks', {}).items():
    for hook_entry in hooks_list:
        for h in hook_entry.get('hooks', []):
            cmd = h.get('command', '').strip('\"').replace('\${CLAUDE_PLUGIN_ROOT}', '.')
            exists = os.path.exists(cmd)
            executable = exists and bool(os.stat(cmd).st_mode & stat.S_IXUSR)
            status = '✅' if executable else ('⚠️ 不可执行' if exists else '❌ 不存在')
            print(f'  {status}  {cmd}')
"
```

---

## 汇总报告格式

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Rune 一致性校验报告
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

catalog.json ↔ skills-library/   {✅ 通过 | ⚠️ {n} 项问题}
plugin.json ↔ agents/            {✅ 通过 | ⚠️ {n} 项问题}
plugin.json ↔ skills/            {✅ 通过 | ⚠️ {n} 项问题}
hooks.json ↔ hooks/              {✅ 通过 | ⚠️ {n} 项问题}

{如有问题，逐项列出修复建议}

总结：{全部通过，可以提交 | 有 {n} 项问题需要修复}
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

如有问题，提供具体的修复命令或需要编辑的文件行。
