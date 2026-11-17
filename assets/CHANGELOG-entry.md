# CHANGELOG 条目模板

> 复制下方条目到目标技能根目录的 `CHANGELOG.md`。字段移植自 `sop-builder/assets/sop-package-skeleton/04_变更记录.md` 表头。
> 版本只记在 `CHANGELOG.md`，**不写 frontmatter 顶层 `version`**（官方 spec 白名单外字段会 hard error）。

```markdown
## [v<主.次.修订>] YYYY-MM-DD · <skill-name>

- 改动层：L1 frontmatter / L2 SKILL.md / L3 references / L4 assets / L5 scripts / L6 占位符 / L7 evals+CHANGELOG（圈选）
- 触发样例：〈一句话，来自用户真实反馈或上传资料的意图〉
- 改前 → 改后：〈…〉 → 〈…〉
- 同步的耦合点：〈S1 / I4 等链 ID，见 references/iteration-workflow.md 第 4 章〉
- 验证：quick_validate PASS；双样例回归 N/N 无回退；快照 diff 白名单外 0 处
- 回灌来源：E3 用户意见原文 / 试跑发现 / 新上传资料名
- 未解决缺口：〈无 / 待补，逐条写明〉
```

版本约定：`v主.次.修订` —— 轻量改动递增修订号，完整迭代递增次号，流程或结构重做递增主号。

原表头（10 列，可直接改用表格形式）：

```markdown
| 版本 | 日期 | 变更来源（用户意见 / 专家评审 / 多源融合 / 试跑发现） | 原文摘要 | 受影响规则 ID | 受影响步骤 | 修订内容 | 修订理由 | 验证结论 | 修订人 |
|---|---|---|---|---|---|---|---|---|---|
```

回滚条目写法：在条目首行标 `[已回滚]`，写明触发原因（回归失败 / 用户拒绝 / 命中禁止项）、恢复自哪个快照路径、以及后续处置。
