# PROJECT_CARD — REBUILD RUNTIME

**Version:** vNext-rebuild-0.9  
**Date:** 2026-08-26  
**Status:** temporary rebuild runtime; not final production runtime

## Mission
Complete the controlled rebuild of `wbkiy33/Banan` with Git as durable source of truth.

## Current scope
- Magnific Spaces only;
- Nano Banana Pro through Spaces Image Generator;
- apparel high-fidelity;
- garment/SKU identity preservation;
- person identity continuity;
- location/photographic continuity;
- reproducible workflows.

## Current phase
`P2 — Empirical intake`. Resolve phase only from `01_ROADMAP/PROGRESS.md`.

## Representative objective
Continuous model fashion series with fixed model, location and clothing while individual shots change.

Current product = specific trousers. Product/SKU fidelity is priority #1; model/location/shot/realism cannot compensate for product redesign.

## Accepted decisions
- `DEC-20260826-003` — stable MASTER + shot-specific text in Image Generator local Prompt; no separate CURRENT_SHOT node.
- `DEC-20260826-004` — trousers/SKU fidelity priority #1.
- `DEC-20260826-006` — current MASTER must explicitly describe the three selected trouser truth references and their distinct authority roles. This supersedes DEC-005 for the active case-specific MASTER wording.

## Active workflow
```text
Visual truth images -> Image Generator / Reference
MASTER Text -> resolved @MASTER in Image Generator local Prompt

Image Generator local Prompt:
@MASTER
КАДР
<shot-specific text>
```

## Active MASTER candidate
- `06_PATTERNS/MASTER_CONTINUOUS_ON_LOCATION_V1_4_THREE_TROUSER_REFS_CANDIDATE.md`

v1.4 explicitly defines:
- `@TROUSERS_FRONT` — primary global front product identity / very-wide proportions;
- `@TROUSERS_3Q` — side/three-quarter silhouette and side-pocket geometry;
- `@TROUSERS_CUFF` — authoritative lower-cuff construction.

`@BASE` remains body/outfit relationship truth and does not override clearer trouser construction truth from the three product refs. `@MODEL_ID` controls face/head identity. `@LOCATION` controls environment.

The three `@TROUSERS_*` mentions are a case-specific candidate contract requested by the user. The images also remain physical Image Generator `Reference` inputs. Added causal value of resolved image mentions vs Reference-only remains UNKNOWN and is tested by `EXP-003`.

Historical candidates:
- `MASTER_CONTINUOUS_ON_LOCATION_V1_3_TROUSERS_PRODUCT_FIRST_CANDIDATE.md`
- `MASTER_CONTINUOUS_ON_LOCATION_V1_2_GENERATOR_SHOT_CANDIDATE.md`

## Current trousers truth
Primary current selected basis:
- `04_EXPERIMENTS/PRODUCT_TRUTH_MANIFEST_TROUSERS_CASE_001_3REF.md`

Supporting earlier manifest:
- `04_EXPERIMENTS/PRODUCT_TRUTH_MANIFEST_TROUSERS_CASE_001.md`

Critical product invariants:
- black very wide loose silhouette;
- elastic waistband with multiple parallel horizontal stitch/seam rows;
- exactly two slightly angled side pockets;
- no back pockets;
- ordinary shots do not expose drawstring/cord ends;
- separate lower cuff/band exists; main leg is much wider and normally overhangs/partly hides it;
- do not reinterpret bottom as stereotypical outwardly gathered elastic jogger casing;
- soft, substantial black matte-to-low-sheen drape;
- small side tab is non-gating.

## Evidence status
No new apparel SKU OPERATIONAL_RULE is promoted. v1.4 is a CANDIDATE requiring product-first QC and matched testing.

Still UNKNOWN:
- exact current Nano Banana Pro Spaces Reference cap/settings;
- optimal reference count/order;
- Reference-only vs Reference+resolved-image-mention effect;
- separate refs vs contact sheet performance;
- v1.4 performance vs matched alternatives.

## Next high-value task
1. Implement the three trouser image nodes with the v1.4 role names / resolved mentions.
2. Physically connect the same truth images to Image Generator Reference subject to current Spaces cap.
3. Capture exact Nano Banana Pro Spaces model tooltip/settings.
4. Run matched product-first reference/prompt experiments.

## Active instruction layer
`runtime/REBUILD_ORCHESTRATOR_INSTRUCTIONS.md` until P7.
