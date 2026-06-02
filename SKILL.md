---
name: academic-fraud-detection
description: Audit research papers for figure, raw data, statistical, code, and reproducibility integrity issues. Use when asked to inspect manuscripts, preprints, published papers, supplements, figures/images, charts, tables, raw or processed datasets, metadata, analysis scripts, notebooks, repositories, statistical results, or data availability claims for image manipulation, duplicated panels, mismatched labels, impossible values, non-reproducible results, code/data inconsistencies, or evidence reports focused on paper figures, data, and code.
---

# Academic Fraud Detection

## Scope

Focus on the technical integrity of paper outputs: figures, charts, tables, raw data, processed data, metadata, statistical results, code, notebooks, repositories, and reproducibility claims.

Do not perform broad background investigations. Do not check plagiarism, text reuse, citation networks, author identity, affiliation history, CV claims, publication lists, retraction status, or institutional reputation unless the user explicitly asks for those outside this skill.

Use live sources only to obtain or verify the artifacts needed for the data audit: paper PDF, supplements, dataset accession, code repository, protocol, version date, and related data files.

## Operating Standard

Treat every assessment as risk triage, not a final misconduct finding. Use neutral language: "indicator", "inconsistency", "requires explanation", "not established", and "cannot verify from available evidence".

Preserve evidence quality. Record source URLs, file names, page/figure/table numbers, panel labels, sample IDs, accession IDs, commit hashes, timestamps, exact queried terms, and tool outputs. Distinguish direct observations from inference.

If the user provides too little material, do a bounded triage from available evidence and state what is missing. Do not ask for clarification unless the missing input would change the task type or create a legal/reputational risk.

## Workflow

1. Define the audit target: paper/version, figures/tables under concern, dataset, code repository, statistical result, and expected output format.
2. Build an evidence inventory: PDF, supplements, original/uncropped figures, raw data, processed data, metadata, protocols, scripts, notebooks, environment files, repository commits, and result tables. Mark each item as provided, found live, inaccessible, or needed.
3. Preserve traceability: keep artifact names, versions, access dates, DOI/URL/accession IDs, commit hashes, and page/figure/table coordinates for every observation.
4. Select checks:
   - Figures/images/charts: read `references/figure-image-checks.md`.
   - Data/statistics: read `references/data-statistics-checks.md`.
   - Code/reproducibility: read `references/code-reproducibility-checks.md`.
   - Reporting: read `references/reporting-template.md`.
5. Run only checks supportable by the available artifacts. Prefer reproducible comparisons, recalculations, and file-to-result reconciliation over impressionistic claims.
6. Rank findings by evidentiary strength:
   - High: directly observable duplication/manipulation, impossible values, contradictory metadata, or reproducible analysis inconsistency.
   - Medium: strong technical pattern requiring explanation but with plausible benign causes.
   - Low: weak anomaly, missing information, or pattern that needs original files or reruns.
7. Prepare output with a concise summary, evidence inventory, evidence table, limitations, benign alternatives, and recommended next checks.

## Intake Checklist

For papers or preprints, collect DOI/URL, version date, PDF, supplements, figures under concern, data/code links, protocols, and methods sections relevant to the checked results.

For figures and charts, collect source panels if available, captions, axis labels, legends, scale bars, sample/group labels, plotting code, and the table or data file used to generate each visual.

For datasets and statistics, collect raw data, processed data, metadata, sample IDs, reported sample sizes, statistical methods, summary statistics, and table/figure locations.

For code and reproducibility, collect scripts, notebooks, package/environment files, containers, workflow files, input/output paths, seeds, commit hashes, and instructions from the repository.

For user-provided allegations, extract concrete checkable claims about figures, data, statistics, or code. Ignore unsupported conclusions until evidence is reviewed.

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
