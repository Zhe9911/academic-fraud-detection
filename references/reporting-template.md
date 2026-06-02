# Reporting Template

Use this structure for detailed figure, data, statistics, code, and reproducibility integrity reports.

## Executive Summary

- Target: artifact, version/date, DOI/URL/file name.
- Scope: what was checked and what was not checked.
- Overall technical integrity risk: low, medium, high, or inconclusive.
- Main findings: 3-5 concise bullets.
- Recommended next step: request original images, request raw data, rerun code, recompute analysis, clarify metadata, or no action.

## Evidence Inventory

| Artifact | Source | Status | Notes |
| --- | --- | --- | --- |
| PDF / figure / raw data / processed data / metadata / code | DOI, URL, file name, accession, commit, or archive | Provided / verified / inaccessible / needed | Version, access date, checksum, or limitation |

## Evidence Table

| ID | Finding | Location | Evidence | Strength | Benign alternatives | Next check |
| --- | --- | --- | --- | --- | --- | --- |
| F1 | Describe the anomaly neutrally | Figure/Table/File/Sample/Code/URL | Direct observation, computed result, or rerun output | High/Medium/Low | Plausible non-misconduct explanations | What would confirm/refute |

## Detailed Findings

For each finding:

1. State the observation.
2. Cite the exact location.
3. Explain why it matters.
4. Separate direct evidence from inference.
5. List plausible benign explanations.
6. State what additional material would resolve it.

## Methods Used

Document searches, tools, formulas, thresholds, commands, software versions, source databases, dates accessed, and any transformations applied to files, images, or code.

## Confidence Rubric

- High: directly observable or reproducible from primary artifacts, with low dependence on assumptions.
- Medium: strong anomaly or pattern, but confirmation requires originals, raw data, metadata, or code reruns.
- Low: weak signal, limited source material, indirect evidence, or substantial benign alternatives.
- Inconclusive: evidence is insufficient, inaccessible, or contradictory.

## Limitations

State missing artifacts, inaccessible raw data, unavailable original images, compressed images, missing metadata, unavailable code dependencies, failed environments, unavailable versions, and uncertainty.

## Neutral Escalation Draft

When the user asks for a journal or repository maintainer message, draft a concise note:

- Identify the article and version.
- Say that you observed specific figure, data, statistical, or code inconsistencies.
- Include an evidence table or attachments.
- Ask whether the responsible party can evaluate with original images, raw data, metadata, or executable code.
- Avoid claims about intent, character, or guilt.
