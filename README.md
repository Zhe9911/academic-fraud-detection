# Academic Fraud Detection Skill

An AI-agent skill for auditing **paper figures, raw/processed data, statistics, code, and reproducibility claims**.

Despite the repository name, this skill is not a broad background-investigation tool. It is focused on technical integrity checks: whether the paper's figures, data, tables, statistics, and code are internally consistent and traceable.

## What It Checks

- Figure/image issues: duplicated panels, transformed reuse, splicing, relabeling, chart/caption mismatch.
- Data issues: missing raw data, mismatched metadata, duplicated samples, impossible values, inconsistent sample counts.
- Statistics issues: unreproducible p-values, confidence intervals, percentages, effect sizes, degrees of freedom, or error bars.
- Code issues: missing inputs, stale notebooks, hard-coded results, incomplete dependencies, undocumented filtering, non-reproducible outputs.
- Reporting: neutral evidence tables with locations, limitations, benign alternatives, and next checks.

## Out of Scope

This skill does **not** focus on plagiarism, text reuse, citation anomalies, author identity, affiliations, CV claims, publication lists, retraction status, or institutional background checks.

It performs technical risk triage, not final misconduct determination.

## Install

### Codex

Install into a folder named `academic-fraud-detection`, matching the skill name in `SKILL.md`.

macOS/Linux:

```bash
git clone https://github.com/Zhe9911/academic-fraud-detection-skill ~/.codex/skills/academic-fraud-detection
```

Windows PowerShell:

```powershell
git clone https://github.com/Zhe9911/academic-fraud-detection-skill "$env:USERPROFILE\.codex\skills\academic-fraud-detection"
```

Invoke:

```text
$academic-fraud-detection
```

### Claude Code / Other Agents

Clone the repository and ask the agent to follow `AGENTS.md`, `CLAUDE.md`, or `SKILL.md`.

```bash
git clone https://github.com/Zhe9911/academic-fraud-detection-skill
```

## Example Prompt

```text
Use $academic-fraud-detection to audit this paper, supplementary files, dataset, and code repository for figure duplication, data/statistical inconsistencies, and reproducibility blockers. Produce a neutral evidence table with limitations and recommended next checks.
```

## Files

```text
SKILL.md
AGENTS.md
CLAUDE.md
LICENSE
agents/openai.yaml
references/
  code-reproducibility-checks.md
  data-statistics-checks.md
  figure-image-checks.md
  reporting-template.md
```

## Responsible Use

Use primary artifacts whenever possible: paper PDF, supplements, original figures, raw data, processed data, metadata, code repository, notebooks, environment files, protocols, and repository commits.

Do not turn technical anomalies into public accusations. State what was observed, what is uncertain, what benign explanations exist, and what material would confirm or refute the issue.

## License

MIT License. See `LICENSE`.

---

# 学术图表、数据与代码完整性审计 Skill

这是一个适用于 AI agent 的 skill，用于审计论文中的 **图表、原始/处理后数据、统计结果、代码和可复现性声明**。

虽然仓库名包含 academic fraud detection，但这个 skill 不是广义背景调查工具。它关注技术完整性：论文中的图、数据、表格、统计和代码是否彼此一致、可追踪、可复核。

## 可以检查什么

- 图像/图表问题：panel 重复、变换后复用、拼接、重标注、图表与 caption 不一致。
- 数据问题：缺少原始数据、元数据错配、样本重复、不可能数值、样本量不一致。
- 统计问题：p 值、置信区间、百分比、效应量、自由度、误差线无法复算或互相矛盾。
- 代码问题：缺少输入文件、notebook 输出陈旧、硬编码结果、依赖不完整、过滤步骤未说明、输出不可复现。
- 报告输出：中立证据表，包含位置、局限性、可能的良性解释和下一步核查建议。

## 不包含什么

这个 skill **不重点处理** 抄袭、文本复用、引用异常、作者身份、单位、CV、发表列表、撤稿状态或机构背景调查。

它做的是技术风险初筛，不是最终学术不端裁定。

## 安装

### Codex

请安装到名为 `academic-fraud-detection` 的目录，这与 `SKILL.md` 中的 skill 名一致。

macOS/Linux：

```bash
git clone https://github.com/Zhe9911/academic-fraud-detection-skill ~/.codex/skills/academic-fraud-detection
```

Windows PowerShell：

```powershell
git clone https://github.com/Zhe9911/academic-fraud-detection-skill "$env:USERPROFILE\.codex\skills\academic-fraud-detection"
```

调用：

```text
$academic-fraud-detection
```

### Claude Code / 其他 Agent

克隆仓库后，让 agent 按 `AGENTS.md`、`CLAUDE.md` 或 `SKILL.md` 执行。

```bash
git clone https://github.com/Zhe9911/academic-fraud-detection-skill
```

## 示例 Prompt

```text
使用 $academic-fraud-detection 审计这篇论文、补充材料、数据集和代码仓库，检查图像重复、数据/统计不一致和可复现性阻碍。请输出中立证据表、局限性和下一步核查建议。
```

## 文件

```text
SKILL.md
AGENTS.md
CLAUDE.md
LICENSE
agents/openai.yaml
references/
  code-reproducibility-checks.md
  data-statistics-checks.md
  figure-image-checks.md
  reporting-template.md
```

## 负责任使用

尽量使用一手材料：论文 PDF、补充材料、原始图、原始数据、处理后数据、元数据、代码仓库、notebook、环境文件、protocol 和 commit。

不要把技术异常直接写成公开指控。应说明观察到什么、哪里不确定、可能有哪些良性解释，以及需要哪些材料来确认或排除问题。

## 许可证

MIT License。详见 `LICENSE`。
