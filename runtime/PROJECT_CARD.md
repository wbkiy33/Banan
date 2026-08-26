# PROJECT_CARD — REBUILD RUNTIME

**Version:** vNext-rebuild-0.7  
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

For the current representative case the product is a specific pair of **trousers/pants**. **Preservation of the real trousers/SKU and its product-defining visible details is priority #1.** Person identity, body continuity, location, shot compliance and photographic realism remain required constraints, but must not be improved by materially redesigning the product.

Exact trouser details remain UNKNOWN until supplied or established from reference evidence. Do not invent them.

Decision: `00_SYSTEM/DECISIONS/DEC-20260826-004.md`.

## Active Magnific workflow architecture

Accepted architecture-to-test (`DEC-20260826-003`):

```text
Visual refs -> Image Generator / Reference

MASTER Text -> resolved @MASTER mention inside Image Generator local Prompt

Image Generator local Prompt:
@MASTER
КАДР
<shot-specific text>
```

A separate CURRENT_SHOT Text node is not required in the active one-generator workflow.

Active MASTER candidate:
- `06_PATTERNS/MASTER_CONTINUOUS_ON_LOCATION_V1_2_GENERATOR_SHOT_CANDIDATE.md`

MASTER v1.2 is a candidate, not a validated model-quality rule and should not be rewritten merely from untested research hypotheses.

## Product/SKU fidelity — current bounded state

Research record:
- `03_RESEARCH/NANO_BANANA_PRO_APPAREL_SKU_FIDELITY_20260826.md`

Predefined experiment QC:
- `04_EXPERIMENTS/PRODUCT_FIRST_APPAREL_QC_V0_1.md`

Established/bounded:
- physical Image Generator `Reference` is the documented Spaces visual-guidance mechanism;
- Google model-level evidence supports separate garment/person image composition and explicit critical-detail preservation prompting;
- alternate product views and detail crops can add truth coverage, but their Nano Banana Pro marginal value is not yet established;
- garment identity/construction/cut/material/fit must be separated from pose-dependent folds/drape in QC;
- no fixed optimal reference count is established;
- technical caps/recommendations differ across Google model docs, Magnific standalone, Magnific API and exact Spaces UI and must not be conflated.

Still UNKNOWN:
- exact current Nano Banana Pro Spaces `Reference Images` cap/settings in the user's account;
- best garment truth pack for the trousers case;
- whether resolved image mentions improve role binding beyond physical Reference;
- whether physical Reference order matters;
- compact vs explicit product-preservation prompt contract performance.

## Planned product-first tests

- `EXP-20260826-004_PRODUCT_TRUTH_REFERENCE_PACK_PLAN.md` — product view/detail roles and marginal pack-size/conflict;
- `EXP-20260826-003_IMAGE_MENTION_VS_REFERENCE_PORT_PLAN.md` — Reference-only vs Reference+resolved image mentions;
- `EXP-20260826-005_REFERENCE_ORDER_SENSITIVITY_PLAN.md` — Reference order;
- `EXP-20260826-006_PRODUCT_PRESERVATION_PROMPT_CONTRACT_PLAN.md` — compact vs explicit invariant product contract.

## Product-first QC rule for experiments

A generation that materially redesigns the product is a failure even if model identity, location or photographic realism improve.

The QC framework uses:
- SKU identity hard gate;
- critical invariant hard failures;
- redesign hard gate;
- separate construction/cut/material/fit/dynamic-drape dimensions;
- separate model identity, location, shot compliance and realism scores.

This is predefined experiment methodology, not yet a production-quality threshold.

## Highest-value next task

Before generation experiments:
1. inspect the actual authoritative trousers/SKU references and build the truth manifest;
2. capture the exact current Nano Banana Pro Spaces model tooltip/inspector: Reference cap and exposed controls;
3. execute `EXP-20260826-004` first so later mention/order/prompt tests use a known product truth pack.

## Evidence discipline

Use only:
`EXTERNAL_FACT / USER_OBSERVATION / EXPERIMENT_RESULT / INFERENCE / HYPOTHESIS / OPERATIONAL_RULE / UNKNOWN / DEPRECATED`.

Do not promote one success, user impression, vendor recommendation or legacy rule without the evidence/promotion gate.

## Active instruction layer

`runtime/REBUILD_ORCHESTRATOR_INSTRUCTIONS.md` until P7, when it must be superseded by final production instructions.
