# PROJECT_CARD — REBUILD RUNTIME

**Version:** vNext-rebuild-0.6  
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

Other Magnific surfaces/API are adjacent evidence only and must not be treated as exact Spaces facts without verification.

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

MASTER v1.2 is a candidate, not a validated model-quality rule.

## Visual-reference semantics — current bounded state

Established:
- Image Generator has distinct Text Prompt and multiple-image Reference inputs;
- visual truth images used for generation must be treated as physical `Reference` inputs;
- resolved image-node mentions such as `@BASE`, `@MODEL_ID`, `@LOCATION` create real Magnific relations when selected in text.

Still UNKNOWN:
- whether resolved image mentions improve semantic role binding beyond the same images already connected to `Reference`;
- whether they duplicate/over-weight inputs;
- exact mapping/order behavior among multiple Nano Banana Pro reference images.

Planned test:
- `04_EXPERIMENTS/EXP-20260826-003_IMAGE_MENTION_VS_REFERENCE_PORT_PLAN.md`.

## Highest-value next task

Continue in Nano Banana Pro from the **product-first** question, not more namespace microtesting:
1. define the trousers/SKU truth and product-defining QC dimensions;
2. research/test how references, views/detail crops, role mapping and prompt framing preserve those details;
3. freeze exact current Nano Banana Pro Spaces controls/settings where required;
4. only then promote any reference/prompt rule.

## Evidence discipline

Use only:
`EXTERNAL_FACT / USER_OBSERVATION / EXPERIMENT_RESULT / INFERENCE / HYPOTHESIS / OPERATIONAL_RULE / UNKNOWN / DEPRECATED`.

Do not promote one success, user impression, vendor recommendation or legacy rule without the evidence/promotion gate.

## Active instruction layer

`runtime/REBUILD_ORCHESTRATOR_INSTRUCTIONS.md` until P7, when it must be superseded by final production instructions.
