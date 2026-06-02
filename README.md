# Academic Fraud Detection Skill

An AI-agent skill for auditing paper figures, raw data, statistical results, code, and reproducibility claims.

The repository is packaged as a Codex skill, but the workflow is not Codex-specific. Claude Code, other coding agents, and general AI assistants can also use the same `SKILL.md` and `references/` files as an instruction pack.

This skill is focused on technical checks of research outputs: figures, charts, tables, raw data, processed data, metadata, statistical results, analysis scripts, notebooks, repositories, and data/code availability claims.

## Compatibility

This repository can be used in several ways:

- **Codex / OpenAI agent skills**: install the folder as a skill and invoke `$academic-fraud-detection`.
- **Claude Code**: open this repository in Claude Code. The included `CLAUDE.md` points Claude to `SKILL.md` and the reference files.
- **Other AI agents**: provide `SKILL.md` as the main instruction file, then load only the relevant files from `references/`.
- **Manual use**: read `SKILL.md` for the workflow and use `references/reporting-template.md` to structure a report.

## What This Skill Helps With

- Detecting possible image, figure, blot, gel, microscopy, or chart duplication.
- Checking suspicious image transformations, splicing, cropping, relabeling, or panel mismatch.
- Comparing figures and charts against captions, tables, raw data, processed data, and plotting code.
- Recomputing or sanity-checking reported statistics, p-values, confidence intervals, sample sizes, percentages, and effect sizes.
- Checking impossible or internally inconsistent numerical values.
- Reviewing raw data, processed data, metadata, sample IDs, and data availability claims.
- Mapping paper results to code, notebooks, scripts, workflow files, and repository commits.
- Checking whether code can plausibly reproduce the reported tables, figures, and statistical results.
- Preparing neutral technical evidence reports focused on paper figures, data, statistics, and code.

## What It Does Not Do

This skill does not make final misconduct determinations.

It also does not focus on plagiarism, text reuse, citation anomalies, author identity, affiliation history, CV claims, publication lists, retraction status, or institutional background checks. Those are outside the intended scope unless a user explicitly asks for them separately.

It helps identify technical indicators, inconsistencies, and issues that may require explanation. Final decisions about research misconduct should be made by journals, institutions, funders, or other responsible bodies with access to original records and due process.

Avoid using this skill to make public accusations. Use it to prepare clear, evidence-based, neutral technical reports.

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
Use the Academic Fraud Detection Skill in this repository to audit the paper's figures, raw data, statistical results, code, and reproducibility claims.
```

Claude Code should read:

- `CLAUDE.md` for the adapter note
- `SKILL.md` for the main workflow
- relevant files in `references/` for specific checks

### Other AI Agents

Clone or download this repository, provide the agent with `SKILL.md` first, then ask it to load only the relevant reference file:

- `references/figure-image-checks.md` for image, figure, chart, blot, gel, microscopy, or visual-data concerns
- `references/data-statistics-checks.md` for raw data, metadata, numerical consistency, and statistical concerns
- `references/code-reproducibility-checks.md` for code, notebooks, repositories, pipelines, and reproducibility concerns
- `references/reporting-template.md` for detailed report drafting

## Example Prompts

```text
Use $academic-fraud-detection to audit this paper, supplements, dataset, and code repository for figure duplication, statistical inconsistencies, data availability issues, and reproducibility blockers. Produce a neutral evidence table with limitations and recommended next checks.
```

```text
Use the Academic Fraud Detection Skill in this repository. Check whether the provided figures, raw data, processed data, and analysis code are internally consistent with the paper's reported results. Do not make accusations; report evidence, uncertainty, benign alternatives, and next checks.
```

## Expected Output

The skill is designed to produce concise technical triage reports with:

- overall technical integrity risk
- evidence inventory
- evidence table
- exact artifact locations
- direct observations separated from inference
- reproducibility blockers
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
    ├── code-reproducibility-checks.md
    ├── data-statistics-checks.md
    ├── figure-image-checks.md
    └── reporting-template.md
```

## Responsible Use

Prefer primary and technical sources, such as article PDFs, supplementary files, raw data repositories, processed data, metadata, code repositories, protocols, environment files, publisher pages, and archive records.

Do not rely on venue reputation, author identity, nationality, writing style, or AI-detector scores as evidence. Treat community comments, social media, and blogs as leads until independently verified against paper artifacts, data, or code.

## License

This project is released under the MIT License. See `LICENSE`.

---

# 学术图表、数据与代码完整性审计 Skill

这是一个适用于 AI agent 的 skill，用于审计论文中的图表、原始数据、统计结果、代码和可复现性声明。

这个仓库按 Codex skill 的格式打包，但工作流本身并不只适用于 Codex。Claude Code、其他编程 agent，以及通用 AI 助手也可以把 `SKILL.md` 和 `references/` 作为一组任务说明来使用。

这个 skill 重点关注科研产出的技术一致性：图片、图表、表格、原始数据、处理后数据、元数据、统计结果、分析脚本、notebook、代码仓库，以及数据/代码可用性声明。

## 兼容性

这个仓库可以用几种方式使用：

- **Codex / OpenAI agent skills**：把整个文件夹安装为 skill，然后调用 `$academic-fraud-detection`。
- **Claude Code**：在 Claude Code 中打开该仓库。仓库中的 `CLAUDE.md` 会提示 Claude 读取 `SKILL.md` 和相关参考文件。
- **其他 AI agent**：先把 `SKILL.md` 作为主说明文件提供给 agent，再按任务类型加载 `references/` 下的对应文件。
- **人工使用**：阅读 `SKILL.md` 了解流程，并用 `references/reporting-template.md` 组织报告。

## 这个 Skill 可以帮助做什么

- 检查图片、图表、blot、gel、显微图或 chart 是否存在疑似重复使用。
- 检查图片是否存在疑似翻转、旋转、裁剪、拼接、重标注或 panel 错配。
- 对照 caption、表格、原始数据、处理后数据和绘图代码检查图表一致性。
- 复算或初步核查 p 值、置信区间、样本量、百分比、效应量和其他统计结果。
- 检查不可能或内部不一致的数值。
- 检查原始数据、处理后数据、元数据、样本 ID 和数据可用性声明。
- 将论文结果映射到代码、notebook、脚本、workflow 文件和仓库 commit。
- 检查代码是否能够合理复现论文中的表格、图和统计结果。
- 生成聚焦图表、数据、统计和代码的中立技术证据报告。

## 这个 Skill 不做什么

这个 skill 不会给出最终的学术不端裁定。

它也不重点处理抄袭、文本复用、引用异常、作者身份、单位历史、简历声明、发表列表、撤稿状态或机构背景调查。除非用户明确另行要求，否则这些内容不在本 skill 的主要范围内。

它的作用是识别技术风险信号、不一致之处，以及需要进一步解释的问题。关于学术不端的最终判断，应由期刊、机构、基金方或其他有权限的责任主体在掌握原始记录并遵循正当程序后作出。

不建议用这个 skill 直接发布公开指控。更合适的用法是生成清晰、基于证据、措辞中立的技术报告。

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
Use the Academic Fraud Detection Skill in this repository to audit the paper's figures, raw data, statistical results, code, and reproducibility claims.
```

Claude Code 应该读取：

- `CLAUDE.md`：适配说明
- `SKILL.md`：主工作流
- `references/` 中与任务相关的具体检查文件

### 其他 AI Agent

克隆或下载这个仓库，先把 `SKILL.md` 提供给 agent，然后根据任务类型加载对应参考文件：

- `references/figure-image-checks.md`：图片、图表、blot、gel、显微图或视觉数据问题
- `references/data-statistics-checks.md`：原始数据、元数据、数值一致性和统计问题
- `references/code-reproducibility-checks.md`：代码、notebook、仓库、pipeline 和可复现性问题
- `references/reporting-template.md`：详细报告撰写

## 示例 Prompt

```text
Use $academic-fraud-detection to audit this paper, supplements, dataset, and code repository for figure duplication, statistical inconsistencies, data availability issues, and reproducibility blockers. Produce a neutral evidence table with limitations and recommended next checks.
```

```text
使用这个仓库中的 Academic Fraud Detection Skill，检查论文的图片、原始数据、处理后数据和分析代码是否与报告结果一致。不要做公开指控；请报告证据、不确定性、可能的良性解释和下一步核查建议。
```

## 预期输出

这个 skill 倾向于生成简洁的技术初筛报告，通常包括：

- 总体技术完整性风险
- 证据材料清单
- 证据表
- 精确到页面、图号、表号、文件、样本 ID、代码位置或链接的位置
- 直接观察与推断的区分
- 可复现性阻碍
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
    ├── code-reproducibility-checks.md
    ├── data-statistics-checks.md
    ├── figure-image-checks.md
    └── reporting-template.md
```

## 负责任使用

优先使用一手和技术性来源，例如论文 PDF、补充材料、原始数据仓库、处理后数据、元数据、代码仓库、protocol、环境文件、出版社页面和归档记录。

不要把期刊声誉、作者身份、国籍、写作风格或 AI 检测器分数作为证据。社区评论、社交媒体和博客内容可以作为线索，但在独立对照论文材料、数据或代码核实前不应视为证据。

## 许可证

本项目使用 MIT License 发布。详见 `LICENSE`。
