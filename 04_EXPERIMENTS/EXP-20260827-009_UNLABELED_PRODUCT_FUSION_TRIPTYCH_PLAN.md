# EXP-20260827-009 — Unlabeled PRODUCT evidence fusion into standardized triptych

**Status:** PLAN / NOT RUN
**Date:** 2026-08-27
**Surface/model:** Magnific Spaces + Nano Banana Pro through Spaces Image Generator
**Case:** `cases/FASHION_CASE_001/CASE.md`

## Question
Can Nano Banana Pro reconstruct the current trousers SKU into one standardized product triptych when many heterogeneous source images are supplied as unlabeled visual references and the only separate semantic cue is a minimal text block identifying the target object as trousers?

## Hypothesis
A result-first prompt using all incoming images jointly, without per-image role labels or garment-detail explanations, may be sufficient for the model to fuse visible construction, silhouette, fit and detail evidence into one coherent SKU representation.

This is a hypothesis, not an operational rule.

## Fixed inputs
- same complete set of current trousers source images;
- all image inputs supplied without individual role descriptions;
- one Text node identifying the target object only;
- same Image Generator/model/settings for repeated runs where possible.

## Independent variable / test condition
Baseline condition deliberately removes per-image semantic mapping and detailed garment descriptions.

Minimal target text block:
`trousers`

The main prompt references that text block and treats all connected images jointly.

## Controlled output contract
Create exactly one horizontal triptych of the same exact trousers on a pure white background:
- LEFT: exact front view;
- CENTER: 45° three-quarter view;
- RIGHT: true 90° side view;
- garment only, no visible person;
- preserve the worn shape/fit/volume inferred from all source images rather than flattening the garment;
- identical scale, framing and neutral studio presentation across all three views;
- no text, labels, borders or additional objects.

## Runtime prompt candidate
```text
Use all input images together to reconstruct the exact same @PRODUCT_SUBJECT, including its complete visible construction, proportions, details, material character, and the way it actually fits, hangs and carries volume when worn.

Create exactly three photorealistic studio views of this same exact item arranged horizontally on a pure white background:

LEFT — exact front view.
CENTER — 45° three-quarter view.
RIGHT — true 90° side view.

Show the garment alone with no visible person, while preserving its real worn shape, fit, width, length, volume and drape inferred from all input images. Do not flatten, simplify, redesign or substitute the item.

Keep exactly the same garment in all three views. Use identical scale and framing: full item completely visible, centered, with equal margins and the same item size in every view.

Neutral straight camera. Soft even studio lighting. Pure white seamless background.

Exactly three views only. No text, labels, borders or additional elements.
```

## Predefined QC
Evaluate against canonical current PRODUCT truth in `CASE.md`:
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

## Confounders
- exact current Spaces reference cap/order behavior remains not fully characterized;
- some source details may be visually ambiguous or absent;
- generator stochasticity / no documented user seed control;
- hidden platform preprocessing may affect reference resolution.

## Decision rule
Do not promote this baseline from one attractive result. Record the first run as evidence. If it preserves SKU truth surprisingly well, retain as the simplest candidate and repeat. If it fails, add only the minimum disambiguation necessary for the observed failure rather than immediately restoring historical per-reference role maps.
