# 官方规范摘要与来源标注

> 本文汇总「怎么写 Skill、怎么评估与迭代」的官方依据，供写 `SKILL.md`、改 frontmatter、设计评测时参考。
> **可信度标签**：**【官方】** 官方文档 / 规范 / 工程博客 / 官方仓库；**【官方示例】** 官方仓库内 skill-creator 等实现；**【社区】** 第三方实践；**【推测】** 无一手证据。
> 最后更新 2026-11-13。所有 URL 来自本轮实际检索结果；未逐字核验的页面已明确标注。

---

## 1. 平台 `skill-creator`（本机内置精简版）【官方】

路径：`D:\WorkBuddy\resources\app.asar.unpacked\resources\plugins\workbuddy-builtin\skills\skill-creator\SKILL.md`

- **Step 1** 用具体用例理解需求（对已有技能同样有价值）；**Step 2** 把用例映射为可复用的 `scripts/ references/ assets/`；**Step 3** 从零创建必须跑 `init_skill.py`（技能已存在只需迭代时跳过）；**Step 4** 先落可复用资源、删除示例文件、`SKILL.md` 用 imperative/infinitive 语气回答「目的 / 何时用 / 怎么用」并引用全部资源；**Step 5** `package_skill.py` 先校验再打包 zip；**Step 6** 迭代。
- **Step 6: Iterate**（第 216–224 行）是本机版本唯一的迭代规范：真实任务中使用 → 记录卡点/低效 → 定位应改 `SKILL.md` 还是 bundled resources → 实施改动并再测。
- 编辑已安装的市场技能时，保存成功后写 `"userModified": true` 到 `_skillhub_meta.json` / `_knot_meta.json` 防覆盖；**本地自建技能无这两个 meta 文件，按官方说明静默跳过**，不得创建。
- `init_skill.py` 生成 `SKILL.md` 模板 + `scripts/example.py` + `references/api_reference.md` + `assets/example_asset.txt`（后三者需删）；实现上 `--path` 必填、命名约束只打印不强制。
- `quick_validate.py` 逐条校验：`SKILL.md` 存在；以 `---` 开头且能提取 frontmatter；含 `name:` 与 `description:`；`name` 匹配 `^[a-z0-9-]+$`；`name` 不以 `-` 首尾、不含 `--`；`description` 不含 `<` 或 `>`。**不校验** `agent_created`、`version`、≤40 字符、目录名一致性、第三人称、正文长度。
- `package_skill.py` 复用上述校验，通过才打包为 `<name>.zip`（zip 内保留技能目录名为顶层）。

## 2. frontmatter 规范与版本落点

**【官方】本机 skill-creator**：frontmatter 必需 `name` + `description`；**MUST 含 `agent_created: true`**，否则 `skill_manage` 日后无法修改/删除该技能（该要求针对新建；存量自建技能回溯补写的行为官方未定义）。`description` 用第三人称 "This skill should be used when…"，写清「做什么 + 何时用」。

**【本方案】2026-11-14 实测补充**：经用户明确授权，对 `sop-builder` / `ielts-writing` 两个存量技能补写 `agent_created: true`，`quick_validate.py` 均 `Skill is valid!` EXIT 0、双样例回归与改前逐字段一致、`SKILL.md` 正文与快照逐字节一致，未观察到本地副作用。此结论仅限「本地结构校验 + 无本地副作用」，不代表 `skill_manage` 平台侧行为已验证。见工作区《双技能首轮体检报告.md》§5.4。

**【官方】Agent Skills spec**（https://agentskills.io/specification ）：只定义 6 个顶层字段 —— `name` / `description` / `license` / `compatibility` / `metadata` / `allowed-tools`；`version` 仅以 `metadata.version` 示例值出现。向 claude.ai 上传、走 Skills API 或打包时，**白名单外顶层字段会 hard error**（`Unexpected key(s) in SKILL.md frontmatter...`）。

**落地结论【本方案】**：
- 新建技能写 `agent_created: true`；
- 版本号记在技能根 `CHANGELOG.md`，**不写顶层 `version`**；`metadata` 属 6 字段白名单内，`metadata.version` 子键已于 2026-11-14 试写（本地 `quick_validate.py` 通过、未 hard error），但**平台是否读取该子键、以及上传 Skills API 时的行为无法从本平台一侧核实**（本地 `quick_validate.py` 不校验字段白名单），故不作为版本来源、试后已移除；
- 存量技能补 `agent_created: true` 须用户明确授权；2026-11-14 已获授权并对两个存量技能补写、实测通过（§5.4）；
- frontmatter 使用 LF 换行，`description` 避免尖括号。

## 3. Progressive Disclosure 与写作约束【官方】

- 三级加载：① `name`+`description` 常驻（约 100 词）→ ② `SKILL.md` 正文触发时载入（< 5k words，静态约束建议 **< 500 行**）→ ③ bundled resources 按需（脚本可执行而不读入上下文）。
- 同一信息只存于 `SKILL.md` 或 `references/` **其一**，不得重复；详细资料下沉 references，`references/` 保持**一层深**（深链可能被 `head -100` 截断），长文件加 TOC；> 10k words 的 references 在 `SKILL.md` 给 grep 检索模式。
- 正文用 imperative/infinitive（动词开头），禁第二人称；明确区分 `Run X`（执行）与 `See X`（阅读）；术语全文一致；禁止时效性信息（如 "if before August 2025"），过时内容移入折叠 `Old patterns` 段；MCP 工具写全限定名；`allowed-tools` 按最小权限复核；质量关键路径内建 `validate → fix → repeat` 反馈环。
- 触发相关：官方强调 "Seeing a skill trigger tells you Claude found it, not that it did what you intended"；用 **fresh session** 测试，避免编写期残留上下文掩盖指令缺陷；`name` + `description` 决定触发，"Pay special attention to the name and description"。

## 4. eval-driven 流程（完整版 skill-creator）【官方示例】

来源：https://raw.githubusercontent.com/anthropics/skills/main/skills/skill-creator/SKILL.md （本机内置版为精简版，**不含**以下内容）

- **触发评测集**：约 20 条 query；8–10 条应触发（不同措辞、隐含意图、与相邻技能竞争但应胜出），8–10 条**近失不应触发**（共享关键词但意图不同，官方称其最有价值）。简单 one-step 请求（如「读这个 PDF」）模型自己就能完成、不会 consult skill，属无效样例。
- 按 **60% train / 40% held-out** 切分，每条跑 3 次，最多 5 轮，按 held-out 分数选 `best_description`，展示 before/after 分数。
- 结构：`skill-snapshot/` 作 baseline 且必须与 with-skill 同批启动（不要先跑完 with-skill 再补基线）；`evals/evals.json` 先只写 prompts、运行期补 assertions；`grading.json` 字段严格为 `text / passed / evidence`；benchmark 输出 `pass_rate ± stddev`、time、tokens、delta；下一轮 `iteration-N+1/` 全量重跑且仍带 baseline；blind A/B 为可选高级步骤，需 subagents。
- 分发前 `claude plugin eval` 低于阈值可 exit non-zero 作门禁；评测环境限制为只读工具，防止测试中真去 push 分支 / 建 PR / 调外部 API。
- 改进原则：泛化而非过拟合（`don't make fiddly overfitty changes`）、读 transcripts 而不只看 outputs、删除不产生价值的内容（`Remove things that aren't pulling their weight`）、`Explain the why` 而非堆 `MUST/ALWAYS/NEVER`（全大写是 yellow flag）、`Keep the prompt lean`。

## 5. degrees of freedom（指令强度分级）【官方】

来源：https://platform.claude.com/docs/zh-CN/agents-and-tools/agent-skills/best-practices

| 自由度 | 适用 | 写法 |
|---|---|---|
| 高 | 多路径有效、依赖上下文 | 文本指令，给目标与判据 |
| 中 | 有首选模式 | 带参脚本或伪代码 |
| 低 | 操作脆弱、顺序敏感、一致性关键 | 不可改的精确命令 |

官方比喻：「两侧是悬崖的窄桥」需低自由度，「无危险的旷野」可高自由度。迭代时据此决定新规则写多硬，避免把所有约束都写成一票否决。

## 6. 官方 22 项自检要点（**可确认子集**）

以下条目有本轮检索到的一手依据；**其余条目原页未逐条取得，标「待核对官方原页」，不得编造**：

- 至少创建 3 条 evaluations（`At least three evaluations created`）。
- `SKILL.md` body < 500 行；`references/` 一层深；长 reference 加 TOC。
- 无时效性信息；术语全文一致；区分 `Run X` / `See X`。
- `description` 写清 what + when、第三人称、无尖括号；`name` hyphen-case 且与目录名一致。
- 质量关键路径有 `validate → fix → repeat`；`allowed-tools` 最小权限；bundled files 与代码依赖已审计。
- 官方 Checklist 另提到跨 Haiku / Sonnet / Opus 测试等条目——本环境未验证适用性，列待核对。

Claude Code 团队博客补充【官方示例】：`Gotchas` 段常是信号密度最高的内容，应随使用持续累积。来源：https://claude.com/blog/lessons-from-building-claude-code-how-we-use-skills

## 7. 来源清单与可信度边界

| 来源 | URL | 标签 |
|---|---|---|
| 官方完整版 skill-creator | https://raw.githubusercontent.com/anthropics/skills/main/skills/skill-creator/SKILL.md | 官方示例 |
| Anthropic 工程博客（四准则：Start with evaluation / Structure for scale / Think from Claude's perspective / Iterate with Claude） | https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills | 官方 |
| 官方 best-practices（自由度、静态约束） | https://platform.claude.com/docs/zh-CN/agents-and-tools/agent-skills/best-practices | 官方 |
| Claude Code 官方 docs（触发 ≠ 达成意图、fresh session） | https://code.claude.com/docs/en/skills | 官方 |
| Agent Skills spec（6 字段、metadata.version） | https://agentskills.io/specification | 官方 |
| 官方仓库顶层结构（无 CHANGELOG.md） | https://github.com/anthropics/skills | 官方 |
| 社区：skill 与其测试应一起版本化 | https://developers.redhat.com/articles/2026/10/01/master-your-skills-building-skills-you-can-trust | 社区 |
| 社区：反馈回灌成新测试用例、版本归因 | https://www.braintrust.dev/articles/what-is-prompt-management | 社区 |
| 社区：自迭代 observe→log→scheduled apply→human approve 与三类风险 | https://brainfck.org/t/self-improving-agents | 社区 |

**核验限制（如实标注）**：`platform.claude.com` 英文 best-practices / overview 原页在本区域被重定向拦截，本轮依据官方中文/日文版搜索摘要与官方内容镜像交叉核对，结论一致但**未做英文原页逐字比对**。

## 8. 「未搜到 / 证据不足」清单（不得编造）

- 官方**未发布** skill 版本号或 CHANGELOG 的强制规范；spec 仅把 `version` 作为 `metadata` 示例，官方仓库顶层无 `CHANGELOG.md`。本方案的 E4 版本递增属自有工程约定。
- 官方**未给出**触发准确率的量化合格阈值；第三方所称 "triggers on 90% of relevant queries" 自称 aspirational target，非官方 SLA。
- 官方**未把**「agent 自动 create / edit / evaluate Skills」做成产品能力；工程博客原文仅为 "Looking further ahead, we hope to enable…"，属远期展望。
- 官方**未给出**「跨文件耦合链同步」的专门术语或工具；S1–S4 / I1–I4 与第 4 章 checklist 均为【本方案】自建。
- 官方 22 项 Checklist 原页未逐条取得，第 6 章只列可确认子集。
- 社区自迭代缺乏严谨对照数据（无回归率、无基线对照），不得当作已验证方法。
- prompt 管理领域的 A/B、canary、champion/challenger、自动回滚属【社区】迁移，无一手证据表明 Anthropic 针对 Agent Skills 推荐过同样流水线。

## 9. 标注原则

在 `SKILL.md`、`references/`、任何输出中，凡引用规范处必须标明属于 **【官方】/【本方案】/【社区】**。禁止把自建约定写成平台原生能力，禁止把社区实践写成官方推荐，禁止把远期展望写成现有功能。
