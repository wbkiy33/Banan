# EXP-20260827-009 — Unlabeled PRODUCT evidence fusion into standardized triptych

**Status:** RUN 1 OBSERVED / QUALITATIVE; NOT FORMALLY SCORED  
**Date:** 2026-08-27  
**Surface/model:** Magnific Spaces + Nano Banana Pro through Spaces Image Generator  
**Case:** `cases/FASHION_CASE_001/CASE.md`

## Question
Can Nano Banana Pro reconstruct the current trousers SKU into one standardized product triptych when many heterogeneous source images are supplied as unlabeled visual references and the only separate semantic cue is a minimal text block identifying the target object as trousers?

## Hypothesis
A result-first prompt using all incoming images jointly, without per-image role labels or garment-detail explanations, may be sufficient for the model to fuse visible construction, silhouette, fit and detail evidence into one coherent SKU representation.

This is a hypothesis, not an operational rule.

## Run 1 condition
- same current trousers source-image set used jointly;
- image inputs supplied without individual role descriptions;
- one minimal text cue identifying the target object;
- standardized white-background three-view output contract;
- no detailed garment truth serialized into the build prompt.

The baseline text/prompt wording used for the first run was the then-current English candidate. Language was **not** an experimental variable and no language-quality conclusion may be drawn from this run.

## Controlled output contract used
Create exactly one horizontal triptych of the same exact trousers on a pure white background:
- LEFT: exact front view;
- CENTER: 45° three-quarter view;
- RIGHT: true 90° side view;
- garment only, no visible person;
- preserve worn shape/fit/volume inferred from all source images rather than flattening the garment;
- identical scale, framing and neutral studio presentation across all three views;
- no text, labels, borders or additional objects.

## Run 1 observation
The user evaluated the result as **overall not bad** and good enough to continue testing the simple collective-evidence approach before introducing per-reference role maps.

Durable observation:
- `02_EMPIRICAL/OBS-20260827-015_UNLABELED_PRODUCT_FUSION_FIRST_RUN.md`.

No formal invariant-by-invariant score, repeated run family or complete exact settings capture was recorded; therefore this is not an `EXPERIMENT_RESULT` proving the hypothesis.

## Predefined QC still applicable
Evaluate future repetitions against canonical current PRODUCT truth in `CASE.md`:
1. same SKU across all three panels;
2. extreme very-wide leg volume preserved;
3. waistband construction preserved;
4. exactly two side-entry/slightly angled pockets where visible/derivable;
5. no invented back pockets;
6. no drawstring/cord/eyelets/grommets/tips;
7. separate plain lower cuff/band preserved;
8. no redesign into stereotypical gathered elastic jogger casing;
9. main leg remains much wider than cuff and retains supported overhang/blousing behavior;
10. no person/background/styling contamination;
11. triptych geometry/framing contract followed.

## Failure categories
- source-fusion failure;
- SKU redesign;
- fit/volume collapse;
- cuff redesign;
- pocket hallucination/omission;
- invented drawstring/hardware;
- cross-panel inconsistency;
- output-contract failure;
- material-character loss.

## Confounders / exact-surface unknowns
- exact current Spaces reference cap/order behavior remains not fully characterized;
- some source details may be visually ambiguous or absent;
- generator stochasticity;
- generic Magnific Spaces Image Generator documentation lists Seed as **model-dependent**; exact Seed availability for Nano Banana Pro in the user's current inspector remains `UNKNOWN` until observed;
- hidden platform preprocessing may affect reference resolution.

## Decision after Run 1
Do not add per-image role descriptions merely because the inputs are heterogeneous. The current evidence supports one smaller next intervention:

- keep all visual inputs collective/unlabeled;
- consolidate the text-side PRODUCT identity + verified corrective facts into one `PRODUCT_SPEC`;
- keep the same narrow PRODUCT_BUILD/output contract;
- compare minimal vs enriched `PRODUCT_SPEC` under matched conditions.

Next plan:
- `04_EXPERIMENTS/EXP-20260827-010_PRODUCT_SPEC_COMPLEMENT_TEST.md`.

The triptych itself remains a test representation, not an accepted universal PRODUCT format.
