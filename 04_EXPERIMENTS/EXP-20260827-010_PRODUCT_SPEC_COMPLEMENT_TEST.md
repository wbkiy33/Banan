# EXP-20260827-010 — PRODUCT_SPEC complement test

**Status:** DEFERRED / OPTIONAL EVIDENCE WORK  
**Date:** 2026-08-27  
**Surface/model:** Magnific Spaces + Nano Banana Pro through Spaces Image Generator  
**Case:** `cases/FASHION_CASE_001/CASE.md`

## Why deferred
The current PRODUCT preparation interface and current trousers `FASHION_PRODUCT` were explicitly accepted for production under `DEC-20260827-015`.

Therefore this experiment is **not a prerequisite** for current PRODUCT acceptance or for moving to the next task.

It remains useful later if we want to measure the marginal value of enriched textual SKU truth versus a category-only `PRODUCT_SPEC`.

## Question
Does adding verified product-specific semantic truth through one combined `PRODUCT_SPEC` improve SKU fidelity over a category-only spec while keeping the same visual evidence and PRODUCT_BUILD contract?

## Architecture under test

`ALL PRODUCT VISUAL INPUTS + PRODUCT_SPEC -> PRODUCT_BUILD -> FASHION_PRODUCT`

No permanent `PRODUCT_TARGET + PRODUCT_CLARIFICATIONS` split.

## Fixed variables if resumed
- same complete product visual reference set;
- same Image Generator / Nano Banana Pro selection;
- same exposed settings/resolution/aspect ratio/output count;
- same reference connection/order where controllable;
- same PRODUCT_BUILD;
- same prompt language;
- same output contract;
- same PRODUCT-first QC;
- freeze Seed only if exposed for the selected model.

## Condition A — minimal PRODUCT_SPEC
```text
брюки
```

## Condition B — enriched PRODUCT_SPEC
Use the current verified SKU truth from `cases/FASHION_CASE_001/CASE.md` at experiment time. Do not create a parallel mutable truth manifest.

## Interpretation if resumed
- enriched spec improves ambiguous/missing SKU features without harming visual truth -> keep those textual facts;
- minimal performs equally -> prefer the smaller spec for that task;
- enriched spec creates rigidity/conflict -> reduce to high-value disambiguation only;
- both fail the same visual-information gap -> improve visual coverage rather than expanding text indefinitely.

No result from this experiment would change the already accepted project requirement that PRODUCT visual artifacts use triptych packaging unless a separate architecture decision explicitly revises it.
