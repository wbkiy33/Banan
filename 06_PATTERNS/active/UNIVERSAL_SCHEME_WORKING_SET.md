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

## SCHEME-002 — Fashion control architecture v0.2
Status: active working candidate; not promoted.

Active semantic contract:
- `06_PATTERNS/active/FASHION_CONTROL_ARCHITECTURE_V0_2.md`

Persistent-authority preparation contract:
- `06_PATTERNS/active/PERSISTENT_AUTHORITY_ARTIFACT_PREPARATION.md`

Architecture decision:
- `00_SYSTEM/DECISIONS/DEC-20260827-012.md`

Research basis:
- `03_RESEARCH/NANO_BANANA_PRO_FASHION_CONTROL_ARCHITECTURE_20260827.md`
- `03_RESEARCH/NANO_BANANA_PRO_MULTIMODAL_REFERENCE_MECHANICS_20260827.md`

### Persistent truth authorities
1. `@FASHION_PRODUCT` — exact product/SKU truth.
2. `@FASHION_CHARACTER` — exact person identity and stable body truth.
3. `@FASHION_ENVIRONMENT` — physical location/spatial truth.
4. `@FASHION_STYLE` — stable series-level photographic language.

### Persistent-authority artifact goal
For each persistent layer, prepare the most accurate canonical representation that maximizes owned truth and useful coverage while minimizing incidental/conflicting information. Preparation geometry and physical reference count are layer-specific candidates, not universal rules.

Current detailed preparation state:
- CHARACTER — current accepted workflow candidate is one semantic authority represented by `CHARACTER_FACE_ANCHOR + CHARACTER_BODY_ANCHOR + CHARACTER_IDENTITY`; two complementary image scales plus a compact semantic binding block. Current exact-stack preparation results were accepted for downstream testing; NEW CHARACTER entry remains deferred backlog.
- PRODUCT — next active preparation problem: determine the minimum necessary PRODUCT/clothing representation and authority block before expanding the contract.
- ENVIRONMENT — artifact objective fixed; detailed reusable preparation contract not yet established.
- SERIES STYLE — artifact objective fixed; visual artifact remains optional and detailed reusable preparation contract not yet established.

### Per-shot controls
1. POSE / ACTION.
2. CAMERA / COMPOSITION.
3. LIGHTING.

### Execution contract
TASK + PRESERVATION / ALLOWED CHANGE + SUCCESS CRITERIA.

Core synthesis model:
`PERSISTENT TRUTH + CURRENT SHOT STATE + EXECUTION CONTRACT -> one coherent photograph`

A semantic control dimension is **not** a requirement for a separate physical reference/node. Choose the minimum sufficient representation for the current task. Existing aliases such as `@FASHION_POSE` may be used when a task-specific pose reference is useful, but pose is no longer treated as a persistent truth authority.

Under `DEC-20260827-011`, the full semantic contract is not presumed to be the optimal runtime generator prompt. Runtime text must be compiled as a minimum sufficient current-task specification.

Historical/full-contract baseline:
- `06_PATTERNS/MASTER_FASHION_SYNTHESIS_FIVE_ROLE_V0_1_CANDIDATE.md`

That file remains provenance and comparison material; it no longer owns the active SCHEME-002 semantic contract.

Prepared persistent image authorities may be built from temporary upstream references, but raw build packs do not remain permanent final-synthesis authorities after an accepted canonical asset exists.

Current case-specific state and preparation geometry are not owned here. Read:
- `cases/FASHION_CASE_001/CASE.md`

Validation plan:
- `04_EXPERIMENTS/EXP-20260827-008_FASHION_CONTROL_DIMENSION_SPLIT_PLAN.md`

Key unresolved questions remain experiment-required: actual benefit of the control split, prepared-reference formats, reference budget/order, nested Text-reference propagation, Group multi-image output behavior, exact-stack fidelity and useful runtime prompt detail.

## Routing rule
This file owns only which reusable scheme candidates are active. It must not duplicate current case truth, phase state, research inventories or historical prompt versions.
