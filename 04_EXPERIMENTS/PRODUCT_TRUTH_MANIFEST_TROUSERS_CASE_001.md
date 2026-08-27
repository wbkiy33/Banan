# PRODUCT TRUTH MANIFEST — TROUSERS CASE 001 — HISTORICAL SNAPSHOT

**Original date:** 2026-08-26  
**Status:** DEPRECATED / HISTORICAL CASE-TRUTH SNAPSHOT — DO NOT USE AS CURRENT TRUTH  
**Current owner:** `cases/FASHION_CASE_001/CASE.md`

## Why this file is deprecated
This file was created before Banan adopted the single-owner hot-state discipline. It duplicated mutable PRODUCT truth outside the case and later became contradictory.

In particular, the historical content stated that the trousers had an internal drawstring. That statement is **invalid for current work**.

Current canonical case truth explicitly states:
- no drawstring/cord;
- no eyelets/grommets/tips.

Do not copy the old drawstring statement or any other stale item from this historical snapshot into current prompts, QC or PRODUCT specifications.

## Current rule
For `FASHION_CASE_001`:
- read current PRODUCT/SKU truth only from `cases/FASHION_CASE_001/CASE.md`;
- for a controlled test, freeze the relevant CASE truth at the test/commit point inside the experiment record;
- do not maintain a parallel mutable PRODUCT manifest.

Generic QC methodology remains in:
- `04_EXPERIMENTS/PRODUCT_FIRST_APPAREL_QC_V0_1.md`.

The complete original content remains recoverable through Git history for provenance/audit.
