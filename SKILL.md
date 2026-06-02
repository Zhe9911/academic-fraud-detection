---
name: academic-fraud-detection
description: Detect, triage, and document academic integrity risks in manuscripts, published papers, preprints, theses, datasets, figures/images, statistical results, references, CVs, grant materials, peer-review records, or publication histories. Use when asked to check for academic fraud, research misconduct, fabricated or falsified data, plagiarism, paper-mill patterns, image manipulation, citation/reference anomalies, authorship or affiliation concerns, impossible statistics, duplicated work, or to prepare a neutral evidence report for journals, institutions, collaborators, or reviewers.
---

# Academic Fraud Detection

## Operating Standard

Treat every assessment as risk triage, not a final misconduct finding. Use neutral language: "indicator", "inconsistency", "requires explanation", "not established", and "cannot verify from available evidence". Do not accuse a person of fraud unless the user provides an official finding; instead describe the evidence and plausible benign alternatives.

Preserve evidence quality. Record source URLs, file names, page/figure/table numbers, timestamps, exact queried terms, and tool outputs. Distinguish direct observations from inference.

If the user provides too little material, do a bounded triage from available evidence and state what is missing. Do not ask for clarification unless the missing input would change the task type or create a legal/reputational risk.

## Workflow

1. Define the scope: target artifact, claim under review, suspected issue type, user's purpose, and acceptable output format.
2. Build an evidence inventory: list documents, figures, datasets, metadata, code, protocols, supplements, retractions, corrections, expressions of concern, and prior related papers. Mark each item as provided, found live, inaccessible, or needed.
3. Preserve traceability: keep artifact names, versions, access dates, DOI/URL/accession IDs, and page/figure/table coordinates for every observation.
4. Select checks:
   - Figures/images: read `references/figure-image-checks.md`.
   - Data/statistics: read `references/data-statistics-checks.md`.
   - Text/references/publication record: read `references/text-record-checks.md`.
   - Reporting/escalation: read `references/reporting-template.md`.
5. Run only checks supportable by the available artifacts. For current publication status, retractions, journal pages, Crossref, PubMed, ORCID, institutional pages, trial registries, repository records, or other live records, browse or query authoritative sources.
6. Rank findings by evidentiary strength:
   - High: directly observable duplication/manipulation, impossible values, contradictory metadata, verified retraction/correction, or reproducible analysis inconsistency.
   - Medium: strong pattern requiring explanation but with plausible benign causes.
   - Low: weak anomaly, missing information, or pattern that needs more source material.
7. Prepare output with a concise summary, evidence table, limitations, recommended next checks, and any benign explanations that should be ruled out.

## Intake Checklist

For papers or preprints, collect DOI/URL, version date, PDF, supplements, data/code links, figures under concern, and related papers.

For datasets or statistics, collect raw data, processed data, scripts/notebooks, protocol/preregistration, reported summary statistics, and table/figure locations.

For CVs, grants, or publication records, collect the claim list, official pages, ORCID, publisher records, funding records, archived pages, and date range.

For user-provided allegations, extract the concrete checkable claims and ignore unsupported conclusions until evidence is reviewed.

## Guardrails

Do not rely on vibes, venue reputation alone, author identity, nationality, institution, writing style, or AI-detector scores as misconduct evidence.

Do not overstate plagiarism without comparing sources, licenses, quotation, citation context, and disciplinary norms.

Do not infer data fabrication from statistical unusualness alone. State when a result is merely improbable under stated assumptions.

When the user asks for an accusation, complaint, or public post, convert it into a neutral evidence memo unless they explicitly need a formal complaint. Formal complaints must identify evidence, affected work, and requested investigation without defamatory claims beyond the evidence.

Never publish or amplify private personal data, non-public allegations, reviewer identities, or confidential peer-review material unless the user has a legitimate purpose and the output is limited to an appropriate recipient.

## Useful Source Hierarchy

Prefer primary and authoritative sources: article PDFs, supplements, raw data repositories, protocols, journal notices, publisher pages, PubMed/Crossref records, Retraction Watch entries, institutional statements, ORCID, funding databases, registered reports, trial registries, and archived versions.

Use blogs, social media, PubPeer, and community comments as leads. Verify independently before treating them as evidence.

## Outputs

For quick triage, return:

- Overall risk: low, medium, high, or inconclusive.
- Top findings with artifact locations.
- Evidence status: provided, independently verified, inferred, or missing.
- What would confirm or refute each finding.
- Recommended next steps.

For detailed reviews, use the structure in `references/reporting-template.md`.
