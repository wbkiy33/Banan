# Nano Banana Pro product reference presentation — historical evidence map

**Date:** 2026-08-26  
**Status:** HISTORICAL RESEARCH / PROVENANCE; physical-role conclusion superseded  
**Scope:** Magnific Spaces + Nano Banana Pro + apparel high-fidelity

## Why this file is no longer current
The original research correctly collected evidence that:
- Nano Banana Pro accepts multiple image inputs;
- product/person images can be supplied separately;
- alternate views/details can expose nonredundant garment truth;
- small details benefit from adequate visual resolution;
- exact Magnific Spaces reference limits/order remain surface-specific.

However, it then promoted a stronger working hypothesis: **prefer separate references with explicit textual role assignment**. That is too broad for the current Banan architecture.

Current evidence now includes a same-PRODUCT preparation run where many heterogeneous **unlabeled** images were processed jointly with a minimal semantic cue and produced a broadly usable result. Therefore per-image role mapping is not a default requirement for images that share one PRODUCT authority.

## Current replacement
Use:
- `03_RESEARCH/PRODUCT_MINIMUM_REPRESENTATION_AND_SPEC_INTERFACE_20260827.md`;
- `00_SYSTEM/DECISIONS/DEC-20260827-014.md`;
- `06_PATTERNS/active/PERSISTENT_AUTHORITY_ARTIFACT_PREPARATION.md`;
- current `cases/FASHION_CASE_001/CASE.md`.

Current rule for candidate design:
1. determine semantic authority and required information coverage;
2. for multiple images of the same PRODUCT, start with joint visual evidence without per-image roles when there is no demonstrated conflict;
3. introduce explicit per-image role/local precedence only for different authorities, genuine ambiguity/conflict, or measured quality/control benefit;
4. add views/detail-scale inputs only for nonredundant information need;
5. do not infer a fixed reference count, view set, contact-sheet preference or one-role-one-image topology.

## Historical value retained
The original document remains useful provenance for external evidence on:
- multi-image model capability;
- separate garment/person composition;
- information value of alternate views and detail crops;
- contact-sheet vs separate-image questions;
- finite visual resolution and small-detail observability.

Its original full text remains available in Git history. Do not use its final `separate references + explicit roles` recommendation as current execution guidance.