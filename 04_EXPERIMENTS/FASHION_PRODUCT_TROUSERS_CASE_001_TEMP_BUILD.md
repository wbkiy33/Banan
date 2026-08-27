# FASHION_PRODUCT — trousers case 001 — HISTORICAL TEMP BUILD

**Original date:** 2026-08-26  
**Status:** DEPRECATED / HISTORICAL PREPARATION PROVENANCE  
**Current PRODUCT truth:** `cases/FASHION_CASE_001/CASE.md`  
**Current preparation contract:** `06_PATTERNS/active/PERSISTENT_AUTHORITY_ARTIFACT_PREPARATION.md`

## Historical scope
This file previously contained the long case-specific build contract that:
- assigned four explicit source roles;
- required a product-only FRONT / SIDE / REAR ghost-mannequin triptych;
- serialized detailed SKU truth and a large negative list into the build prompt.

That implementation was useful provenance but is **not current PRODUCT architecture**.

## Current replacement
Current reusable policy is controlled by:
- `DEC-20260827-014` — minimum-sufficient physical split + one `PRODUCT_SPEC` text interface;
- `06_PATTERNS/active/PERSISTENT_AUTHORITY_ARTIFACT_PREPARATION.md`.

Current case execution uses:

`ALL RELEVANT PRODUCT VISUAL EVIDENCE + PRODUCT_SPEC -> ONE NARROW PRODUCT_BUILD TASK -> FIXED OUTPUT CONTRACT`

For current same-PRODUCT build tests:
- visual inputs are treated jointly by default;
- per-image role mapping is added only when ambiguity/conflict/evidence requires it;
- current standardized triptych is a test artifact format, not a universal persistent PRODUCT requirement;
- current test views are FRONT / 3Q / SIDE, but that view set is not promoted;
- PRODUCT_SPEC owns product truth; PRODUCT_BUILD owns output packaging.

Current next experiment:
- `04_EXPERIMENTS/EXP-20260827-010_PRODUCT_SPEC_COMPLEMENT_TEST.md`.

The complete prior TEMP build, including its old source-role map and prompt, remains recoverable through Git history and must not be reconstructed as current by filename.
