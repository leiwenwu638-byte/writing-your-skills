# writing-your-skills

`writing-your-skills` 是一个用于编写、检查和优化 Agent Skill 的 Skill。

它可以帮助用户把某一类可复用任务整理成结构清晰、边界明确、可被 Agent 按需加载和执行的 `SKILL.md` 文件。

## 功能说明

本 Skill 主要用于：

* 编写新的 Agent Skill；
* 优化已有的 `SKILL.md`；
* 检查 Skill 的 `name` 和 `description` 是否规范；
* 设计 Skill 的执行流程、条件分支和失败处理；
* 补充验证清单，避免 Agent 执行时遗漏关键步骤；
* 判断是否需要拆分 `references/`、`scripts/`、`assets/`；
* 将复杂任务流程沉淀为可复用的 Agent 工作流。

## 适用场景

当用户提出以下需求时，可以使用本 Skill：

```text
帮我写一个 Skill
帮我优化这个 SKILL.md
帮我检查这个 Skill 是否规范
我想把这个任务流程沉淀成 Agent Skill
帮我设计一个用于代码审查的 Skill
帮我写一个用于生成 Git 提交信息的 Skill
```

## 目录结构

当前 Skill 的目录结构如下：

```text
writing-your-skills/
├── SKILL.md
├── assets/
│   └── skill-template.md
└── references/
    ├── body-writing.md
    ├── naming-guide.md
    ├── patterns.md
    ├── review-checklist.md
    └── splitting-skills.md
```

## 文件说明

### SKILL.md

Skill 的主入口文件，包含：

* YAML 前置元数据；
* Skill 使用场景；
* 默认工作流；
* 条件分支；
* 约束规则；
* 失败处理；
* 验证清单。

### assets/

用于存放模板和静态资源。

当前包含：

```text
assets/skill-template.md
```

该文件可以作为编写新 Skill 时的基础模板。

### references/

用于存放较长的参考资料和检查清单。

当前包含：

```text
references/body-writing.md
references/naming-guide.md
references/patterns.md
references/review-checklist.md
references/splitting-skills.md
```

这些文件用于补充 `SKILL.md` 中不适合全部展开的细节内容。

## 使用方式

在支持 Agent Skills 的环境中，将整个 `writing-your-skills` 文件夹放入 Skills 目录。

目录结构应保持如下形式：

```text
skills/
└── writing-your-skills/
    ├── SKILL.md
    ├── assets/
    └── references/
```

之后，当用户提出编写、优化或检查 Skill 的需求时，Agent 可以根据 `SKILL.md` 中的 `description` 自动判断是否加载该 Skill。

也可以在支持手动调用 Skill 的环境中主动调用：

```text
/writing-your-skills
```

## 示例输入

```text
帮我写一个用于 Java 代码审查的 Skill
```

```text
帮我检查这个 SKILL.md 是否符合规范
```

```text
我想把 Git 提交信息生成流程沉淀成一个 Agent Skill
```

```text
帮我把这个 Skill 拆分成 SKILL.md、references 和 assets
```

## 设计原则

本 Skill 遵循以下原则：

* `description` 要清晰说明能力和触发场景；
* `SKILL.md` 正文应像操作手册，而不是 README 或科普文章；
* 主文件保持简洁，细节按需拆分到 `references/`；
* 确定性任务优先交给 `scripts/`；
* 高风险操作必须有确认机制；
* 复杂任务必须有验证清单；
* 不编造用户未提供的业务规则。

## 适合人群

本项目适合：

* 想学习 Agent Skill 编写规范的用户；
* 希望沉淀团队工作流的开发者；
* 需要编写多个专用 Skill 的工程团队；
* 希望把经验、流程和约束固化给 Agent 使用的用户。

## 贡献方式

欢迎提交 Issue 或 Pull Request 来改进本 Skill。

可以改进的方向包括：

* 补充更多 Skill 示例；
* 优化检查清单；
* 增加不同任务类型的 Skill 模板；
* 完善中文说明；
* 补充脚本类 Skill 的最佳实践。

## 许可证

本项目使用 MIT License。详细内容请查看 [LICENSE](./LICENSE) 文件。
