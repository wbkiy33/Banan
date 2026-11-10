# OBS-20261110-020 — Hermes production: partial image acceptance is not series validation

**Date of audit:** 2026-11-10
**Status:** USER-REPORTED PRODUCT ACCEPTANCE, primary local notes inspected; NOT a controlled experiment.
**Model boundary:** reported Google Nano Banana 2.1 product runs, **not** a verified Nano Banana Pro comparison. No new generation was executed for this record.

## Primary evidence (stays in product projects)
1. Local product run: `E:/01_Workspaces/!Товары/AdiLine/img/ai/runs/covers_first_20261107_v001/USER_FEEDBACK.md` and corresponding `PREPARED.json`. User positively evaluated **one selected cover** and requested a distinct follow-up. The positive feedback does not validate the whole cover series, garment microdetails, or repeatability.
2. Local product runs: `E:/01_Workspaces/Костюм оверсайз/img/ai/runs/black_front_material_20261103_v001/USER_FEEDBACK.md` and `.../black_material_remaining_views_20261103_v001/USER_FEEDBACK.md`. User accepted **two frontal item views for use**; both rear views were not accepted. The precise rear-view failure mechanism is UNKNOWN. Earlier front view had observed fold/background changes.

## Bounded cross-product learning candidate
- Track acceptance at **individual output/view** granularity. One approved image does not approve a batch, every SKU detail, or a repeated method.
- Retain usable accepted outputs while targeting only rejected views/regions; do not regenerate approved material merely for procedural symmetry.
- Keep the original prompt, physical references, graph/model settings, output IDs and acceptance decision in the **product run**. Banan retains this scope-limited observation and pointers, not SKU data or images.
- A user's positive aesthetic judgment establishes acceptance for the stated purpose, not causal evidence that one prompt phrase, reference topology or model is superior.

**Applicability:** cross-project QC/handoff procedure candidate, not evidence that Nano Banana Pro reliably reproduces materials or that the illustrated product methods transfer to other SKUs.

**Promotion:** no new universal `OPERATIONAL_RULE` promoted by this single audit.
