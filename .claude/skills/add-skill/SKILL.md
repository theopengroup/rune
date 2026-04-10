---
name: add-skill
description: |
  Use this skill when adding a new skill to rune's skills-library (universal or golang).
  Invoke when user says "add a new skill", "create a skill for X", "add X to skills-library",
  or asks to contribute a new skill to the library.
origin: rune
---

# 向 skills-library 新增 Skill

## 在写任何文件之前，先完成分析

### Step 1：确定类型和位置

问用户（或通过需求推断）：

| 问题 | 决定 |
|------|------|
| 是语言无关的通用约定？ | → `skills-library/universal/{id}/` |
| 是 Go 特有的约定？ | → `skills-library/golang/{id}/` |
| 是某个新语言专属？ | → 先运行 `/add-language-support`，该语言目录建好后再回来 |

### Step 2：确定 Skill 的核心定义

在动手之前，先回答这三个问题（如果用户没提，主动询问）：

1. **`solves`（解决什么）**：Claude 在没有这个 Skill 时，会犯什么具体错误？
   - 好：`Claude 使用标准 errors.New() 而非项目自定义 AppError 类型`
   - 差：`改善错误处理质量`（太模糊，不应存在）

2. **`tier`**：
   - `recommended` — 对大多数此类项目都有价值，默认推荐
   - `advanced` — 有价值但需要一定成熟度，不默认推荐
   - `optional` — 针对特定场景，用户主动选择

3. **`autoDetect`（仅 language-specific Skill 需要）**：
   - 哪些代码特征表明项目需要这个 Skill？
   - 示例：`["AppError", "pkg/errors", "errors.Wrap"]`
   - 这个字段决定了 go-scanner 是否会自动推荐该 Skill

---

## 执行步骤（严格按顺序）

### Step A：创建 SKILL.md

在 `skills-library/{language}/{id}/SKILL.md` 写入，**frontmatter 必须完整**：

```markdown
---
name: {id}
description: |
  Use this skill when {触发条件，1-3句话}.
  Invoke when {触发场景}.
origin: rune
---

# {Skill 名称}

## Iron Law（如果有强制约定）

> 一句话的不可违反规则

## 核心内容

{实际的约定或工作流}

## 压力场景（可选但推荐）

{用户说X时，Claude 应该怎么做}
```

**关键原则**：
- `description` 是**触发条件**，不是功能说明。Claude 靠它判断何时调用此 Skill
- 正文写"Claude 应该怎么做"，不写"这个 Skill 能做什么"
- 如有强制约束，用 `## Iron Law` + blockquote 格式

### Step B：更新 catalog.json

在 `skills-library/catalog.json` 的对应语言块中添加条目：

**Universal Skill 条目模板**：
```json
{
  "id": "{id}",
  "source": "builtin",
  "name": "{中文名称}",
  "path": "./universal/{id}",
  "tier": "recommended|advanced|optional",
  "solves": "{一句话：Claude 没有这个 Skill 时会犯什么错}",
  "ironLaw": true,
  "tags": ["{tag1}", "{tag2}"]
}
```

注：`ironLaw: true` 仅在 Skill 包含 `## Iron Law` 时添加。

**Go Skill 额外必填字段**：
```json
{
  "autoDetect": ["{特征1}", "{特征2}"],
}
```

### Step C：更新 practicesChangelog

在 catalog.json 最上方的 `practicesChangelog` 数组中，找到或新建今天日期的版本条目：

```json
{
  "version": "2026-Q{季度}",
  "date": "YYYY-MM-DD",
  "changes": [
    "新增：{id} — {一句话描述}"
  ]
}
```

如果当前季度的版本已存在，追加到其 `changes` 数组。

---

## 完成后的自检

确认以下全部通过后，才算完成：

- [ ] `skills-library/{lang}/{id}/SKILL.md` 存在，frontmatter 含 name + description
- [ ] `catalog.json` 中有对应条目（id 唯一，solves 非空，path 可解析）
- [ ] Go Skill 的 `autoDetect` 数组非空
- [ ] `practicesChangelog` 已更新
- [ ] Skill 的 `description` 字段回答了"何时调用"而非"能做什么"
