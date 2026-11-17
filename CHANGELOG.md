# skill-optimizer 变更记录

> 版本只记在此文件，不写 frontmatter 顶层 `version`（官方 spec 白名单外字段会 hard error）。
> 字段模板见 `assets/CHANGELOG-entry.md`。

## [v0.1.0] 2026-11-13 · 首次构建

- **改动层**：L1 frontmatter（`name` + 第三人称 `description` + `agent_created: true`）、L2 `SKILL.md`、L3 3 份 `references/`、L4 4 份 `assets/`、L7 本文件。按官方 Step 3 用 `init_skill.py` 初始化后删除 3 个示例文件与空 `scripts/` 目录；本技能**不含脚本**。
- **触发样例**：用户上传同类型资料并要求迭代某个既有技能；或要求为技能建立评测集、变更记录与回归基线；或需要设计/评审技能迭代方案。
- **设计来源**：
  - 工作区《Skill迭代优化通用做法.md》（M1–M5 + 4 个模板）与《双技能首轮体检报告.md》（A1–A6 / B1–B7 / S1–S4 / I1–I4）。
  - 平台 `skill-creator` Step 6、frontmatter 规范、Progressive Disclosure、`quick_validate.py` 规则。
  - `sop-builder` 阶段 E（E1 双场景试跑 / E2 自检 / E3 回灌 / E4 版本与多源融合）+ 7 项硬性门槛 + 8 条反模式 —— 用于补齐本机精简版 skill-creator 缺少的评测集、版本与反模式。
  - 外部官方资料（详见 `references/official-notes.md` 第 7 章来源清单）：完整版 skill-creator 的 eval-driven 流程与触发评测集、Anthropic 工程博客四准则、degrees of freedom 三级、Agent Skills spec 的 6 字段与 `metadata.version` 规范、官方静态约束与自检要点。
- **同步的耦合点**：本技能为新建，无存量耦合链；`SKILL.md` 资源索引表已覆盖 3 references + 4 assets + 本文件共 8 条，逐条可达。
- **验证结论**：`quick_validate.py` 通过（`Skill is valid!`，退出 0）；frontmatter 含 `agent_created: true`、第三人称 description、无顶层 `version`、无尖括号；资源索引表 8 行逐条可达；目录树 9 文件，3 个 init 示例文件与空 `scripts/` 已删除，**不含脚本**。`sop-builder` 与 `ielts-writing` 的本轮回归亦全部通过，详见各自 `evals/evals.md`。
- **回灌来源**：用户本轮需求「参考通用做法并加上自己的考虑，构建一个专门对 skill 进行优化的 skill」；三个澄清选择（首轮 P0 / 人在环半自动 / 通用完整版不带脚本）。
- **未解决缺口**：
  - `references/official-notes.md` 第 8 章「未搜到 / 证据不足」清单所列项目（官方版本规范、触发准确率阈值、自动自改写能力、22 项 Checklist 原页、英文 best-practices 原页逐字核验）。
  - 本技能自身尚无 `evals/` 目录与触发评测集；按 `assets/evals-template.md` 与 `references/safety-and-evals.md` 第 8 章，在第一次真实迭代时补建。
  - `metadata.version` 在本平台是否被忽略、`agent_created` 对存量技能回溯补写的行为，均为待核对项。

## [v0.1.1] 2026-11-14 · 待核对项结案证据回灌（不动 SKILL.md）

- **改动层**：L3 `references/official-notes.md`、`references/safety-and-evals.md`；L7 本文件。`SKILL.md`（含 frontmatter 与资源索引表）、4 份 `assets/` 模板一律不动。
- **触发样例**：同轮 `sop-builder` / `ielts-writing` 的 frontmatter 试验（用户授权「`agent_created` 与 `metadata.version` 一起试」、选定「试后移除 metadata」）产出的实测结论，需按本技能 dogfooding 规程（`references/safety-and-evals.md` §8）回灌到官方规范摘要与护栏文档。
- **改前 → 改后**：`official-notes.md:22` 由「存量自建技能回溯补写的行为未验证」→ 补【本方案】实测段（`quick_validate.py` EXIT 0、双样例回归逐字段一致、正文逐字节一致，且明确「仅限本地结构校验 + 无本地副作用，不代表 `skill_manage` 平台侧行为已验证」）；`:28` 由「`metadata.version` 尚未验证，暂不引入」→ 区分顶层 `version`（hard error，禁止）与 `metadata` 白名单内子键（已试写、本地通过、平台读取无法核实、试后移除）；`:29` 由「存量技能不擅自补 `agent_created`，列为待核对项」→「须用户明确授权；2026-11-14 已获授权并实测通过」；`safety-and-evals.md:18` 同步结案表述。
- **同步的耦合点**：无资源文件增删、不触发 I4；本技能 `SKILL.md:79` 与 `safety-and-evals.md:16` 的禁止项措辞本就正确（「写官方 spec 六字段之外的顶层 frontmatter 字段」），**未改**。
- **验证结论**：`quick_validate.py` ×3 `Skill is valid!` EXIT 0；`official-notes.md` 中【官方】与【本方案】标注仍严格分离，未把本方案实测结论写成官方规范；文件级 diff 仅 2 个 references + 本文件，白名单外零差异。**无回退**。
- **回灌来源**：《双技能首轮体检报告.md》新增 §5.4；`sop-builder/CHANGELOG.md` v0.2.2、`ielts-writing/CHANGELOG.md` v0.6.4；平台 `quick_validate.py` 源码逐条规则核实。
- **未解决缺口**：自身 `evals/` 目录与触发评测集仍无，按 `assets/evals-template.md` 于本轮阶段 4 补建；`metadata.version` 平台是否读取仍无法从本平台一侧核实；`SKILL.md:69`「L7 不进资源索引表」与 `:98` 的既存措辞不一致，本轮不改正文。
- **快照**：`D:\WorkBuddyJob\随机任务\_snapshots\skill-optimizer-20261114-v0.1.0\`。

## [v0.1.2] 2026-11-14 · 补建自身评测集 + 耦合链定义订正补记

- **改动层**：L7 `evals/evals.md`（新建）+ L2 `SKILL.md` 资源索引表 +1 行（C4，已单独确认）+ L3 `references/iteration-workflow.md`（阶段 2 已改，本条补记）+ L7 本文件。frontmatter 与 `SKILL.md` 正文其它行、4 份 `assets/` 模板一律不动。
- **触发样例**：用户本轮「按照上个对话需要做的事依次完成」第 4 项「给 skill-optimizer 补首个 evals 集」。本技能自 v0.1.0 起即把「自身尚无 `evals/`」列为未解决缺口，`CHANGELOG.md:20` 与 `references/safety-and-evals.md:94` 约定「第一次真实迭代时按 `assets/evals-template.md` 补建」——本轮即为该首次真实迭代。
- **改前 → 改后**：无 `evals/`、索引表 8 行 → 有 `evals/evals.md`（10 列用例表 / 5 条 case / 改前基线记录 / 改后回归记录 / grading 字段 / 追加用例约定）、索引表 9 行 × 3 列。用例含 3 条模板示例 case（TC-01/02/03）+ 2 条 dogfooding case（TC-04 正例 / TC-05 近失负例），满足「每份资料转 1 正 + 1 近失」与「至少 3 条评测」。
- **同步的耦合点**：I4（新增 `evals/evals.md` → 索引表 +1 行）。**补记**：阶段 2 对 `references/iteration-workflow.md:71/75/76` 的 3 行订正（S1 行号 `:100-103` → `:104`/`:105`、I1 补 Task 1 分支与 `quality-rules.md` 指针、I2 常量顺序）当时为避免无意义的版本膨胀未单独递增，现并入本条「同步的耦合点」一并留痕；I1/I2/S1 链定义三处（本文件所示 iteration-workflow + 工作区通用做法 4.4 + 两技能各自 `self-iteration.md`）现口径一致。
- **如实标注**：TC-01/02/03/05 **未做 fresh session 触发实测**，「改前实际」一律标「未实测」；仅 TC-04 有本轮阶段 1 的**文件级 diff 实证**（`official-notes.md` 结案、`SKILL.md` 零 diff），并明确与「触发实测」区分。未编造任何通过结论。
- **验证结论**：`quick_validate.py` ×3 `Skill is valid!` EXIT 0；`sop-builder` / `ielts-writing` 回归全绿（确认前 3 阶段改动未回退）；索引表 9 行 × 3 列、路径逐条可达；文件级 diff 白名单外零差异。**无回退**。
- **回灌来源**：`assets/evals-template.md`（10 列结构 + 3 条示例 case + grading 字段）、`references/safety-and-evals.md` §8 dogfooding 规程、工作区《Skill迭代优化通用做法.md》模板 B、2026-11-14 四项技能维护待办与《双技能首轮体检报告.md》§5.4 结案结论。
- **未解决缺口**：TC-01/02/03/05 触发准确率需 fresh session 真实观察后补填 `text / passed / evidence`；`SKILL.md:69`「L7 `evals/`、`CHANGELOG.md` … 不进资源索引表」与 `:98` / 新增 `evals/evals.md` 行的既存措辞不一致，改正文须单独确认，本轮不动；`metadata.version` 平台是否读取仍无法从本平台一侧核实。
- **快照**：`D:\WorkBuddyJob\随机任务\_snapshots\skill-optimizer-20261114-v0.1.1\`。


## [v0.1.3] — 2026-11-14 · 遗留缺口结案（触发实测协议 / L7 措辞裁决）

- **改动层**：L2 `SKILL.md:69`（L7 行措辞 + 例外注，**已经 S3 单独确认**）；L7 `evals/evals.md`（TC-01~05 占位符升级为 P-01~P-05 精确协议 + 记录表 + 跨技能 `description` 采集卡 + 三条静态审计基线）、本文件。frontmatter `description` **逐字未动**。
- **触发样例**：用户「解决日志中的第 3 点」（《工作日志-2026-11-14.md》第四节 §3）；S3 选择「结清可结清项 + 建可执行触发实测协议」。
- **改前 → 改后**：TC-01/02/03/05 的 `〈fresh session 触发观察〉` 与「改后实际」`〈待填〉` → 精确 query 原文、观察点、判据、`text / passed / evidence` 记录表；`SKILL.md:69` 从「L7…不进资源索引表」→「一般不进；本技能自身 `evals/evals.md` 因 E0–E4 需 See 属自举例外」，消除与索引表 `evals/evals.md` 行的措辞冲突。
- **如实标注**：协议就位 ≠ 通过。当前会话与隔离子代理均不等同 fresh session，五条用例**仍全部标未实测**；TC-04 仅为阶段 1 的文件级 diff 实证，与触发实测严格区分。
- **同步的耦合点**：无资源文件增删，索引表 9 → 9 行；L2 改动仅 1 行表格 + 1 段注。
- **验证结论**：`quick_validate.py` ×3 `Skill is valid!` EXIT 0；索引表 9 行 × 3 列、路径逐条可达；frontmatter 与 `description` 逐字未动；文件级 diff 白名单外 0。
- **回灌来源**：《双技能首轮体检报告.md》§5.5；《Skill迭代优化通用做法.md》v1.2；`references/safety-and-evals.md` §8 dogfooding 规程。
- **未解决缺口**：P-01~P-05 需真实 fresh session 观察后回填 `text / passed / evidence`；跨技能 `description` 需 1–2 条四要素齐全的真实「没触发 / 误触发」样例，采集规范见 `evals/evals.md` 末节。
- **快照**：`D://WorkBuddyJob//随机任务//_snapshots//skill-optimizer-20261114-v0.1.2//`（10 文件）。

## 自举说明

本技能同时充当 `sop-builder` 与 `ielts-writing` 自迭代部分的生成依据：`assets/self-iteration-section-template.md` 的 A 段被插入两个技能的 `SKILL.md`，B 段骨架被特化为各自的 `references/self-iteration.md`。此后用 `skill-optimizer` 优化 `skill-optimizer` 即形成闭环。

<!-- sync-e2e-test-20261117 -->
