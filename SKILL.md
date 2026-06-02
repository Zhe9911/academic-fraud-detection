---
name: academic-fraud-detection
description: Audit research papers for figure, data, statistics, code, and reproducibility integrity issues. Use when asked to inspect manuscripts, preprints, papers, supplements, figures/images, charts, tables, raw or processed datasets, metadata, scripts, notebooks, repositories, statistical results, or data availability claims for duplicated panels, image manipulation, mismatched labels, impossible values, code/data inconsistencies, non-reproducible outputs, or technical evidence reports.
---

# Academic Fraud Detection

## Scope

Focus on technical integrity: figures, charts, tables, raw data, processed data, metadata, statistical results, code, notebooks, repositories, and reproducibility claims.

Do not perform broad background investigations. Do not check plagiarism, text reuse, citation networks, author identity, affiliation history, CV claims, publication lists, retraction status, or institutional reputation unless the user explicitly asks for those outside this skill.

Use live sources only to obtain audit artifacts: paper PDF, supplements, dataset accession, code repository, protocol, version date, and related data files.

## Operating Standard

Treat every assessment as risk triage, not a final misconduct finding. Use neutral language: "indicator", "inconsistency", "requires explanation", "not established", and "cannot verify from available evidence".

Preserve evidence quality. Record source URLs, file names, page/figure/table numbers, panel labels, sample IDs, accession IDs, commit hashes, timestamps, exact queried terms, and tool outputs. Distinguish direct observations from inference.

If the user provides too little material, do a bounded triage from available evidence and state what is missing. Do not ask for clarification unless the missing input would change the task type or create a legal/reputational risk.

## Workflow

1. Define the audit target: paper/version, figure/table/result/data/code under concern, and expected output.
2. Build an evidence inventory: PDF, supplements, original figures, raw data, processed data, metadata, protocols, scripts, notebooks, environment files, commits, and result tables. Mark each as provided, found live, inaccessible, or needed.
3. Preserve traceability: record artifact names, versions, access dates, DOI/URL/accession IDs, commit hashes, and page/figure/table/file coordinates.
4. Load only relevant checks:
   - Figures/images/charts: read `references/figure-image-checks.md`.
   - Data/statistics: read `references/data-statistics-checks.md`.
   - Code/reproducibility: read `references/code-reproducibility-checks.md`.
   - Reporting: read `references/reporting-template.md`.
5. Run only checks supportable by available artifacts. Prefer comparisons, recalculations, and file-to-result reconciliation over impressionistic claims.
6. Rank findings by evidentiary strength:
   - High: directly observable duplication/manipulation, impossible values, contradictory metadata, or reproducible analysis inconsistency.
   - Medium: strong technical pattern requiring explanation but with plausible benign causes.
   - Low: weak anomaly, missing information, or pattern that needs original files or reruns.
7. Return a concise summary, evidence inventory, evidence table, limitations, benign alternatives, and next checks.

## Intake Checklist

- Paper: DOI/URL, version, PDF, supplements, relevant methods, data/code links.
- Figures/charts: source panels, captions, labels, legends, scale bars, plotting code, source tables/data.
- Data/statistics: raw data, processed data, metadata, sample IDs, n, methods, summary statistics.
- Code/reproducibility: scripts, notebooks, environments, containers, workflow files, input/output paths, seeds, commits, run instructions.
- Allegations: extract only concrete checkable claims about figures, data, statistics, or code.

## Guardrails

Do not rely on venue reputation, author identity, nationality, institution, writing style, or AI-detector scores as evidence.

Do not infer data fabrication from statistical unusualness alone. State when a result is merely improbable under stated assumptions.

Do not report "non-reproducible" when the issue is only missing dependencies, incomplete instructions, unavailable raw data, or environment mismatch. Name the exact blocker.

When the user asks for an accusation, complaint, or public post, convert it into a neutral technical evidence memo unless they explicitly need a formal complaint. Formal complaints must identify evidence, affected work, and requested investigation without claims about intent or guilt.

Never publish or amplify private personal data, non-public allegations, reviewer identities, or confidential peer-review material unless the user has a legitimate purpose and the output is limited to an appropriate recipient.

## Outputs

For quick triage, return:

- Overall technical integrity risk: low, medium, high, or inconclusive.
- Evidence inventory: provided, independently verified, inferred, inaccessible, or missing.
- Top findings with exact artifact locations.
- What would confirm or refute each finding.
- Recommended next checks.

For detailed reviews, use the structure in `references/reporting-template.md`.
