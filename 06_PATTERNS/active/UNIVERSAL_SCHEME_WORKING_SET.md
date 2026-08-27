# UNIVERSAL SCHEME WORKING SET

**Status:** active candidate index; not an OPERATIONAL_RULE  
**Updated:** 2026-08-27  
**Design constraints:** `06_PATTERNS/active/SCHEME_DESIGN_CONSTRAINTS.md`

## SCHEME-001 — Source-locked mosaic local edit
Status: provisionally accepted working candidate after one user-run test; not promoted.

Active MASTER:
- `06_PATTERNS/MASTER_MOSAIC_SOURCE_LOCK_V1_0_CANDIDATE.md`

Evidence:
- `02_EMPIRICAL/OBS-20260826-010_SCHEME001_SOURCE_LOCK_TEST.md`

Task invariant: perform only the requested local edit while preserving unrelated source information and protected mosaic-boundary compatibility.

## SCHEME-002 — Five-role fashion synthesis
Status: active working candidate; not promoted.

Active MASTER / semantic contract:
- `06_PATTERNS/MASTER_FASHION_SYNTHESIS_FIVE_ROLE_V0_1_CANDIDATE.md`

Five semantic authorities:
1. `@FASHION_PRODUCT` — product/SKU identity and construction.
2. `@FASHION_CHARACTER` — person identity and stable body morphology.
3. `@FASHION_ENVIRONMENT` — environment identity/spatial truth and lighting regime.
4. `@FASHION_STYLE` — photographic capture and camera specification.
5. `@FASHION_POSE` — pose/performance.

Synthesis contract:
`PRODUCT + CHARACTER + ENVIRONMENT + STYLE + POSE -> one coherent photograph`

Under `DEC-20260827-011`, the full MASTER documents the semantic contract; it is **not presumed to be the optimal runtime generator prompt**. Runtime text must be compiled as a minimum sufficient current-task specification and its useful verbosity remains experiment-required.

Prepared persistent image authorities may be built from temporary upstream references, but raw build packs do not remain permanent final-synthesis authorities after an accepted canonical asset exists.

Current case-specific state and preparation geometry are **not owned here**. Read:
- `cases/FASHION_CASE_001/CASE.md`

Key unresolved questions remain experiment-required: prepared-reference format, reference budget/order, nested Text-reference propagation, direct-vs-nested mention behavior, exact-stack fidelity and useful runtime prompt detail.

## Routing rule
This file owns only which reusable scheme candidates are active. It must not duplicate current case truth, phase state, research inventories or historical prompt versions.
