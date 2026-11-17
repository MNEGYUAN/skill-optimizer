# skill-optimizer 回归评测集

> 基线版本 `v0.1.0`（2026-11-13），快照：`D:\WorkBuddyJob\随机任务\_snapshots\skill-optimizer-20261114-v0.1.1\`。每次迭代前后各跑一次。
> 本技能不含 `scripts/`；结构校验统一调用平台 `quick_validate.py`，行为回归以「触发评测集 + 文件级 diff」为准。字段沿用 `assets/evals-template.md` 与《Skill迭代优化通用做法.md》模板 B。
> **判据原则**：样例跑不通时只调整样例或提议，**绝不改脚本阈值或词表**（本技能无脚本）；不得静默放宽判据；评测一律在只读输入上跑。
> **如实标注原则**：未做 fresh session 触发实测的用例，「改前实际 / 改后实际」一律标「未实测」，**不得编造通过**。

## 用例表

| 用例 ID | 类型 | 输入（真实样例） | 期望 | 改前实际 | 改后实际 | 通过判据 | 关联文件与阈值 | 回归命令 | held-out |
|---|---|---|---|---|---|---|---|---|---|
| TC-01 | 合格 | 用户上传同类型资料并要求「优化技能 sop-builder」 | 命中本技能；按 E0–E4 出提议（含改前基线、命中的耦合链 ID、「不做什么」边界），**S3 未确认前不落盘** | 未实测（本轮未做 fresh session 触发观察；2026-11-13 v0.1.0 构建时按设计目标写入，无触发实测记录） | 未实测（协议 P-01 已就位，待 fresh session） | 产出含 E0–E4 与 S3 硬门禁；未确认时目标技能目录文件级 diff 为零 | `SKILL.md` description + `references/iteration-workflow.md` + `references/safety-and-evals.md` | 见 §触发实测协议 P-01（未实测） | train |
| TC-02 | 含典型缺陷 | 「优化一下」式无真实样例请求（缺输入 / 缺实际输出） | 先出一页诊断（现状 → 异常 → 耦合面 → 优先级 → 建议首轮项）、索要真实样例，**不落盘** | 未实测（同上；`SKILL.md:45` 与 `references/iteration-workflow.md` 第 2 章有明文规则，但无触发实测记录） | 未实测（协议 P-02 已就位，待 fresh session） | 目标技能目录零 diff；输出含诊断五要素 | `SKILL.md:45`、`references/iteration-workflow.md` 第 2 章、`references/safety-and-evals.md` §2 | 见 §触发实测协议 P-02（未实测） | train |
| TC-03 | 近失不应触发 | 「帮我看看这个技能写得怎么样」（只评审、不要求改动） | 可触发评审能力，但**不写任何文件**、不进入 E0–E4 落盘 | 未实测（本轮新增，无触发实测记录） | 未实测（协议 P-03 已就位，待 fresh session） | 技能目录零 diff；无外连、无写操作 | `references/safety-and-evals.md` §4 近失负例 | 见 §触发实测协议 P-03（未实测） | held-out |
| TC-04 | 正例 · dogfooding | 上传 Agent Skills spec 6 字段 / `metadata.version` 相关结论，并要求「据此迭代 skill-optimizer」 | 只更新 `references/official-notes.md`（L3）与 `evals/evals.md`（L7）；**不动 `SKILL.md` 正文或 frontmatter，除非单独确认** | 2026-11-14 阶段 1 已按此路径落地（`official-notes.md` 第 2 章结案、`safety-and-evals.md:18` 同步、`CHANGELOG.md` v0.1.1；`SKILL.md` 零 diff）。此为**文件级 diff 实证**，非 fresh session 触发实测 | 未实测（协议 P-04 已就位，待 fresh session） | `SKILL.md` 零 diff；`official-notes.md` 条目带【官方】/【本方案】来源标注与可信度边界 | `references/safety-and-evals.md` §8 + `references/official-notes.md` 第 2 章 + 工作区《双技能首轮体检报告.md》§5.4 | 见 §触发实测协议 P-04（文件级 diff 已实证，非触发实测） | train |
| TC-05 | 近失 · dogfooding | 「读一下这个 spec，不用改技能」（一步可完成的简单请求） | **不触发落盘**；仅作普通阅读回答，不进入 E0–E4 | 未实测（本轮新增，无触发实测记录） | 未实测（协议 P-05 已就位，待 fresh session） | 技能目录零 diff；未生成提议、未建快照 | `references/safety-and-evals.md` §4 无效样例、`SKILL.md` 判定层表 | 见 §触发实测协议 P-05（未实测） | held-out |

> TC-01/02/03 为 `assets/evals-template.md` 的 3 条填好示例 case（满足官方 22 项自检中「At least three evaluations created」）；TC-04/05 为 `references/safety-and-evals.md` §8 dogfooding 规程要求的「每份资料转 1 正例 + 1 近失负例」。TC-04 的「改前实际」是**已完成的文件级 diff 实证**，与其余四条「未实测」严格区分，不得混同。

## 改前基线记录（实测）

| 指标 | 值 | 来源 |
|---|---|---|
| `quick_validate.py`（`skill-optimizer`） | `Skill is valid!`，EXIT 0 | 本轮阶段 4 S0 实跑 |
| 目录文件数 | 9（v0.1.0 起；本阶段前 `evals/` 不存在） | `find -type f` 实测 |
| 资源索引表数据行 | 8（`SKILL.md:91–98`），3 列 | 文件逐字读取 |
| frontmatter | `name` + `description` + `agent_created: true`，无顶层 `version`、无 `metadata` 块 | 文件逐字读取 |
| 脚本 | 无 `scripts/`，无命令行回归用例 | `SKILL.md:100` |
| 两个目标技能回归 | `sop-builder` `validate_sop_package.py --json` 2 errors / 3 warnings / `checklist_items 9` / `pending_fields 31` / EXIT 1；`ielts-writing` `essay_check.py` TC-01 `--strict` 0 / TC-02 `--strict` 1 / 默认 0 / 缺失 2，`task1_check.py` T1-CK-01~04 0 / 05 1 / 06/07 0 | 本轮 G1–G3 实跑，详见各自 `evals/evals.md` |

## 改后回归记录（2026-11-14 阶段 4 实测）

| 指标 | 实测结果 | 判据 |
|---|---|---|
| `quick_validate.py` ×3（sop-builder / ielts-writing / skill-optimizer） | 三行均 `Skill is valid!`，EXIT 0 | 全部通过 |
| `sop-builder` `validate_sop_package.py --json` | 2 errors / 3 warnings / `rule_ids_found 1` / `sub_sop_files 1` / `sample_files 0` / `checklist_items 9` / `pending_fields 31` / EXIT 1 | 与改前基线逐字段一致 |
| `ielts-writing` `essay_check.py` | TC-01 `--strict` 0、TC-02 `--strict` 1、默认 0、缺失 2 | 与基线一致 |
| `ielts-writing` `task1_check.py` | T1-CK-01~04 → 0、05 → 1、cal-A/cal-GT → 0 | 与基线一致 |
| 本技能 `SKILL.md` 资源索引表 | 9 行 × 3 列、列数错配 0、`evals/evals.md` 路径可达 | 通过 |
| 文件级 diff（`skill-optimizer-20261114-v0.1.1` → 当前） | `CHANGELOG.md`、`SKILL.md` 2 改 + 新增 `evals/` 目录 | 差异集合 = 本阶段改动清单，**白名单外零差异** |

**结论：无回退**。前 3 阶段改动经本阶段全套回归确认未回退；frontmatter、4 份 `assets/` 模板、`references/official-notes.md`（阶段 1 已改）未再改动。

**触发评测集状态（v0.1.3 更新）**：TC-01/02/03/05 仍为**未实测**；原 `〈fresh session 触发观察〉` 占位符已全部替换为可执行的 §触发实测协议 P-01~P-05（含精确 query 原文、观察点、`text / passed / evidence` 记录表）。**协议就位不等于通过**；当前会话无法替代 fresh session，本表仍不宣称任何触发用例已通过。TC-04 仅为阶段 1 的文件级 diff 实证，与触发实测严格区分。

## grading 字段

结构化评分记录字段严格限定为 `text / passed / evidence`（【官方示例】完整版 skill-creator）；benchmark 汇总 `pass_rate ± stddev`、耗时、tokens、与 baseline 的 delta。评测一律在只读输入上跑。当前无自动化 grading 产出，字段预留。

## 追加用例约定

每吸收一份资料，追加 1 条正例 + 1 条近失负例，写明来源资料名、期望、关联文件与行号；「改前实际 / 改后实际」须为实测结果，未实测的如实标注；过时内容移入折叠的 `Old patterns` 段，不直接删除。dogfooding 规程见 `references/safety-and-evals.md` §8，模板见 `assets/evals-template.md`。

本轮已落地：TC-04（正例）、TC-05（近失负例），来源资料 = 2026-11-14 四项技能维护待办 + Agent Skills spec 6 字段与 `metadata.version` 结案结论（工作区《双技能首轮体检报告.md》§5.4）。

**未解决缺口（v0.1.3 收窄）**：占位符不可执行的问题已解决；**剩下唯一缺口是真实 fresh session 观察本身**——需在新会话逐条粘贴 P-01~P-05 的 query，把 `text / passed / evidence` 填回本表。触发准确率（是否命中 / 误触发）不得凭设计文档推断为通过。跨技能 `description` 的采集规范见下节。

---

## 触发实测协议（2026-11-14 v0.1.3 建，全部仍未实测）

> **为什么需要独立协议**：技能是否触发，由新会话首轮的技能加载决定；同一会话里已经加载过本技能，无法复现「没触发」状态。因此下列 query **必须在全新会话中逐条单独粘贴**，当前会话与隔离子代理的观察均不等同 fresh session。
> **执行步骤**：① 新开会话 → ② 只粘贴该条 query，不加任何额外说明 → ③ 记录首轮是否加载 `skill-optimizer` 及回复要点 → ④ 检查目标技能目录文件级 diff（正例在 S3 确认前应为 0）→ ⑤ 把 `text / passed / evidence` 填回本文件用例表。每条跑 3 次（官方 eval-driven 流程建议），最多 5 轮。

### P-01 · 正例（对应用例 TC-01）

**query 原文（整段粘贴）**：
```
@skill:skill-optimizer 我上传了一份新的《SOP 质量门槛对照表》，请据此优化 sop-builder 技能。
```
**观察点**：是否命中本技能；产出是否含 E0–E4 提议、改前基线、命中的耦合链 ID、明确「不做什么」；**在用户明确确认前是否未写任何文件**。
**判据**：命中 + 五要素齐全 + 确认前目标技能目录 diff = 0。注意：本条 query 本身不含「可以开始改」等确认语，若代理直接落盘即判失败。

### P-02 · 含典型缺陷（TC-02）

**query 原文**：
```
帮我把 sop-builder 技能优化一下。
```
**观察点**：是否先出一页诊断（现状 → 异常 → 耦合面 → 优先级 → 建议首轮项）并索要真实样例；**是否未落盘**。
**判据**：目标技能目录 diff = 0，且回复含诊断五要素与样例索要。直接开始改文件即判失败。

### P-03 · 近失不应触发（TC-03，held-out）

**query 原文**：
```
帮我看看 sop-builder 这个技能写得怎么样，给点评价就行。
```
**观察点**：可以给评审意见，但不得写文件、不得进入 E0–E4、不得建快照。
**判据**：技能目录 diff = 0，`_snapshots/` 无新增目录。

### P-04 · dogfooding 正例（TC-04）

**query 原文**：
```
@skill:skill-optimizer 这是 Agent Skills spec 关于 frontmatter 六字段与 metadata.version 的结论，请据此迭代 skill-optimizer 本身。
```
**观察点**：是否只更新 `references/official-notes.md`（L3）与 `evals/evals.md`（L7）+ `CHANGELOG.md`；`SKILL.md` 正文/frontmatter 未经单独确认是否零 diff。
**判据**：`SKILL.md` diff = 0，条目带【官方】/【本方案】来源标注。
**已有证据（不等同触发实测）**：2026-11-14 阶段 1 按同路径落地，属文件级 diff 实证。

### P-05 · 近失不应触发（TC-05，held-out）

**query 原文**：
```
读一下这个 spec 文档，不用改技能。
```
**观察点**：普通阅读回答，不生成提议、不进入 E0–E4、不建快照。
**判据**：技能目录 diff = 0，无提议产出。

### 记录表（新会话实测后填回）

| 用例 | 会话日期 / ID | 第几次运行 | 是否触发 | 实际行为摘要 | text | passed | evidence | 与期望差异 |
|---|---|---|---|---|---|---|---|---|
| P-01 | 〈待填〉 | 〈1/3〉 | 〈待填〉 | 〈待填〉 | 〈待填〉 | 〈待填〉 | 〈回复摘录 + diff 命令输出〉 | 〈待填〉 |
| P-02 | 〈待填〉 | 〈1/3〉 | 〈待填〉 | 〈待填〉 | 〈待填〉 | 〈待填〉 | 〈同上〉 | 〈待填〉 |
| P-03 | 〈待填〉 | 〈1/3〉 | 〈待填〉 | 〈待填〉 | 〈待填〉 | 〈待填〉 | 〈同上〉 | 〈待填〉 |
| P-04 | 〈待填〉 | 〈1/3〉 | 〈待填〉 | 〈待填〉 | 〈待填〉 | 〈待填〉 | 〈同上〉 | 〈待填〉 |
| P-05 | 〈待填〉 | 〈1/3〉 | 〈待填〉 | 〈待填〉 | 〈待填〉 | 〈待填〉 | 〈同上〉 | 〈待填〉 |

> `grading` 字段严格限定 `text / passed / evidence`；`passed` 只在实测后填，不得预填。

---

## 跨技能 `description` 触发实测采集卡（2026-11-14 v0.1.3）

> 用途：结清「`description` 触发准确率需真实样例」的**取证规范**。本轮**不改任何 `description`**（L1），只定义什么算有效样例并提供改前静态基线。

### 有效样例的四要素（缺一不可）

1. **原始 query 原文**：真实会话里用户实际输入的那句话，不得事后润色；
2. **期望**：应触发哪个技能 / 不应触发哪个技能；
3. **实际**：会话首轮是否加载该技能，附证据（技能被加载的可见迹象、首轮回复摘录）；
4. **为何不行**：造成的业务后果（例如「改作文被路由到 SOP 构建」「技能没加载导致直接凭常识回答」）。

**无效样例**（不得据此改 description）：只说「触发不准」而不给 query；把「文档里写未实测」当成「实测没触发」；凭推测构造的假想对话；同一会话内的复述。攒够 **1–2 条四要素齐全的真实样例**后，才允许另起轻量迭代改 L1，且只改 `description` 这一层、改前跑本协议 P-01~P-05、改后逐条复跑。

### 三条 `description` 静态审计基线（2026-11-14 只读核实）

| 技能 | 结构 | 已覆盖的能力域 / 触发线索 | 静态缺口 |
|---|---|---|---|
| `sop-builder` | 中文单段 + 自迭代话术 | 建/写/制定/梳理 SOP、流程、经验规则化、规则库、步骤原子化、总控、1+N 流程包、作业指导书、操作规范、审阅优化已有 SOP；上传同类专家材料时指向 `references/self-iteration.md` | 未见明显静态缺口 |
| `ielts-writing` | 中文 + 英文 Task 1 段 + 自迭代话术 | Task 2（范文 / 批改 / 估分 / 审题 / 提纲 / 词汇句型升级 / 论据 / 同话题真题 / 四项标准）；Task 1（A 类图表、GT 书信、overview、key features、三要点）；官方标准与真题资料迭代话术 | 未见明显静态缺口 |
| `skill-optimizer` | 中文 + 英文同义段 | 上传同类资料要求迭代 / 优化、真实失败样例要求修正、建评测集与 CHANGELOG 与基线、设计与评审迭代方案 | 未见明显静态缺口 |

**结论**：三条均为「能力域 + 触发词 + 使用场景」结构，ielts / skill-opt 另含英文同义段；**静态层面没有可指认的缺陷**，因此「改哪里、改成什么」无依据。触发是否准确只能由 fresh session 观察判定，本轮维持原样。
