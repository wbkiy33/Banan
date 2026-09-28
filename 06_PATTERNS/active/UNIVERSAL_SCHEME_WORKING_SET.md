# UNIVERSAL SCHEME WORKING SET

**Status:** active candidate index; not an `OPERATIONAL_RULE`  
**Updated:** 2026-09-28  
**Design constraints:** `06_PATTERNS/active/SCHEME_DESIGN_CONSTRAINTS.md`

This file selects current reusable candidates. Root-level files in `06_PATTERNS/` are historical/cold unless explicitly selected here.

## SCHEME-001 — Source-locked mosaic local edit
Status: provisionally accepted working candidate after one user-run test; not promoted.

Active MASTER:
- `06_PATTERNS/MASTER_MOSAIC_SOURCE_LOCK_V1_0_CANDIDATE.md`

Evidence:
- `02_EMPIRICAL/OBS-20260826-010_SCHEME001_SOURCE_LOCK_TEST.md`

## SCHEME-002 — Fashion control architecture v0.2
Status: active working candidate; not promoted.

Active semantic contract:
- `06_PATTERNS/active/FASHION_CONTROL_ARCHITECTURE_V0_2.md`

Active preparation contracts:
- `06_PATTERNS/active/PERSISTENT_AUTHORITY_ARTIFACT_PREPARATION.md`;
- `06_PATTERNS/active/FASHION_PRODUCT_TRIPTYCH_PREPARATION.md`;
- `06_PATTERNS/active/FASHION_DRESSED_BODY_FIT_PREPARATION.md`.

Current decisions:
- `DEC-20260827-012` — persistent truth + shot-state controls;
- `DEC-20260827-013` — CHARACTER = FACE + BODY + IDENTITY;
- `DEC-20260827-014` — physical split gate + consolidated `PRODUCT_SPEC`;
- `DEC-20260827-015` — triptych packaging for CHARACTER/PRODUCT + current `FASHION_PRODUCT` acceptance;
- `DEC-20260827-016` — derived dressed-body fit preparation + task-value authority selection + one-pass outfit assembly default.

### Persistent semantic authorities
1. `@FASHION_PRODUCT` — exact product/SKU truth.
2. `@FASHION_CHARACTER` — exact person identity/body truth.
3. `@FASHION_ENVIRONMENT` — location/spatial truth.
4. `@FASHION_STYLE` — stable series photographic language.

Semantic authority and physical representation remain separate concepts.

### Derived preparation artifacts
A derived preparation artifact may combine only the subset of persistent truth required by its own value without becoming a new persistent authority.

Current accepted derived contour:

`CHARACTER_BODY_ANCHOR + PRIMARY PRODUCT/FASHION_PRODUCT + REQUIRED SUPPORTING OUTFIT REFERENCES -> DRESSED_BODY_FIT`

`DRESSED_BODY_FIT` owns no new identity. It carries body-to-garment fit/integration truth for later synthesis.

For this contour:
- FACE/IDENTITY are not default inputs because exact face identity is not a gating value of the distant full-body fit artifact;
- ENVIRONMENT/STYLE are not default inputs;
- assemble required outfit components in one generation when practical;
- supporting top/footwear may be direct references until concrete fidelity/control needs justify stronger preparation.

### Physical-realization policy
Apply `DEC-20260827-014` before creating extra physical controls: conceptual subdimensions do not automatically become nodes/artifacts.

Current accepted packaging policy under `DEC-20260827-015`:
- CHARACTER visual artifacts are triptychs;
- PRODUCT visual artifacts are triptychs;
- prefer consistent panel order/directional logic where useful;
- exact views may differ when information coverage requires it;
- PRODUCT may use one or more triptych artifacts, with extra artifacts justified by split-gate information/QC need.

### CHARACTER — current accepted package
`CHARACTER_FACE_ANCHOR + CHARACTER_BODY_ANCHOR + CHARACTER_IDENTITY`

- FACE = portrait triptych;
- BODY = full-body triptych;
- IDENTITY = text binder/conflict policy.

`@FASHION_CHARACTER` is accepted for downstream work. NEW CHARACTER entry remains deferred backlog.

The complete CHARACTER interface is not automatically serialized or physically connected to every character-related task. Select only the components required by the current artifact value.

### PRODUCT — current accepted interface

`ALL RELEVANT PRODUCT VISUAL EVIDENCE + PRODUCT_SPEC -> PRODUCT_BUILD -> FASHION_PRODUCT`

- `PRODUCT_SPEC` owns textual SKU truth: **what exact product this is**;
- `PRODUCT_BUILD` owns the current standardized artifact/output contract: **what to produce now**;
- same-PRODUCT inputs may be used jointly without per-image labels unless ambiguity/conflict/measurement justifies role mapping.

`EXP-20260827-010` remains optional/deferred evidence work, not an acceptance prerequisite.

### DRESSED BODY / FIT — current derived preparation contour
Canonical contract:
- `06_PATTERNS/active/FASHION_DRESSED_BODY_FIT_PREPARATION.md`.

Default compiler:

`BODY + PRIMARY PRODUCT + REQUIRED SUPPORTING OUTFIT REFERENCES -> ONE DRESSED-BODY GENERATION`

Default QC priority:
1. primary PRODUCT/SKU fidelity;
2. correct fit/volume/drape on accepted BODY;
3. BODY morphology/proportions;
4. supporting outfit fidelity;
5. cross-view coherence/photorealism.

Face resemblance is not a gating QC dimension for this contour.

### Prompt language
No English-by-default rule. Use the clearest task/operator language and keep language fixed when it is not the tested variable.

### ENVIRONMENT / SERIES STYLE
Detailed reusable preparation contracts are not yet accepted. Do not infer them from historical MASTERs.

### Shot state
- POSE / ACTION;
- CAMERA / COMPOSITION;
- LIGHTING.

### Execution contract
TASK + PRESERVATION / ALLOWED CHANGE + SUCCESS CRITERIA.

Core final-synthesis model:

`PERSISTENT TRUTH + CURRENT SHOT STATE + EXECUTION CONTRACT -> one coherent photograph`

Derived preparation artifacts such as `DRESSED_BODY_FIT` may be used as compact high-value references in that later synthesis without replacing their source authorities.

The full semantic contract is not automatically serialized into every generator prompt; compile task-specific minimum-sufficient runtime text under `DEC-20260827-011`.

Case-specific truth and production frontier are owned only by the applicable `cases/<CASE_ID>/CASE.md`; this reusable index does not own them.

## SCHEME-003 — Single production anchor
Status: active working candidate; not promoted.

Active contract:
- `06_PATTERNS/active/SINGLE_PRODUCTION_ANCHOR.md`.

Controlling decision:
- `DEC-20260928-018`.

Purpose:
- fast operational contour for cases where one accepted image already contains the exact target person wearing the exact target outfit and the goal is to branch into many new independent shots;
- especially useful when output-to-output chaining is unacceptable and independent CHARACTER / PRODUCT decomposition is unnecessary for the current task.

Core topology:

`ONE ACCEPTED PRODUCTION_ANCHOR + CURRENT SHOT -> EACH NEW PHOTOGRAPH INDEPENDENTLY`

Boundary:
- this is a physically minimal operational shortcut, not a replacement for SCHEME-002;
- `PRODUCTION_ANCHOR` is not a new persistent semantic authority;
- escalate back to SCHEME-002 when person/product truth must be controlled separately, hidden/unseen garment truth must be established more reliably, or the one-image anchor is not sufficient.
