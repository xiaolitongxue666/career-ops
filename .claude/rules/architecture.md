<!-- generated-from: .agent/rules/architecture.md -->

# 架构规则

- Career-Ops 是基于 Claude Code 的求职流水线：评估、定制 CV、门户扫描、批处理、跟踪。
- 主数据：`data/applications.md`、`data/pipeline.md`、`portals.yml`、`cv.md`、`reports/`。
- 模式文件在 `modes/`。技能入口仍在 `.claude/skills/career-ops/`，未迁入 `.agent/skills/`。
- 上游操作说明真源是根 `CLAUDE.md`。scaffold 生成的根 `AGENTS.md` 只作 `.agent/` 短入口。
- 决策只写 `.agent/memory/decisions.md`。

