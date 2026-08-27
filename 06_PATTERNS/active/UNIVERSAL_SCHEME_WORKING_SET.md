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
- `00_SYSTEM/DECISIONS/DEC-20260827-013.md` — composite CHARACTER interface;
- `00_SYSTEM/DECISIONS/DEC-20260827-014.md` — minimum-sufficient physical splitting + consolidated `PRODUCT_SPEC`.

Research basis:
- `03_RESEARCH/NANO_BANANA_PRO_FASHION_CONTROL_ARCHITECTURE_20260827.md`
- `03_RESEARCH/NANO_BANANA_PRO_MULTIMODAL_REFERENCE_MECHANICS_20260827.md`
- `03_RESEARCH/PRODUCT_MINIMUM_REPRESENTATION_AND_SPEC_INTERFACE_20260827.md`

### Persistent truth authorities
1. `@FASHION_PRODUCT` — exact product/SKU truth.
2. `@FASHION_CHARACTER` — exact person identity and stable body truth.
3. `@FASHION_ENVIRONMENT` — physical location/spatial truth.
4. `@FASHION_STYLE` — stable series-level photographic language.

These are semantic authorities, not mandatory one-node/one-image realizations.

### Physical-realization rule
Physical nodes/references/text blocks are introduced only when they add necessary information/control. A conceptual subdimension is not by itself a reason to create a node.

Apply the split gate from `DEC-20260827-014`:
- different authority/conflict rule;
- information scale/medium;
- lifecycle/reuse;
- independent optionality;
- platform requirement;
- or measured benefit.

Same owner + same authority + same lifecycle + same consumer -> merge by default.

### Current preparation state
- **CHARACTER — implemented for current workflow testing:** one semantic authority represented by `CHARACTER_FACE_ANCHOR + CHARACTER_BODY_ANCHOR + CHARACTER_IDENTITY`. NEW CHARACTER entry is deferred backlog.
- **PRODUCT — current active problem:** determine the minimum sufficient physical PRODUCT representation. Current text-side preparation interface candidate is **one `PRODUCT_SPEC`** plus relevant visual evidence; no old triptych, fixed view count/reference count, per-image role map or `PRODUCT_TARGET + PRODUCT_CLARIFICATIONS` split is current by default.
- **ENVIRONMENT — not yet implemented as a detailed reusable preparation contract.**
- **SERIES STYLE — not yet implemented as a detailed reusable preparation contract; separate visual artifact remains optional.**

### Current PRODUCT preparation compiler candidate

`ALL RELEVANT PRODUCT VISUAL EVIDENCE + PRODUCT_SPEC -> ONE NARROW PRODUCT_BUILD TASK -> FIXED OUTPUT CONTRACT`

- `PRODUCT_SPEC` owns textual SKU identity/disambiguation only;
- PRODUCT_BUILD/runtime owns the requested artifact/output format;
- same-PRODUCT visual inputs may be processed collectively without per-image labels unless ambiguity/conflict/evidence requires role mapping;
- add complementary visual artifacts only when coverage/resolution/downstream QC requires them.

### Prompt language
No project-wide English runtime requirement exists. Prompt language is task/operator chosen unless controlled evidence establishes a material exact-stack difference. Keep language fixed when it is not the tested variable.

### Shot-state controls
1. POSE / ACTION.
2. CAMERA / COMPOSITION.
3. LIGHTING.

### Execution contract
TASK + PRESERVATION / ALLOWED CHANGE + SUCCESS CRITERIA.

Core synthesis model:
`PERSISTENT TRUTH + CURRENT SHOT STATE + EXECUTION CONTRACT -> one coherent photograph`

Under `DEC-20260827-011`, the full semantic contract is not presumed to be the optimal runtime generator prompt. Runtime text is compiled per task.

Historical/full-contract baseline:
- `06_PATTERNS/MASTER_FASHION_SYNTHESIS_FIVE_ROLE_V0_1_CANDIDATE.md`

That file is provenance/comparison only and no longer owns SCHEME-002 semantics.

Prepared authorities may be built from temporary upstream sources, but raw build packs do not automatically remain in final synthesis after an accepted canonical representation exists.

Current case-specific state is owned only by:
- `cases/FASHION_CASE_001/CASE.md`

Validation plan:
- `04_EXPERIMENTS/EXP-20260827-008_FASHION_CONTROL_DIMENSION_SPLIT_PLAN.md`
- `04_EXPERIMENTS/EXP-20260827-010_PRODUCT_SPEC_COMPLEMENT_TEST.md`

Key unresolved questions remain experiment-required: architecture benefit, final PRODUCT physical representation, reference budget/order, nested Text-reference propagation, Group multi-image output behavior, exact-stack fidelity and useful runtime prompt detail.

## Routing rule
This file owns candidate selection only. It must not duplicate phase state, current case truth, research inventories or historical prompt versions.
