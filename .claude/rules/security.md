<!-- generated-from: .agent/rules/security.md -->

# 安全约束

- 仓库不放 API Key、token、私钥。`cv.md`、`config/profile.yml` 含个人资料，不要写入决策记忆。
- 未经用户审阅不得提交申请。填表、起草、生成 PDF 后必须停在 Submit 之前。
- 评分低于 3.0/5 应明确告知弱匹配。
- 核实职位是否仍开放：用 Playwright 打开页面，不要只信 WebSearch/WebFetch。批处理无 Playwright 时标记 unconfirmed。

