# 命名与元数据指南

## name 字段

### 硬性要求

- 最多 64 个字符
- 只能包含小写字母、数字和连字符（hyphen）
- 不能包含 XML 标签
- 不能包含保留字：`anthropic`、`claude`

### 命名风格

优先用动名词形式（verb-ing），一眼看出提供什么能力：

| ✅ 好 | ❌ 不好 |
|---|---|
| `processing-pdfs` | `helper` — 太模糊 |
| `reviewing-code` | `utils` — 太通用 |
| `test-driven-development` | `documents` — 没说清 |
| `analyzing-spreadsheets` | `tools` — 啥也没说 |
| `generating-commit-messages` | `anthropic-helper` — 含保留字 |
| `writing-your-skills` | `skill-writer` — 动词不明确 |

### 命名检查清单

- [ ] 是否 ≤64 字符？
- [ ] 是否全是小写字母、数字、连字符？
- [ ] 是否不含 anthropic / claude？
- [ ] 是否一看就知道提供什么能力？
- [ ] 是否用了动名词（verb-ing）形式？

---

## description 字段

### 为什么 description 关键

Agent 不会先读完每个 SKILL.md。它先看 description，判断该不该加载。description 写不好，Skill 就不会被正确触发。

### 必含三要素

1. **做什么** — Skill 提供什么能力
2. **什么时候用** — 用户说了什么、任务是什么类型时触发
3. **触发词** — 用户可能会用的关键词

### 好与坏的对比

```yaml
# ✅ 有能力、有场景、有触发词
description: >
  从 PDF 文件中提取文本和表格、填充表单、合并文档。
  在处理 PDF 文件或用户提及 PDF、表单、文档提取时使用。

# ✅ 简洁有力
description: >
  Expert code review of current git changes with a senior engineer lens.
  Detects SOLID violations, security issues, performance problems, and
  maintainability risks.

# ✅ 场景明确
description: >
  Use when implementing any feature or bug fix,
  before writing implementation code.

# ❌ 第一人称 + 触发不清
description: 我可以帮助您处理 PDF 文件

# ❌ 只写能力，不写时机
description: 处理 Excel 文件

# ❌ 只写概念，不写触发
description: Helps with test-driven development and writing better tests.

# ❌ 太泛
description: Helps review code and improve quality.

# ❌ 只写功能名
description: 生成提交消息。
```

### description 检查清单

- [ ] 是否说清了 Skill 做什么？
- [ ] 是否说清了什么场景下使用？
- [ ] 是否包含了用户可能说的触发词？
- [ ] 是否避免了第一人称（"我可以帮你..."）？
- [ ] 是否避免了过于宽泛的表述？
- [ ] 长度是否适中（不太短也不太臃肿）？
