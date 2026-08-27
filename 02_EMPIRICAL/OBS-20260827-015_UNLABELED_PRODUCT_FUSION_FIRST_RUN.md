# OBS-20260827-015 — First unlabeled PRODUCT fusion run

**Date:** 2026-08-27  
**Type:** USER_OBSERVATION  
**Status:** QUALITATIVE / PARTIAL; not a controlled experiment result  
**Surface/model:** Magnific Spaces + Nano Banana Pro through Spaces Image Generator  
**Case:** `cases/FASHION_CASE_001/CASE.md`

## Observed run
The user executed the current simplest PRODUCT-preparation candidate:
- many heterogeneous product-related images supplied together as visual evidence;
- no per-image labels/role descriptions for waistband, pocket, cuff, silhouette, etc.;
- one minimal text cue identifying the target item as trousers;
- one result-first generation task producing a standardized white-background three-view product triptych.

The user assessed the result as **overall not bad** and sufficient to justify continuing the minimal collective-evidence direction rather than immediately restoring historical per-reference role maps.

## What this observation supports
- Nano Banana Pro in the current production stack can, at least in one run, obtain a broadly useful PRODUCT artifact from heterogeneous unlabeled same-product evidence.
- Per-image role serialization is therefore **not yet demonstrated necessary** for this preparation task.
- The next useful test is to preserve the same collective visual-evidence strategy and add product-specific textual truth only where the baseline was incomplete/ambiguous.

## What this observation does NOT establish
It does not prove:
- that the output passed full SKU invariant QC;
- that unlabeled references are universally better or sufficient;
- that the triptych is the final or optimal PRODUCT representation;
- an optimal reference count/order;
- that one specific prompt language is superior;
- a causal explanation for the quality obtained;
- that every source image was used equally or correctly by the model.

No formal invariant-by-invariant scoring, matched repeat set or complete generator-settings capture was recorded for this qualitative run.

## Architecture implication under current review
The next text-control candidate should be **one combined `PRODUCT_SPEC`**, not permanent `PRODUCT_TARGET + PRODUCT_CLARIFICATIONS` blocks, because both textual functions belong to the same PRODUCT authority unless their independent separation is itself being tested.

Related:
- `04_EXPERIMENTS/EXP-20260827-009_UNLABELED_PRODUCT_FUSION_TRIPTYCH_PLAN.md`
- `04_EXPERIMENTS/EXP-20260827-010_PRODUCT_SPEC_COMPLEMENT_TEST.md`
- `00_SYSTEM/DECISIONS/DEC-20260827-014.md`
