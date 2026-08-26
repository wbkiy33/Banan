# PROJECT_CARD — REBUILD RUNTIME

**Version:** vNext-rebuild-0.8  
**Date:** 2026-08-26  
**Status:** temporary rebuild runtime; not final production runtime

## Mission

Complete the controlled rebuild of `wbkiy33/Banan` with Git as the durable source of truth.

## Current scope
- **Magnific Spaces only** as the exact production surface;
- Nano Banana Pro through Spaces Image Generator;
- apparel high-fidelity;
- garment/SKU identity preservation;
- person identity continuity;
- location/photographic continuity;
- reproducible workflows.

Other Magnific surfaces/API and Google API are adjacent evidence only and must not be treated as exact Spaces facts without verification.

## Current phase

`P2 — Empirical intake`.

Resolve phase only from `01_ROADMAP/PROGRESS.md`.

## Current representative production objective

Simulate a continuous model fashion shoot with a fixed model, fixed location and fixed clothing while changing the individual shot.

For the current representative case the product is a specific pair of **trousers/pants**. **Preservation of the trousers/SKU and the currently established product-defining details is priority #1.** Person identity, body continuity, location, shot compliance and photographic realism remain required constraints but cannot compensate for material product redesign.

Decisions:
- `DEC-20260826-004` — product/SKU priority;
- `DEC-20260826-005` — active product-first MASTER v1.3 candidate for this case.

## Active Magnific workflow architecture

Per `DEC-20260826-003`:

```text
Visual refs -> Image Generator / Reference

MASTER Text -> resolved @MASTER mention inside Image Generator local Prompt

Image Generator local Prompt:
@MASTER
КАДР
<shot-specific text>
```

No separate `CURRENT_SHOT` Text node is used in the active one-generator workflow.

## Active MASTER candidate

- `06_PATTERNS/MASTER_CONTINUOUS_ON_LOCATION_V1_3_TROUSERS_PRODUCT_FIRST_CANDIDATE.md`

v1.3 preserves the v1.2/DEC-003 generator-local-shot architecture but adds the case-specific product contract established from current trousers evidence.

It remains a **CANDIDATE**, not a validated model-quality rule.

Historical comparison:
- `06_PATTERNS/MASTER_CONTINUOUS_ON_LOCATION_V1_2_GENERATOR_SHOT_CANDIDATE.md`

## Current trousers product truth

Manifest:
- `04_EXPERIMENTS/PRODUCT_TRUTH_MANIFEST_TROUSERS_CASE_001.md`

Empirical record:
- `02_EMPIRICAL/OBS-20260826-008_TROUSERS_DETAIL_PRIORITY_AND_FAILURE_MODES.md`

Current high-leverage invariants:
- black very wide-leg silhouette;
- elastic waistband with multiple horizontal stitch/seam rows;
- exactly two slightly angled side pockets;
- no back pockets;
- wide lower-leg volume normally overhangs/partly hides the narrower lower cuff/band;
- do not turn the product into a stereotypical visibly gathered jogger cuff/tapered jogger;
- black smooth matte-to-low-sheen material character with soft/substantial drape.

Bounded production simplifications:
- ordinary series shots may suppress visible drawstring/cord ends; the real product truth still records an internal drawstring;
- small side tab label is non-gating.

## Product/SKU fidelity — current bounded state

Established/bounded:
- physical Image Generator `Reference` is the documented Spaces visual-guidance mechanism;
- Google model-level evidence supports separate garment/person composition and explicit critical-detail preservation prompting;
- alternate product views/detail crops can add truth coverage, but their exact Nano Banana Pro marginal value remains unvalidated in Spaces;
- no fixed optimal reference count is established.

Still UNKNOWN:
- exact current Nano Banana Pro Spaces `Reference Images` cap/settings in the user's account;
- best product reference pack size/composition;
- whether resolved image mentions improve role binding beyond physical Reference;
- whether physical Reference order matters;
- whether v1.3 outperforms compact/generic alternatives under matched tests.

## Planned product-first tests

- `EXP-20260826-004_PRODUCT_TRUTH_REFERENCE_PACK_PLAN.md`
- `EXP-20260826-007_SEPARATE_REFERENCES_VS_CONTACT_SHEET_PLAN.md`
- `EXP-20260826-003_IMAGE_MENTION_VS_REFERENCE_PORT_PLAN.md`
- `EXP-20260826-005_REFERENCE_ORDER_SENSITIVITY_PLAN.md`
- `EXP-20260826-006_PRODUCT_PRESERVATION_PROMPT_CONTRACT_PLAN.md`

## Highest-value next task

1. Capture exact current Nano Banana Pro Spaces model tooltip/inspector settings and Reference cap.
2. Build the smallest non-redundant product reference pack from the supplied trousers truth.
3. Run the product-first reference-pack / separate-vs-contact-sheet comparisons using predefined QC.
4. Compare v1.3 prompt-contract behavior only under matched references/settings.

## Evidence discipline

Use only:
`EXTERNAL_FACT / USER_OBSERVATION / EXPERIMENT_RESULT / INFERENCE / HYPOTHESIS / OPERATIONAL_RULE / UNKNOWN / DEPRECATED`.

No new apparel SKU OPERATIONAL_RULE has been promoted from the current research or MASTER rewrite.

## Active instruction layer

`runtime/REBUILD_ORCHESTRATOR_INSTRUCTIONS.md` until P7, when it must be superseded by final production instructions.
