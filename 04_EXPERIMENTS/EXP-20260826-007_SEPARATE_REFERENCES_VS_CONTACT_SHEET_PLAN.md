# EXP-20260826-007 — Separate product references vs contact sheet

**Date planned:** 2026-08-26  
**Status:** DEFERRED HISTORICAL PLAN / NOT CURRENT PRODUCT TEST  
**Surface:** Magnific Spaces + Nano Banana Pro

## Historical question
When the same garment evidence can be packaged as separate images or one composite/contact sheet, which representation preserves SKU truth better?

The question remains valid if reference-slot pressure or information-scale packaging later makes it material.

## Why the original plan is not current
The original design assumed:
- separate references would be paired with explicit per-image semantic roles;
- a separate Product Truth Manifest would be current experiment truth;
- MASTER/model/location inputs were part of the prerequisite topology.

Those assumptions predate `DEC-20260827-014` and the current PRODUCT preparation sequence.

## Current boundary
Current PRODUCT work first tests:
`ALL PRODUCT VISUAL EVIDENCE + one PRODUCT_SPEC -> one narrow PRODUCT_BUILD -> fixed output contract`.

For multiple images of the same PRODUCT, individual roles are not added unless a concrete ambiguity/conflict or measured benefit requires them.

If separate-images vs contact-sheet is resumed later:
1. take mutable SKU truth only from current `CASE.md`;
2. keep `PRODUCT_SPEC`, PRODUCT_BUILD and output contract fixed;
3. package the same underlying visual evidence in the compared physical forms as closely as practical;
4. do not simultaneously add per-image role text unless role text is a separate factorial variable;
5. compare SKU fidelity and detail observability, not aesthetic preference;
6. treat the result as representation-specific, not a universal rule.

Current replacement research:
- `03_RESEARCH/PRODUCT_MINIMUM_REPRESENTATION_AND_SPEC_INTERFACE_20260827.md`.

Current next experiment:
- `04_EXPERIMENTS/EXP-20260827-010_PRODUCT_SPEC_COMPLEMENT_TEST.md`.