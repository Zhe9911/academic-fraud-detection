# Data and Statistics Checks

Use these checks for raw datasets, tables, supplements, code, reported p-values, regression outputs, trial data, survey data, omics data, and numerical claims.

## Evidence to Collect

- Raw data, processed data, code, notebook, software versions, preregistration or protocol, inclusion/exclusion criteria, and analysis plan.
- Reported sample sizes, degrees of freedom, test statistics, p-values, confidence intervals, effect sizes, correction methods, and missing-data rules.
- Repository metadata, commit history, file timestamps, accession IDs, and checksums when available.

## Checks

1. Recompute reported statistics when raw or sufficient summary data is available.
2. Check arithmetic consistency: totals, percentages, means, standard deviations, standard errors, confidence intervals, degrees of freedom, and p-values.
3. Check impossible or internally inconsistent values: negative counts where impossible, percentages outside 0-100, incompatible denominators, duplicated IDs, impossible dates, or impossible biological/physical ranges.
4. Check distribution anomalies: excessive rounding, repeated decimals, heaping, digit-pattern anomalies, duplicated rows, implausible uniformity, or identical noise across groups.
5. Check randomization and group assignment: baseline imbalance, duplicate subject IDs, impossible treatment sequences, post-hoc exclusions, or allocation inconsistent with protocol.
6. Check biological/technical consistency: batch effects, barcode/sample swaps, contamination signatures, impossible taxa/gene IDs, implausible read counts, or duplicated sample profiles.
7. Check data availability claims: stated repository accession exists, files match the paper, metadata maps to tables, and sample counts reconcile across sources.

## Reproducibility Protocol

When recalculating results, report the exact inputs, formula or code, software/library versions, rounding rules, and tolerance. If raw data is unavailable, say whether the check used summary statistics only.

For repository data, verify that accession IDs resolve, files are downloadable, file names match the paper, sample IDs reconcile with metadata, and row/column counts match reported n. If repository records changed over time, note the accessed version or commit.

For code, check whether scripts can plausibly produce the reported tables and figures. Missing dependencies, hard-coded values, post-hoc exclusions, or undocumented preprocessing are reproducibility concerns, not automatic fraud findings.

## Statistical Caution

Unusual statistics are leads, not proof. State assumptions behind any probability claim, and avoid presenting Benford tests, GRIM/GRIMMER, p-curve, or digit tests as conclusive without context.

## Reporting Language

Use "the reported t statistic does not reproduce from the reported means, SDs, and n" rather than "fabricated". Include the formula, inputs, recomputed value, and tolerance when possible.
