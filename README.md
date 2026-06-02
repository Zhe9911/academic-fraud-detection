# Academic Fraud Detection Skill

Codex skill for triaging and documenting academic integrity risks in research artifacts.

## What It Does

This skill helps an agent assess manuscripts, published papers, preprints, theses, datasets, figures, statistical results, references, CVs, grants, peer-review records, and publication histories for academic fraud indicators.

It is designed for:

- image or figure duplication and manipulation checks
- fabricated or falsified data risk triage
- impossible or inconsistent statistics
- plagiarism and text reuse assessment
- reference and citation anomaly checks
- paper-mill pattern screening
- authorship, affiliation, CV, and publication-record verification
- neutral evidence reports for journals, institutions, collaborators, or reviewers

## Important Limitation

This skill performs risk triage and evidence organization. It does not make final misconduct determinations. Findings should be phrased as indicators, inconsistencies, or issues requiring explanation unless an official finding already exists.

## Installation

Copy this folder into your Codex skills directory.

```text
~/.codex/skills/academic-fraud-detection
```

On Windows, the path is typically:

```text
C:\Users\<you>\.codex\skills\academic-fraud-detection
```

Then invoke it with:

```text
$academic-fraud-detection
```

## Contents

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

## Example Prompt

```text
Use $academic-fraud-detection to assess this paper and its supplementary data for image duplication, impossible statistics, and citation anomalies. Produce a neutral evidence table with limitations and recommended next checks.
```

## Output Style

The skill favors concise triage reports with:

- overall risk level
- evidence table
- artifact locations
- benign alternatives
- limitations
- recommended next checks

## Responsible Use

Use authoritative sources where possible: article PDFs, publisher pages, raw data repositories, journal notices, PubMed, Crossref, ORCID, Retraction Watch, trial registries, grant databases, and institutional statements.

Avoid accusations based on reputation, identity, writing style, venue alone, or AI-detector scores. Convert public accusations into neutral evidence memos.

## License

No license is declared yet. Add a license before encouraging third-party reuse.
