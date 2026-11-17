---
name: skill-optimizer
description: "通用的 Skill 迭代优化元技能，把「上传同类型资料 + 提出优化」的请求转成可验证、可回滚的技能改动；覆盖轻量/完整判定、E0–E4 闭环、改动落点分层、耦合链核对、触发评测集与回归基线、安全护栏。当用户为既有技能上传新参考材料并要求迭代或优化该技能、给出真实失败样例要求修正、需要建立评测集与变更记录与回归基线，或需要设计与评审技能迭代方案时使用。This skill should be used when the user uploads new reference material for an existing skill and asks to iterate or optimize that skill, when a skill needs an evaluation set, CHANGELOG and regression baseline, or when designing or reviewing a skill iteration plan."
agent_created: true
---

# Skill 迭代优化器

## 概述

把一次「优化某个技能」的请求转成可复现、可验证、可回滚的工程动作。核心链路：读现状 → 用真实样例复现并固化基线 → 判定改动层级 → 只改白名单内的文件并同步耦合链 → 双样例回归 → 写变更记录。

全文区分三类依据并逐条标注：
- **【官方】** = 平台 `skill-creator` 与 Anthropic 官方 Agent Skills 规范。
- **【本方案】** = 本技能自建约定（E0–E4、L1–L7 分层、S1–S4 / I1–I4 耦合链、评测集模板、人在环门禁）。
- **【社区】** = 第三方实践，非平台原生能力。

明确边界：平台**没有**「技能自动改写自身文件」的原生能力，官方仅将 agent 自主 create / edit / evaluate Skills 列为远期展望。本技能默认**人在环半自动**，落盘前必须取得用户确认。【官方 / 社区】

## 何时使用

触发条件：
- 用户为既有技能上传同类型资料（专家材料 / 真题范文 / 规范文档 / 案例 / 语料）并要求更新、补充、校订、迭代或优化该技能。
- 用户给出真实失败或低效样例（输入 → 实际输出 → 为何不行），要求修正某个技能。
- 需要为技能建立评测集、`CHANGELOG.md`、回归基线，或设计、评审一轮技能迭代方案。

不触发（转交）：
- 从零创建新技能 → 使用 `skill-creator`，不使用本技能。
- 只是使用该技能完成业务任务（写 SOP、批改作文、检索题库）→ 回原技能的正常流程。
- 目标技能自带技能自迭代规程（其 `references/` 下的 `self-iteration.md`）→ **优先读取并遵循该文件的技能专属规则**，本技能提供通用闭环、护栏与兜底；两者冲突时以目标技能的自迭代规程为准。

统一发起话术（缺少真实样例时先索要，不臆造）：
```
优化技能【技能名】。真实样例：我给的输入是「…」，实际得到「…」，问题是「…」。
想要的结果：「…」。（可选：只改某处 / 别动某文件）
```

## 判定迭代层级

| 层级 | 判定条件 | 闭环 |
|---|---|---|
| **轻量 quick patch** | 须**全部满足**：单文件、无耦合；不动 `scripts/` 常量、词表与退出码；不动 frontmatter 结构字段、骨架占位符与模板字段枚举；期望明确且单次运行可确认 | 5 步：读现状 → 复现样例 → 单点最小改动 → 结构校验 + 单次回归 → `CHANGELOG.md` 一行。**禁止**顺手改第二个文件 |
| **完整 engineering loop** | **命中任一**即升级：跨 ≥ 2 文件；改 `scripts/` 常量、词表或退出码；改 frontmatter，或新增/重命名/删除 `references/`、`assets/`；新增能力或改流程编号；无基线无法证明改进；涉及版本递增与多源融合 | 走下一章 E0–E4 |

先出诊断、不直接落盘的情形（命中任一）：样例缺输入或缺实际输出、无法复现；要改阈值或口径却没有基准样例；跨 ≥ 3 文件耦合链；要动 `scripts/` 校验逻辑或 frontmatter 结构字段；「优化一下」式无样例请求；与【官方】规范冲突。

## 执行 E0–E4 闭环

按顺序执行，每步写明输入、动作、输出与复检。

1. **E0 快照（Snapshot）**：输入 = 目标技能目录。复制整目录到 `D:\WorkBuddyJob\随机任务\_snapshots\<skill>-<YYYYMMDD>-<改前版本>\`。输出 = 可回滚副本。复检 = 文件数与原件一致；用户级技能通常无 git，不可跳过。
2. **E1 基线（Build a baseline with two real samples）**：输入 = 真实样例与现有评测集。准备「合格 / 含典型缺陷」或「应触发 / 不应触发」两个用例，跑改前版本，把实际输出逐字段记入 `evals/evals.md`。输出 = 评测集 + 改前基线。复检 = 两个用例都能复现，且判据可自动执行。
3. **E2 自检（Draft the change proposal）**：输入 = 现状与基线。生成改动提议（改哪个文件哪一处、草案、影响面、命中的耦合链 ID、明确「不做什么」），并逐条过质量门槛、反模式与跨文件一致性 checklist。输出 = 一页提议。
4. **E3 确认与落盘（Request user confirmation → Apply only whitelisted edits）**：**硬门禁**——等待用户明确确认，未确认不得写文件。确认后仅按白名单落盘，逐条同步耦合链，并同步目标技能的 `SKILL.md` 资源索引表。输出 = 改动文件清单。
5. **E4 回归与记录（Run regression and write CHANGELOG）**：输入 = 改动后目录与快照。跑结构校验 + 双样例改前/改后回归 + 文件级 diff；写 `CHANGELOG.md`，条目必须含「为什么」（哪条 eval 触发、delta、来源资料名）。输出 = 验证结论 + 版本递增条目。

内建 **validate → fix → repeat**：回归出现任何回退或白名单外 diff，回到 E1 修订，不得带病交付。版本约定 `v主.次.修订`：轻量改修订号、完整迭代改次号、结构重做改主号；版本只写 `CHANGELOG.md`，**不写 frontmatter 顶层 `version`**。【本方案 + 官方 spec】

## 选择改动层并核对耦合链

| 层 | 内容 | 改动牵动 |
|---|---|---|
| L1 | frontmatter `name` / `description` | 只影响触发；触发不准时才动 description，且只改这一层 |
| L2 | `SKILL.md` 正文（决策树、硬约束、流程、资源索引表） | 与 references 口径、scripts 阈值、assets 栏目绑定；新增资源必改索引表 |
| L3 | `references/` | 默认落点，耦合最低；但编号、页码、栏目体系可能全局引用 |
| L4 | `assets/` | 交付模板、产物骨架；与流程、评分维度、校验器关键词绑定 |
| L5 | `scripts/` | 常量、词表、阈值、退出码；改动必须有评测集才能判定是否回退 |
| L6 | 骨架占位符 `{{...}}` | 与生成器的 `PLACEHOLDERS` 集合同步 |
| L7 | `evals/`、`CHANGELOG.md` | 元信息，不参与触发加载；**一般不进资源索引表**，例外见下方注 |

> **L7 例外（v0.1.3 裁决）**：本技能自身 `evals/evals.md` 因每轮 E0–E4 收尾与回归前需要 See，已登记在下方资源索引表；这是「元技能自举」的例外，不改变「L7 不参与触发加载」的判定，也不构成对目标技能的要求——目标技能新增 `evals/` 时仍按各自 `self-iteration.md` 的 I4 规则处理。

See `references/iteration-workflow.md` 获取 L1–L7 详解、**S1–S4 / I1–I4 八条跨文件一致性 checklist 全表**、迭代请求卡字段与停止条件。命中任一耦合链即升级为完整流程并人工确认。

## 评测与护栏

- 建立**触发评测集**【官方】：约 20 条 query，8–10 条应触发（不同措辞、隐含意图、与相邻技能竞争但应胜出），8–10 条**近失不应触发**（共享关键词但意图不同）；按 60% train / 40% held-out 切分，每条跑 3 次、最多 5 轮，按 held-out 分数选择 `best_description` 并展示 before/after。避免「读这个 PDF」式一步可完成的无效样例。
- 双样例回归须结构化、持久化：`evals/evals.md` 记录改前/改后，`grading` 字段限 `text / passed / evidence`；benchmark 记录 pass_rate、耗时、token 与 delta。评测一律在只读输入上跑。【官方 / 本方案】
- 每份新上传资料转 **1 条正例 + 1 条近失负例**写入评测集，使资料变多等价于回归集变厚；过时内容移入折叠 `Old patterns` 段，不直接删除。【社区】
- 按 **degrees of freedom** 决定指令强度【官方】：高自由度用文本指令、中等用带参脚本或伪代码、低自由度用不可改的精确命令；写 `Explain the why` 而非堆 MUST / ALWAYS / NEVER（全大写是 yellow flag）；泛化而非过拟合，删除不产生价值的内容。
- 白名单、禁止项、只读沙箱与回滚细则见 `references/safety-and-evals.md`。禁止放宽 `allowed-tools`、禁止新增外连指令、禁止写官方 spec 六字段之外的顶层 frontmatter 字段。

## 技能自迭代

上传新的官方规范或最佳实践资料时，按本技能自身的 E0–E4 处理：默认只更新 `references/official-notes.md`（L3）与 `evals/evals.md`（L7），每份资料转 1 正 + 1 近失 case，写自身 `CHANGELOG.md`。改动 `SKILL.md` 正文或 frontmatter 须单独确认。

本技能已用 `assets/self-iteration-section-template.md` 为 `sop-builder` 与 `ielts-writing` 生成各自的 `references/self-iteration.md`；用 `skill-optimizer` 优化 `skill-optimizer` 是这套流程的自举示范。

## 资源索引

| 文件 | 用途 | 何时读取 |
|---|---|---|
| `references/iteration-workflow.md` | 迭代方法论、分层判定、E0–E4、S1–S4 / I1–I4 耦合链 checklist 全表、请求卡 | 判定层级、定位改动落点、核对耦合链时（See） |
| `references/official-notes.md` | 官方规范摘要、frontmatter spec、eval-driven 流程、degrees of freedom、自检要点、来源与「未核实」清单 | 写 `SKILL.md`、改 frontmatter、设计评测时（See） |
| `references/safety-and-evals.md` | 白名单与禁止项、快照+提议+门禁+回滚、触发评测集构造、社区实践与风险 | 落盘前与回归前（See） |
| `assets/CHANGELOG-entry.md` | 变更记录条目模板（字段来自 `04_变更记录.md`） | 写 `CHANGELOG.md` 时（See 后复制填写） |
| `assets/evals-template.md` | 评测集 / 双样例回归模板，含 3 条填好的示例 case 与回归命令栏 | 建立 `evals/evals.md` 时（See 后复制填写） |
| `assets/iteration-request-card.md` | 迭代请求卡模板 | 攒批复盘、登记反馈时（See 后复制填写） |
| `assets/self-iteration-section-template.md` | 可复制的 `## 技能自迭代` 小节 + 9 章 `references/self-iteration.md` 骨架 | 为某个技能添加自迭代入口时（See 后复制填写） |
| `CHANGELOG.md` | 本技能自身版本记录 | 每轮收尾时写入（Run 写入） |
| `evals/evals.md` | 本技能自身触发评测集与双样例回归基线（含 dogfooding 用例） | 每轮 E0–E4 收尾、回归前（See 后填写） |

`references/` 文件较大时按小标题检索，避免整份塞进上下文。区分 `Run`（执行脚本）与 `See`（阅读文档）；本技能不含 `scripts/`，校验统一调用平台 `skill-creator/scripts/quick_validate.py` 与目标技能自带的校验脚本。
