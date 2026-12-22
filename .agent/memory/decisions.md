# Project Memory (Compact)

1) **记忆真源** — 决策与例外只写本文件（≤25 条）。上游操作说明仍以根 `CLAUDE.md` 为准。
2) **本地 fork** — origin `xiaolitongxue666/career-ops`，gitea `xiaolitongxue/career-ops`。默认分支 `main`。
3) **技能位置** — `/career-ops` 技能仍在 `.claude/skills/career-ops/`，未迁到 `.agent/skills/`。
4) **入职门** — 缺 `cv.md`、`config/profile.yml` 或 `portals.yml` 时先 onboarding，不做评估或扫描。
5) **提交门** — 申请必须经用户审阅；Agent 不得代点 Submit。
6) **跟踪完整性** — 新增申请写 `batch/tracker-additions/*.tsv`，再 `node merge-tracker.mjs`；不要直接往 `applications.md` 追加。
7) **职位核实** — 用 Playwright 打开 URL；batch 模式可 WebFetch 并标记 unconfirmed。
