# UNIVERSAL SCHEME WORKING SET

**Status:** active candidate index; not an `OPERATIONAL_RULE`  
**Updated:** 2026-08-27  
**Design constraints:** `06_PATTERNS/active/SCHEME_DESIGN_CONSTRAINTS.md`

This file is the **selection index** for current reusable candidates. Root-level files in `06_PATTERNS/` are not active by presence; see `06_PATTERNS/README.md`.

## SCHEME-001 — Source-locked mosaic local edit
Status: provisionally accepted working candidate after one user-run test; not promoted.

Active MASTER:
- `06_PATTERNS/MASTER_MOSAIC_SOURCE_LOCK_V1_0_CANDIDATE.md`

Evidence:
- `02_EMPIRICAL/OBS-20260826-010_SCHEME001_SOURCE_LOCK_TEST.md`

Task invariant: perform only the requested local edit while preserving unrelated source information and protected mosaic-boundary compatibility.

## SCHEME-002 — Fashion control architecture v0.2
Status: active working candidate; not promoted.

Active semantic contract:
- `06_PATTERNS/active/FASHION_CONTROL_ARCHITECTURE_V0_2.md`

Persistent-authority preparation contract:
- `06_PATTERNS/active/PERSISTENT_AUTHORITY_ARTIFACT_PREPARATION.md`

Current architecture decisions:
- `00_SYSTEM/DECISIONS/DEC-20260827-012.md` — persistent truth + shot-state controls;
- `00_SYSTEM/DECISIONS/DEC-20260827-013.md` — composite CHARACTER interface.

Research basis:
- `03_RESEARCH/NANO_BANANA_PRO_FASHION_CONTROL_ARCHITECTURE_20260827.md`
- `03_RESEARCH/NANO_BANANA_PRO_MULTIMODAL_REFERENCE_MECHANICS_20260827.md`

### Persistent truth authorities
1. `@FASHION_PRODUCT` — exact product/SKU truth.
2. `@FASHION_CHARACTER` — exact person identity and stable body truth.
3. `@FASHION_ENVIRONMENT` — physical location/spatial truth.
4. `@FASHION_STYLE` — stable series-level photographic language.

These are semantic authorities, not mandatory one-node/one-image realizations.

### Current preparation state
- **CHARACTER — implemented for current workflow testing:** one semantic authority represented by `CHARACTER_FACE_ANCHOR + CHARACTER_BODY_ANCHOR + CHARACTER_IDENTITY`. NEW CHARACTER entry is deferred backlog.
- **PRODUCT — current active problem:** determine the minimum sufficient PRODUCT/clothing representation. No old triptych, fixed view count or fixed reference count is current merely by historical presence.
- **ENVIRONMENT — not yet implemented as a detailed reusable preparation contract.**
- **SERIES STYLE — not yet implemented as a detailed reusable preparation contract; separate visual artifact remains optional.**

### Shot-state controls
1. POSE / ACTION.
2. CAMERA / COMPOSITION.
3. LIGHTING.

### Execution contract
TASK + PRESERVATION / ALLOWED CHANGE + SUCCESS CRITERIA.

Core synthesis model:
`PERSISTENT TRUTH + CURRENT SHOT STATE + EXECUTION CONTRACT -> one coherent photograph`

A semantic control dimension is not a requirement for a separate physical reference/node. Choose the minimum sufficient representation.

Under `DEC-20260827-011`, the full semantic contract is not presumed to be the optimal runtime generator prompt. Runtime text is compiled per task.

Historical/full-contract baseline:
- `06_PATTERNS/MASTER_FASHION_SYNTHESIS_FIVE_ROLE_V0_1_CANDIDATE.md`

That file is provenance/comparison only and no longer owns SCHEME-002 semantics.

Prepared authorities may be built from temporary upstream sources, but raw build packs do not automatically remain in final synthesis after an accepted canonical representation exists.

Current case-specific state is owned only by:
- `cases/FASHION_CASE_001/CASE.md`

Validation plan:
- `04_EXPERIMENTS/EXP-20260827-008_FASHION_CONTROL_DIMENSION_SPLIT_PLAN.md`

Key unresolved questions remain experiment-required: architecture benefit, PRODUCT representation, reference budget/order, nested Text-reference propagation, Group multi-image output behavior, exact-stack fidelity and useful runtime prompt detail.

## Routing rule
This file owns candidate selection only. It must not duplicate phase state, current case truth, research inventories or historical prompt versions.