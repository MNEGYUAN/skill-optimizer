# 安全护栏与评测细则

> 落盘前与回归前读取。标注：**【官方】/【本方案】/【社区】**。
> 核心立场：把「自我更新」实现成 **快照 + 提议 + 门禁 + 回滚**，而不是就地静默改写。

---

## 1. 默认落点白名单

按渐进式披露的成本模型，Level 1 元数据常驻、Level 2 触发即全载，改动成本与回归风险最高；上传同类型资料时**默认落点钉死在 Level 3**。【官方 + 本方案】

| 类别 | 允许 | 条件 |
|---|---|---|
| **可直接提议** | `references/`（增条目、增索引行、补充说明）；`evals/`（评测用例与基准样例）；`CHANGELOG.md`（版本条目） | 仍须走 E0–E4 与用户确认 |
| **需单独确认** | frontmatter `description` 触发关键词；`SKILL.md` 资源索引表增删行；`scripts/` 参数、词表、示例；`assets/` 模板栏目；编号/页码/题号体系 | 附真实样例与改前基线，说明影响面 |
| **禁止** | 放宽 `allowed-tools`；新增外连指令；写官方 spec 六字段之外的顶层 frontmatter 字段；改 `SKILL.md` 硬约束/流程定义而不做全链同步；静默就地改写；评测时调用写操作或外部 API | 命中即终止并回报 |

`version` / `metadata.version`：顶层 `version` 会 hard error，禁止写入；`metadata` 属 6 字段白名单内，`metadata.version` 已于 2026-11-14 试写验证（本地 `quick_validate.py` 通过、未 hard error；平台是否读取无法从本平台一侧核实），试后已移除、未保留为版本来源（见 `official-notes.md` 第 2 章与工作区《双技能首轮体检报告.md》§5.4）。版本唯一权威为 `CHANGELOG.md`。

## 2. 快照 + 提议 + 门禁 + 回滚

1. **Snapshot**：完整流程改前复制目标技能目录到 `D:\WorkBuddyJob\随机任务\_snapshots\<skill>-<YYYYMMDD>-<改前版本>\`；用户级技能通常无 git，不可跳过。【本方案】
2. **Proposal**：生成候选 diff + 影响面 + 命中的耦合链 ID + 改前基线，明确列出「不做什么」。
3. **Gate**：等待用户明确确认。**未确认不得写任何文件**。关键改动（L1/L2/L5、编号体系、权限相关）始终保留人工审批。
4. **Apply**：只按白名单写入，逐条同步耦合链与资源索引表。
5. **Regression**：结构校验 + 双样例改前/改后逐字段比对 + 快照文件级 diff；白名单外任何 diff 判为越界。
6. **Revert**：回归有回退、用户拒绝、资料无法识别、命中禁止项、基线缺失 → 从快照恢复受影响文件，在 `CHANGELOG.md` 记录「回滚」及原因。

依据：官方完整版 skill-creator 的 `skill-snapshot` / `iteration-N` / 按 held-out 选 `best_description`；社区 self-tuning 的 "revert if regression detected"；官方 `claude plugin eval` 阈值 exit non-zero 可作门禁。【官方 / 社区】

## 3. 只读沙箱与评测约束

- 评测一律在**只读输入**上跑：评测过程不得 push 分支、建 PR、调外部 API、写入目标技能目录。【官方】
- 用 fresh session 测试触发，避免编写期残留上下文掩盖指令缺陷；记录「技能被触发」与「技能达成意图」为两件事。【官方】
- `with_skill` 与 `baseline` 必须**同批并行启动**，不要先跑完 with-skill 再补基线。【官方示例】
- 评测结构：`evals/evals.json` 先只写 prompts、运行期补 assertions；`grading.json` 字段严格 `text / passed / evidence`；benchmark 输出 `pass_rate ± stddev`、time、tokens、delta。【官方示例】
- 每轮 `iteration-N+1/` 全量重跑且仍带 baseline；evals 与 skill 一起版本化，避免「一个月后有人改 SKILL.md 就没法自动重跑检查」。【官方示例 + 社区】

## 4. 触发评测集构造细则

| 维度 | 要求 |
|---|---|
| 规模 | 约 20 条 query |
| 应触发 | 8–10 条：不同措辞、隐含意图、与相邻技能竞争但应胜出 |
| 近失不应触发 | 8–10 条：共享关键词但意图不同（**最有价值的一类**） |
| 切分 | 60% train / 40% held-out |
| 执行 | 每条跑 3 次，最多 5 轮 |
| 择优 | 按 held-out 分数选 `best_description`，展示 before/after |
| 无效样例 | 「读这个 PDF」式一步可完成的简单请求——模型自己能做，不会 consult skill |

近失负例示例：
- 「上传一份专家 PPT，只是要**新建**一份 SOP」→ 不应触发技能自迭代；
- 「上传一篇高分范文，只是要**批改 / 写同题范文**」→ 不应改写语料库；
- 「帮我看看这个技能写得怎么样」→ 应触发本元技能的评审，但不落盘。

断言用 `skill-used` 验证「真经路由调用」而非「输出里提到技能名」。【社区，来自 CI 门禁实践】

## 5. 双样例回归模板字段

| 用例 ID | 类型 | 输入（真实样例） | 期望 | 改前实际 | 改后实际 | 通过判据 | 关联文件与阈值 | 回归命令 | held-out |
|---|---|---|---|---|---|---|---|---|---|
| TC-01 | 合格 | … | … | … | … | … | … | … | train |
| TC-02 | 含典型缺陷 | … | … | … | … | … | … | … | train |
| TC-03 | 近失不应触发 | … | … | … | … | … | … | … | held-out |

完整可复制模板见 `assets/evals-template.md`（含 3 条填好的示例 case）。判据原则：**样例跑不通时只调整样例，绝不改脚本阈值或词表**；确实无法全通过则记录「已知不可达」并说明，不得静默放宽。

## 6. 每份新资料 → 2 条永久 case

每吸收一份资料，追加 1 条正例（该资料下的典型请求应命中 / 应被正确吸收）+ 1 条近失负例（共享关键词但意图不同）。每条写明来源资料名、题号/页码（若有）、期望、关联文件。资料变多应等价于回归集变厚，而不是只堆上下文。【社区】

用户纠正过的会话、低分生产 query 同样回灌成新测试用例；过时内容移入折叠 `Old patterns` 段而非直接抹除；每次自动更新必须写「为什么」（哪条 eval 触发、delta 多少、来源资料名）。【社区 + 官方 `Explain the why`】

## 7. 社区自迭代模式与三类风险（**非官方**）

主流模式【社区】：**observe → log → scheduled apply → human approve → recommend new skill** —— 会话中静默观察并把改进机会追加到观察日志，定时任务批量回写，关键改动需人审批。

改进信号【社区】：文档写了但模型不遵守；跨会话从不被读取的段落；just-in-case 复杂度；输出违反技能自身规则；同一失败模式被反复纠正。

三类风险与缓解【社区】：
| 风险 | 表现 | 缓解 |
|---|---|---|
| **Regression** | 自动改写引入回退 | 人工监控 + 双样例回归 + 失败回滚 |
| **Bloat** | 为保险而加的复杂度不断堆积 | 把「删除不产生价值的内容」列为每轮固定动作 |
| **Context burn** | 元技能自身过于庞大，占用大量上下文 | 元技能保持 lean，只保留改进信号列表，不搬整套 self-improvement 框架 |

**重要**：官方仅把「agents create, edit, and evaluate Skills on their own」列为**远期展望**，不是现有能力。本技能与两个目标技能的自迭代规程一律定位为**人在环半自动**，不得宣称平台原生支持自动自改写。社区自迭代缺乏严谨对照数据（无回归率、无基线对照），只作为模式参考。【官方 / 社区】

## 8. 元技能自身自迭代规程（dogfooding）

上传新的官方规范 / 最佳实践资料时的固定路径：

1. E0 快照 `C:\Users\UserX\.workbuddy\skills\skill-optimizer\`。
2. 按第 4 章从新资料抽 1 正例 + 1 近失负例，写入 `evals/evals.md`（若尚不存在则按 `assets/evals-template.md` 建立）。
3. 只更新 `references/official-notes.md`（L3）：新增条目须标注来源 URL 与可信度；**无法一手核验的内容写入第 8 章「未搜到 / 证据不足」，不得编造**。
4. 若新规范涉及 frontmatter、触发或评测流程，才提议改 `SKILL.md`，并单独确认。
5. 结构校验 `quick_validate.py` + 双样例回归 + 快照 diff；写自身 `CHANGELOG.md`（含「为什么」与来源资料名）。
6. 用 `skill-optimizer` 优化 `skill-optimizer`，即本套流程的自举示范。

本元技能已用 `assets/self-iteration-section-template.md` 为 `sop-builder`、`ielts-writing` 生成各自的 `references/self-iteration.md`。目标技能自带该文件时，以其技能专属规则为准。
