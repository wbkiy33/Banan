# EXP-20260826-003 — Image-node mention vs Image Generator Reference input

**Date planned:** 2026-08-26  
**Status:** PLANNED / not executed  
**Phase:** P2 experiment candidate; execute only after exact Nano Banana Pro Spaces settings are frozen sufficiently for comparison  
**Surface:** Magnific Spaces  
**Model:** Nano Banana Pro  
**Current representative product:** specific trousers/pants; exact SKU details still to be enumerated  
**Primary QC:** `PRODUCT_FIRST_APPAREL_QC_V0_1.md`

## Question

When the same visual truth images are already connected to Image Generator `Reference`, do resolved image-node mentions inside MASTER (`@BASE`, `@MODEL_ID`, `@LOCATION` and any product-role nodes actually used) materially improve, degrade, or leave unchanged semantic role assignment and high-fidelity output?

Primary evaluation for the current representative case: **does the treatment preserve the real trousers/SKU and its product-defining details?**

Secondary question: can resolved image-node mentions alone function as effective visual inputs without physical `Reference` connections, or are they only prompt-side relations?

## Hypotheses

- H1: Reference-port-only is sufficient; resolved image mentions add no material benefit.
- H2: Reference + resolved image mentions improves semantic role binding because the prompt explicitly associates each role with a concrete node.
- H3: Reference + resolved image mentions can over-weight/duplicate visual inputs and increase conflicts or preservation rigidity.
- H4: resolved image mentions without Reference connections may not provide equivalent visual guidance.

No hypothesis is preferred before results.

## Prerequisites

1. Freeze exact current Nano Banana Pro Spaces model tooltip/inspector controls, including Reference cap.
2. Supply actual authoritative trousers/SKU refs and complete the product truth manifest from `PRODUCT_FIRST_APPAREL_QC_V0_1.md`.
3. Preferably establish a fixed product truth pack via `EXP-20260826-004_PRODUCT_TRUTH_REFERENCE_PACK_PLAN.md`; if 004 is not yet complete, declare and freeze one baseline pack for all A/B/C conditions.
4. Freeze physical Reference order. Order itself is tested separately in `EXP-20260826-005_REFERENCE_ORDER_SENSITIVITY_PLAN.md`.

## Fixed inputs

- same Space/Page;
- same Image Generator node/model/settings;
- same active MASTER semantic wording except the mention treatment under test;
- same visual truth sources and exact image files;
- same product truth pack;
- same physical reference connection order for conditions using Reference port;
- same generator-local shot text;
- same aspect ratio/resolution/generation count;
- same seed if the current Nano Banana Pro surface exposes a usable seed; otherwise record seed as unavailable/UNKNOWN and use repeated outputs;
- same predefined product truth manifest and QC.

## Independent variable

How the visual truth sources are supplied/identified:

### A — Reference only
- product / BASE / MODEL_ID / LOCATION images in the frozen pack connected to Image Generator `Reference`;
- MASTER uses semantic role wording without resolved image-node mentions.

### B — Reference + resolved image mentions
- identical images connected to `Reference` in identical order;
- MASTER contains actual UI-resolved mentions to the corresponding image nodes in the role-defining clauses.

### C — Resolved image mentions only (diagnostic; optional)
- no physical `Reference` connections;
- MASTER contains the same resolved image-node mentions.

Condition C is diagnostic, not required for the main A/B quality comparison if credits/time are constrained.

## Predefined QC — priority order for current case

Use `PRODUCT_FIRST_APPAREL_QC_V0_1.md`.

### P1 — product/SKU fidelity — primary / hard gates apply
Evaluate against the authoritative product truth manifest:
- holistic same-SKU identity;
- construction;
- proportions/cut;
- conditional pockets, seams/panels/stitching, waistband/closures/hardware and other product-defining details only when present in evidence;
- material character;
- fit;
- preservation of critical/major product details under the requested new pose/view;
- plausible pose-dependent folds/drape without changing the underlying garment;
- redesign incidence.

A product hard failure cannot be offset by better face, location or photographic quality.

### P2 — supporting continuity constraints
- body proportions/body-shape fidelity to BASE;
- face/person identity fidelity to MODEL_ID;
- location identity/architecture fidelity to LOCATION;
- requested shot compliance.

### P3 — output plausibility
- cross-reference conflict/drift;
- photographic/anatomical plausibility;
- synthetic/plastic rendering artifacts.

Record rejects as well as winners.

## Minimum repetition

For A vs B, use multiple outputs per condition under the same frozen settings and repeat on at least one second shot. A consequential finding must also be repeated on at least one second product/source case before promotion.

Exact repeat count should be chosen after current generation-cost/output controls are frozen.

## Interpretation rules

- One aesthetic winner does not establish causation.
- If B improves identity/location while degrading trousers/SKU fidelity, record it as a negative trade-off for the current product-first objective.
- If B improves product fidelity but weakens another required constraint, record the trade-off rather than a binary win.
- If C fails, this supports non-equivalence of mention-only vs Reference input for the tested surface/model; it does not reveal the internal serialization mechanism.
- Do not infer UUID/object implementation from visible links.
- Do not attribute an A/B difference to Reference order; order is fixed here and tested separately.

## Decision outcomes

- Reference only preferred as bounded working-rule candidate;
- Reference + mentions preferred as bounded working-rule candidate;
- no material difference detected → choose simpler/reproducible topology candidate;
- mixed/conflicting result → retain UNKNOWN and refine experiment.

No condition can be preferred for the current representative case if it systematically sacrifices product/SKU fidelity for other dimensions.

## Related evidence / decisions

- `OBS-20260826-006`
- `02_EMPIRICAL/OBS-20260826-007_PRODUCT_PRIORITY.md`
- `00_SYSTEM/DECISIONS/DEC-20260826-004.md`
- `03_RESEARCH/MAGNIFIC_SPACES_CORE_INTEGRATION_CONTRACT.md`
- `03_RESEARCH/NANO_BANANA_PRO_APPAREL_SKU_FIDELITY_20260826.md`
- `04_EXPERIMENTS/PRODUCT_FIRST_APPAREL_QC_V0_1.md`
- official Magnific docs: `text-nodes`, `image-nodes`
