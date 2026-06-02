# Academic Fraud Detection Skill

A Codex skill for triaging academic integrity risks and organizing evidence in a neutral, reproducible way.

This skill is intended for research-integrity review, manuscript screening, peer-review support, evidence preparation, and follow-up checks on papers, datasets, figures, references, CVs, grants, or publication records.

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

## Installation

Copy this folder into your Codex skills directory:

```text
~/.codex/skills/academic-fraud-detection
```

On Windows, the path is typically:

```text
C:\Users\<you>\.codex\skills\academic-fraud-detection
```

Then invoke the skill with:

```text
$academic-fraud-detection
```

## Example Prompt

```text
Use $academic-fraud-detection to assess this paper and its supplementary data for image duplication, impossible statistics, and citation anomalies. Produce a neutral evidence table with limitations and recommended next checks.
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

No license is declared yet. Add a license before encouraging third-party reuse.

---

# 学术造假检测 Skill

这是一个用于 Codex 的 skill，目标是帮助进行学术诚信风险初筛，并以中立、可复核的方式整理证据。

它适用于科研诚信审查、论文初筛、同行评审辅助、证据整理，以及对论文、数据集、图片、参考文献、简历、基金材料或发表记录进行后续核查。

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

## 安装方法

将该文件夹复制到 Codex 的 skills 目录：

```text
~/.codex/skills/academic-fraud-detection
```

在 Windows 上通常是：

```text
C:\Users\<你的用户名>\.codex\skills\academic-fraud-detection
```

然后用下面的方式调用：

```text
$academic-fraud-detection
```

## 示例 Prompt

```text
Use $academic-fraud-detection to assess this paper and its supplementary data for image duplication, impossible statistics, and citation anomalies. Produce a neutral evidence table with limitations and recommended next checks.
```

也可以用中文描述任务，例如：

```text
使用 $academic-fraud-detection 检查这篇论文和补充数据中是否存在图片重复、统计结果不一致、引用异常等问题，并输出中立的证据表、局限性和下一步核查建议。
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

目前尚未声明许可证。如果希望鼓励第三方复用，建议之后补充明确的开源许可证。
