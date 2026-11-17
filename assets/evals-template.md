# 评测集 / 双样例回归模板

> 复制到目标技能 `evals/evals.md`。满足官方 22 项自检中「At least three evaluations created」的最低要求。
> 判据原则：样例跑不通时**只调整样例**，绝不改脚本阈值或词表。

```markdown
# <skill-name> 回归评测集

> 基线版本 <v0.1.0>，快照：<_snapshots 路径>。每次迭代前后各跑一次。

## 用例表

| 用例 ID | 类型 | 输入（真实样例） | 期望 | 改前实际 | 改后实际 | 通过判据 | 关联文件与阈值 | 回归命令 | held-out |
|---|---|---|---|---|---|---|---|---|---|
| TC-01 | 合格 | 〈…〉 | 〈…〉 | 〈…〉 | 〈待填〉 | 〈可自动判定〉 | 〈路径:行号〉 | 〈命令〉 | train |
| TC-02 | 含典型缺陷 | 〈…〉 | 〈…〉 | 〈…〉 | 〈待填〉 | 〈可自动判定〉 | 〈路径:行号〉 | 〈命令〉 | train |
| TC-03 | 近失不应触发 | 〈共享关键词但意图不同〉 | 不触发 / 不改写文件 | 〈…〉 | 〈待填〉 | 〈可自动判定〉 | description | 〈命令〉 | held-out |

## 改前基线记录（实测）

〈粘贴 --json 输出或关键指标表；不得凭记忆填写〉

## 改后回归记录

〈逐字段比对结论 + 快照 diff 结论 + 是否无回退〉
```

## 三条填好的示例 case（来自 2026-11-13 真实回归）

| 用例 ID | 类型 | 输入 | 期望 | 改前实际 | 通过判据 | 关联文件与阈值 | 回归命令 | held-out |
|---|---|---|---|---|---|---|---|---|
| TC-01 | 合格 | `ielts-writing/evals/TC-01_good.txt`（279 词 / 4 段英文议论文） | 11/11 checks pass | 默认模式退出 0，11 项全通过 | `--strict` 退出 0；`--json` checks 明细与改前逐字段一致 | `essay_check.py:156-170` | `python essay_check.py evals/TC-01_good.txt --strict` | train |
| TC-02 | 含典型缺陷 | `ielts-writing/evals/TC-02_flawed.txt`（213 词 / 5 段 / 套话 / 立场缺失） | 11 项 checks 失败 | 默认模式退出 0（缺陷不被门禁捕获） | `--strict` 退出 1；默认模式仍退出 0 | `essay_check.py:156-170, main()` | `python essay_check.py evals/TC-02_flawed.txt --strict` | train |
| TC-03 | 输入错误 / 近失 | 不存在的文件路径 | 退出 2 + 可读报错，不抛 traceback | 改前抛未捕获 `FileNotFoundError` | stderr 含 `Cannot read input:` | `essay_check.py main()` | `python essay_check.py evals/DOES_NOT_EXIST.txt --strict` | held-out |

## grading 字段

结构化评分记录字段严格限定为 `text / passed / evidence`（【官方示例】完整版 skill-creator）。benchmark 汇总 `pass_rate ± stddev`、耗时、tokens、与 baseline 的 delta。

## 追加用例约定

每吸收一份新资料，追加 1 条正例 + 1 条近失负例，写明来源资料名与关联文件；详见 `references/safety-and-evals.md` 第 6 章。
