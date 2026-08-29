# PROGRESS

**Last updated:** 2026-08-29

## Current phase
`P2 — Empirical intake` — **IN PROGRESS**.

Only this file owns current rebuild phase/gate status.

## Phase table
| Phase | Status |
|---|---|
| P0 Bootstrap | COMPLETE |
| P1 Legacy migration | COMPLETE |
| P2 Empirical intake | IN PROGRESS |
| P3 Fresh research | NOT STARTED as formal phase |
| P4 Contradiction audit | NOT STARTED as formal phase |
| P5 Controlled experiments | NOT STARTED as formal phase; plans/narrow tests may exist |
| P6 Knowledge synthesis | NOT STARTED |
| P7 Runtime vNext | NOT STARTED |

## Current architecture checkpoint
Current controlling lineage is indexed in `00_SYSTEM/DECISIONS/INDEX.md`.

Latest production architecture decisions:
- `DEC-20260827-013` — composite CHARACTER interface;
- `DEC-20260827-014` — minimum-sufficient split, one `PRODUCT_SPEC`, conditional per-image roles, language neutrality;
- `DEC-20260827-015` — CHARACTER/PRODUCT visual artifacts use triptych packaging; current trousers `FASHION_PRODUCT` accepted;
- `DEC-20260827-016` — derived `DRESSED_BODY_FIT` preparation, task-value authority selection, one-pass outfit assembly default.

Canonical ownership:
- phase/gate -> this file;
- compact state -> `runtime/PROJECT_CARD.md`;
- current mutable production truth -> `cases/FASHION_CASE_001/CASE.md`;
- routing -> `runtime/SOURCE_INDEX.md`;
- active reusable candidates -> `06_PATTERNS/active/`.

## P2 production progress
Current case has accepted CHARACTER and current PRODUCT preparation inputs, an accepted `DRESSED_BODY_FIT` preparation contour/runtime baseline, and an accepted working ENVIRONMENT / SPACE CONTROL baseline.

### CHARACTER
- `CHARACTER_FACE_ANCHOR` — accepted portrait triptych;
- `CHARACTER_BODY_ANCHOR` — accepted full-body triptych;
- `CHARACTER_IDENTITY` — accepted semantic binder;
- `@FASHION_CHARACTER` accepted.

### PRODUCT
Accepted interface:

`ALL RELEVANT PRODUCT VISUAL EVIDENCE + PRODUCT_SPEC -> PRODUCT_BUILD -> FASHION_PRODUCT`

Current trousers:
- one accepted `FASHION_PRODUCT` triptych;
- FRONT / 3/4 / SIDE;
- `@FASHION_PRODUCT` accepted for downstream work.

PRODUCT remains one semantic authority even if later SKUs require a variable physical set of references/artifacts.

### DRESSED BODY / FIT
Accepted current production contour:

`CHARACTER_BODY_ANCHOR + FASHION_PRODUCT + required supporting outfit references -> one DRESSED_BODY_FIT generation`

Purpose: obtain reliable full-body garment-on-body fit truth while preserving current trousers/SKU and accepted body morphology.

For this contour:
- FACE/IDENTITY are not default inputs or gating QC dimensions;
- supporting top/footwear may be direct same-pass references;
- assemble required outfit in one generation when practical;
- sequential staging requires a concrete reason.

Canonical reusable contract:
- `06_PATTERNS/active/FASHION_DRESSED_BODY_FIT_PREPARATION.md`.

Current first-run minimum-sufficient runtime baseline is **ACCEPTED FOR CURRENT PRODUCTION TESTING** and stored in `cases/FASHION_CASE_001/CASE.md`.

The contour/runtime acceptance is not acceptance of a generated artifact and is not evidence that the runtime is optimal.

### ENVIRONMENT / SPACE CONTROL
The current case now treats the established natural-language continuous-world SPACE CONTROL approach as the accepted working baseline upstream of subject integration.

Acceptance is operational for the current case; it does not claim deterministic hidden-geometry reconstruction or universal optimality.

### SUBJECT / CHARACTER INTEGRATION INTO ENVIRONMENT
Current selected frontier:
- start from one already selected final environment `TARGET_VIEW`;
- determine the minimum subject information needed for physical presence;
- preserve CHARACTER + PRODUCT while solving world scale, placement/depth, pose, contact, occlusion and scene-consistent illumination;
- test direct placement before adopting replace-existing-person as a scaffold.

Current research synthesis:
- `03_RESEARCH/SUBJECT_ENVIRONMENT_INTEGRATION_20260829.md`.

Current candidate domain model for fixed `TARGET_VIEW` identifies physical stature, pose/orientation and world placement/support location as independent subject information; projected image size, perspective, contact, occlusion and relighting/shadows are expected derived consequences until evidence shows a need for additional controls.

This is not yet an accepted reusable subject-integration contract.

Repeated sequential-regeneration degradation remains captured qualitatively in `OBS-20260827-016`; exact mechanism/repeatability remains evidence work, not a universal model claim.

The first unlabeled PRODUCT run remains qualitative evidence (`OBS-20260827-015`); current PRODUCT acceptance also reflects an explicit production requirement/decision and is not mislabeled as a universal model result.

`EXP-20260827-010` is optional/deferred evidence work, not an immediate production prerequisite.

## P2 gate remains open
Current production may proceed while P2 remains open. Later evidence may still include:
- actual success/failure of one-pass BODY + PRODUCT + supporting outfit transfer;
- direct subject-placement fidelity for scale/depth/contact/occlusion in the exact stack;
- whether `DRESSED_BODY_FIT + FACE` is sufficient for final integration or PRODUCT reinforcement is needed;
- direct placement versus replacement-person comparison after a concrete geometry failure;
- reference behavior needed to interpret consequential failures;
- current surface evidence where the specific task depends on it.

Do not delay useful production merely to complete phase bureaucracy.

## Current case pointer
`cases/FASHION_CASE_001/CASE.md`

Do not duplicate mutable case details here.

## Execution order
Proceed with SUBJECT / CHARACTER integration into the already selected environment view. Start from the minimum physical subject model and direct placement. Do not reopen accepted FACE/BODY/PRODUCT/ENVIRONMENT architecture or create permanent SUBJECT sublayers without a concrete failure, changed requirement or evidence-backed control benefit.
