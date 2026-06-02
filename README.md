# Academic Fraud Detection Skill

An AI-agent skill for triaging academic integrity risks and organizing evidence in a neutral, reproducible way.

The repository is packaged as a Codex skill, but the workflow is not Codex-specific. Claude Code, other coding agents, and general AI assistants can also use the same `SKILL.md` and `references/` files as an instruction pack.

This skill is intended for research-integrity review, manuscript screening, peer-review support, evidence preparation, and follow-up checks on papers, datasets, figures, references, CVs, grants, or publication records.

## Compatibility

This repository can be used in several ways:

- **Codex / OpenAI agent skills**: install the folder as a skill and invoke `$academic-fraud-detection`.
- **Claude Code**: open this repository in Claude Code. The included `CLAUDE.md` points Claude to `SKILL.md` and the reference files.
- **Other AI agents**: provide `SKILL.md` as the main instruction file, then load only the relevant files from `references/`.
- **Manual use**: read `SKILL.md` for the workflow and use `references/reporting-template.md` to structure a report.

## What This Skill Helps With

- Detecting possible image or figure duplication.
- Checking suspicious figure manipulation patterns.
- Recomputing or sanity-checking reported statistics.
- Reviewing datasets, metadata, code, and data-availability claims.
- Assessing plagiarism, text reuse, and citation problems.
- Checking fabricated, mismatched, or unsupported references.
- Screening for paper-mill style patterns.
- Verifying publication lists, CV claims, affiliations, grants, and author records.
- Preparing neutral evidence reports for journals, institutions, collaborators, or reviewers.

## What It Does Not Do

This skill does not make final misconduct determinations.

It helps identify indicators, inconsistencies, and issues that may require explanation. Final decisions about research misconduct should be made by journals, institutions, funders, or other responsible bodies with access to original records and due process.

Avoid using this skill to make public accusations. Use it to prepare clear, evidence-based, neutral reports.

## Installation and Use

### Codex

Install directly from GitHub. The destination folder should be named `academic-fraud-detection`, because that is the skill name in `SKILL.md`.

macOS/Linux:

```bash
git clone https://github.com/Zhe9911/academic-fraud-detection-skill ~/.codex/skills/academic-fraud-detection
```

Windows PowerShell:

```powershell
git clone https://github.com/Zhe9911/academic-fraud-detection-skill "$env:USERPROFILE\.codex\skills\academic-fraud-detection"
```

Then invoke the skill with:

```text
$academic-fraud-detection
```

### Claude Code

Clone or open this repository in Claude Code:

```bash
git clone https://github.com/Zhe9911/academic-fraud-detection-skill
```

Then ask Claude Code to use the repository instructions:

```text
Use the Academic Fraud Detection Skill in this repository to assess this paper and supplementary data for academic integrity risks.
```

Claude Code should read:

- `CLAUDE.md` for the adapter note
- `SKILL.md` for the main workflow
- relevant files in `references/` for specific checks

### Other AI Agents

Clone or download this repository, provide the agent with `SKILL.md` first, then ask it to load only the relevant reference file:

- `references/figure-image-checks.md` for image or figure concerns
- `references/data-statistics-checks.md` for data or statistical concerns
- `references/text-record-checks.md` for plagiarism, citation, CV, authorship, or publication-record concerns
- `references/reporting-template.md` for detailed report drafting

## Example Prompts

```text
Use $academic-fraud-detection to assess this paper and its supplementary data for image duplication, impossible statistics, and citation anomalies. Produce a neutral evidence table with limitations and recommended next checks.
```

```text
Use the Academic Fraud Detection Skill in this repository. Check the provided manuscript, figures, and references for research-integrity risk indicators. Do not make accusations; report evidence, uncertainty, benign alternatives, and next checks.
```

## Expected Output

The skill is designed to produce concise triage reports with:

- overall risk level
- evidence inventory
- evidence table
- exact artifact locations
- direct observations separated from inference
- plausible benign explanations
- limitations
- recommended next checks

## Repository Contents

```text
academic-fraud-detection/
├── SKILL.md
├── README.md
├── LICENSE
├── AGENTS.md
├── CLAUDE.md
├── agents/
│   └── openai.yaml
└── references/
    ├── data-statistics-checks.md
    ├── figure-image-checks.md
    ├── reporting-template.md
    └── text-record-checks.md
```

## Responsible Use

Prefer primary and authoritative sources, such as article PDFs, supplementary files, raw data repositories, publisher pages, journal notices, PubMed, Crossref, ORCID, Retraction Watch, trial registries, grant databases, and institutional statements.

Do not rely on venue reputation, author identity, nationality, writing style, or AI-detector scores as evidence of misconduct. Treat community comments, social media, and blogs as leads until independently verified.

## License

This project is released under the MIT License. See `LICENSE`.

---

# 学术造假检测 Skill

这是一个适用于 AI agent 的 skill，用于帮助进行学术诚信风险初筛，并以中立、可复核的方式整理证据。

这个仓库按 Codex skill 的格式打包，但工作流本身并不只适用于 Codex。Claude Code、其他编程 agent，以及通用 AI 助手也可以把 `SKILL.md` 和 `references/` 作为一组任务说明来使用。

它适用于科研诚信审查、论文初筛、同行评审辅助、证据整理，以及对论文、数据集、图片、参考文献、简历、基金材料或发表记录进行后续核查。

## 兼容性

这个仓库可以用几种方式使用：

- **Codex / OpenAI agent skills**：把整个文件夹安装为 skill，然后调用 `$academic-fraud-detection`。
- **Claude Code**：在 Claude Code 中打开该仓库。仓库中的 `CLAUDE.md` 会提示 Claude 读取 `SKILL.md` 和相关参考文件。
- **其他 AI agent**：先把 `SKILL.md` 作为主说明文件提供给 agent，再按任务类型加载 `references/` 下的对应文件。
- **人工使用**：阅读 `SKILL.md` 了解流程，并用 `references/reporting-template.md` 组织报告。

## 这个 Skill 可以帮助做什么

- 检查图片或图表是否存在疑似重复使用。
- 检查图片是否存在疑似不当处理或拼接痕迹。
- 复算或初步核查论文中报告的统计结果。
- 检查数据集、元数据、代码和数据可用性声明。
- 评估抄袭、文本重复使用和引用问题。
- 检查伪造、错配或无法支持原文论断的参考文献。
- 筛查疑似论文工厂常见模式。
- 核查发表列表、简历声明、单位隶属、基金和作者记录。
- 为期刊、机构、合作者或审稿人准备中立的证据报告。

## 这个 Skill 不做什么

这个 skill 不会给出最终的学术不端裁定。

它的作用是识别风险信号、不一致之处，以及需要进一步解释的问题。关于学术不端的最终判断，应由期刊、机构、基金方或其他有权限的责任主体在掌握原始记录并遵循正当程序后作出。

不建议用这个 skill 直接发布公开指控。更合适的用法是生成清晰、基于证据、措辞中立的报告。

## 安装和使用

### Codex

可以直接从 GitHub 安装。目标文件夹应命名为 `academic-fraud-detection`，因为这是 `SKILL.md` 中定义的 skill 名称。

macOS/Linux：

```bash
git clone https://github.com/Zhe9911/academic-fraud-detection-skill ~/.codex/skills/academic-fraud-detection
```

Windows PowerShell：

```powershell
git clone https://github.com/Zhe9911/academic-fraud-detection-skill "$env:USERPROFILE\.codex\skills\academic-fraud-detection"
```

然后用下面的方式调用：

```text
$academic-fraud-detection
```

### Claude Code

在 Claude Code 中克隆或打开这个仓库：

```bash
git clone https://github.com/Zhe9911/academic-fraud-detection-skill
```

然后要求 Claude Code 使用仓库中的说明：

```text
Use the Academic Fraud Detection Skill in this repository to assess this paper and supplementary data for academic integrity risks.
```

Claude Code 应该读取：

- `CLAUDE.md`：适配说明
- `SKILL.md`：主工作流
- `references/` 中与任务相关的具体检查文件

### 其他 AI Agent

克隆或下载这个仓库，先把 `SKILL.md` 提供给 agent，然后根据任务类型加载对应参考文件：

- `references/figure-image-checks.md`：图片或图表问题
- `references/data-statistics-checks.md`：数据或统计问题
- `references/text-record-checks.md`：抄袭、引用、简历、作者身份或发表记录问题
- `references/reporting-template.md`：详细报告撰写

## 示例 Prompt

```text
Use $academic-fraud-detection to assess this paper and its supplementary data for image duplication, impossible statistics, and citation anomalies. Produce a neutral evidence table with limitations and recommended next checks.
```

```text
使用这个仓库中的 Academic Fraud Detection Skill，检查所提供论文、图片和参考文献中的科研诚信风险信号。不要做公开指控；请报告证据、不确定性、可能的良性解释和下一步核查建议。
```

## 预期输出

这个 skill 倾向于生成简洁的初筛报告，通常包括：

- 总体风险等级
- 证据材料清单
- 证据表
- 精确到页面、图号、表号或链接的位置
- 直接观察与推断的区分
- 可能的良性解释
- 当前核查的局限性
- 建议的下一步核查

## 仓库内容

```text
academic-fraud-detection/
├── SKILL.md
├── README.md
├── LICENSE
├── AGENTS.md
├── CLAUDE.md
├── agents/
│   └── openai.yaml
└── references/
    ├── data-statistics-checks.md
    ├── figure-image-checks.md
    ├── reporting-template.md
    └── text-record-checks.md
```

## 负责任使用

优先使用一手和权威来源，例如论文 PDF、补充材料、原始数据仓库、出版社页面、期刊公告、PubMed、Crossref、ORCID、Retraction Watch、临床试验注册库、基金数据库和机构声明。

不要把期刊声誉、作者身份、国籍、写作风格或 AI 检测器分数作为学术不端证据。社区评论、社交媒体和博客内容可以作为线索，但在独立核实前不应视为证据。

## 许可证

本项目使用 MIT License 发布。详见 `LICENSE`。
