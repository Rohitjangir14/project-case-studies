# GST batch reconciliation

I worked on validating a 12-month GST reconciliation workflow during my internship. The workflow needs to distinguish the tax return period from individual invoice dates and account for files that overlap, fail to parse, or belong to a different return type.

## What the workflow does

1. Classifies supported PDF, Excel, and JSON files before parsing invoice rows.
2. Normalizes return periods and reports missing, duplicate, or out-of-year periods.
3. Detects exact duplicate records while preserving source-file lineage and surfaces conflicting records for review.
4. Keeps parse failures and excluded document types visible so an incomplete batch cannot look complete.

The test suite covers mixed-format batches, malformed files, wrapped PDF rows, and cross-format duplicates. The engineering trade-off is between producing a result quickly and preserving enough evidence to explain every row. Period coverage and source provenance make reconciliation results auditable.

This case study summarizes my internship contribution. The shared code and tax records are kept in their authorized work environment.
