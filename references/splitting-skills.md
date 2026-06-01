# Skill 拆分指南

## 什么时候需要拆分

当你的 Skill 出现以下信号时，说明该拆了：

1. **正文超过 500 行** — 最直接的信号
2. **一个 Skill 管了 3+ 个不同领域** — 代码审查 + 数据库排查 + 线上故障
3. **Agent 经常纠结用哪部分** — 命中率高但执行效果差
4. **description 没法精确描述** — 只能写"帮助处理各种技术问题"

---

## 拆分方法

### 按领域拆分（最常见）

```text
# ❌ 拆分前
system-troubleshooter/
└── SKILL.md  # JVM + K8s + 数据库 + 网关 + MQ

# ✅ 拆分后
jvm-metrics-analyzer/
└── SKILL.md  # 只看 JVM 指标、GC、线程栈

distributed-trace-finder/
└── SKILL.md  # 只根据 TraceId 追链路耗时

k8s-pod-event-viewer/
└── SKILL.md  # 只看 Pod 状态、重启原因、事件
```

### 按操作类型拆分

```text
# 以 PDF 处理为例
processing-pdf-text/     # 文本提取
processing-pdf-forms/    # 表单填充
processing-pdf-merge/    # 文档合并
```

### 按用户角色拆分

```text
# 以数据查询为例
data-query-analyst/      # 分析师用：灵活查询、多表关联
data-query-ops/          # 运维用：监控指标、告警数据
```

---

## 拆分原则

1. **每个 Skill 只管一类问题** — 不怕小，怕边界不清
2. **一个 Skill 的正文 ≤500 行** — 超过就考虑拆或把细节移到 references/
3. **拆分后 description 能精确描述** — 如果能一句话说清"做什么 + 什么时候用"，就没拆过头
4. **用户意图能直接指向一个 Skill** — 用户贴 GC 日志 → JVM，给 TraceId → 链路，Pod 重启 → K8s，不用纠结

---

## 拆分过度的信号

如果出现以下情况，说明拆过头了：

- 用户做一个任务需要手动切换 3+ 个 Skill
- Skill 之间大量重复内容
- 每个 Skill 的正文不到 50 行且不会有增长
- description 反而比合并时更难写

这种情况下考虑合并相关 Skill，用条件分支组织内部工作流。
