# career-ops

把 Claude Code 变成求职指挥中心：评估 offer、生成定制 PDF、扫描门户、跟踪申请。本仓是本地 fork。

项目布局真源是 [`.agent/`](.agent/)：规则 `.agent/rules/`，记忆 `.agent/memory/`，技能 `.agent/skills/`。会话开始读本文件、`.agent/rules/`、`.agent/memory/project.md`、`.agent/memory/decisions.md`。上游操作说明仍以根 [`CLAUDE.md`](CLAUDE.md) 为准。根 [`PROJECT_MEMORY.md`](PROJECT_MEMORY.md) 只指向决策记忆。

## 入口

会话开始先检查 `cv.md`、`config/profile.yml`、`portals.yml` 是否存在。技能入口仍在 `.claude/skills/career-ops/`。

## Agent 行为

1. 与用户交互使用中文。
2. 决策只写 `.agent/memory/decisions.md`。
3. 投影文件不要手改。
