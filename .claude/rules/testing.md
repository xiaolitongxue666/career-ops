<!-- generated-from: .agent/rules/testing.md -->

# 测试规范

- 流水线健康检查：`node verify-pipeline.mjs`
- 规范化状态：`node normalize-statuses.mjs`
- 去重：`node dedup-tracker.mjs`
- 每批评估后：`node merge-tracker.mjs`
- 本仓无 `node_modules` 时不要为验收去 `npm install`。

