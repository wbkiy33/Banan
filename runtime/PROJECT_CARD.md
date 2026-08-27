# PROJECT_CARD — CURRENT STATE

**Updated:** 2026-08-27  
**Status:** rebuild runtime; compact current-state owner

## Scope
- Magnific Spaces;
- Nano Banana Pro through Spaces Image Generator;
- apparel high-fidelity;
- priorities: garment/SKU truth, person identity/body truth, photographic continuity.

Git is durable source of truth; chat is working surface.

## Foundational execution doctrine
Keep four levels separate:
1. Project Instructions — behavior/routing/authority/persistence.
2. Repository ontology/evidence — durable detailed knowledge.
3. Reusable scheme contract — authorities/invariants/boundaries/conflicts.
4. Runtime prompt — task-specific minimum sufficient specification.

More text is not automatically more control; shorter is not automatically better. Visual References are first-class information channels. Preserve stable truth; regenerate derived folds/shadows/perspective/occlusion/background projection unless specifically fixed by the task.

Basis: `DEC-20260827-011`.

## Semantic authority vs physical representation
A semantic authority does not automatically imply one node/reference/text block.

Use the split gate from `DEC-20260827-014`: split only for a real authority/conflict, information-scale/medium, lifecycle/reuse/optionality, platform or measured-control reason. Same owner + authority + lifecycle + consumer -> merge by default.

## Current architecture
SCHEME-002 v0.2 remains the active working semantic model:
- persistent truth: PRODUCT / CHARACTER / ENVIRONMENT / SERIES STYLE;
- shot state: POSE-ACTION / CAMERA-COMPOSITION / LIGHTING;
- execution: TASK + PRESERVATION/ALLOWED CHANGE + SUCCESS CRITERIA.

Current controlling decisions:
- `DEC-20260827-012` — semantic control architecture;
- `DEC-20260827-013` — CHARACTER = FACE + BODY + IDENTITY;
- `DEC-20260827-014` — minimum-sufficient physical splitting, one `PRODUCT_SPEC`, conditional role maps, language neutrality;
- `DEC-20260827-015` — CHARACTER/PRODUCT triptych packaging and accepted current `FASHION_PRODUCT`.

Active contracts:
- `06_PATTERNS/active/FASHION_CONTROL_ARCHITECTURE_V0_2.md`;
- `06_PATTERNS/active/PERSISTENT_AUTHORITY_ARTIFACT_PREPARATION.md`;
- `06_PATTERNS/active/FASHION_PRODUCT_TRIPTYCH_PREPARATION.md`.

## Current artifact packaging rule
For current Banan fashion preparation:
- CHARACTER visual artifacts are triptychs;
- PRODUCT visual artifacts are triptychs;
- prefer consistent view order/directional logic across triptychs when useful;
- exact views may differ when information coverage requires it;
- PRODUCT may use one or more triptych artifacts, but additional artifacts require split-gate justification.

This is an accepted project requirement, not a universal claim about Nano Banana Pro optimality.

## CHARACTER — accepted
One semantic CHARACTER authority:

`CHARACTER_FACE_ANCHOR + CHARACTER_BODY_ANCHOR + CHARACTER_IDENTITY`

Visual artifacts:
1. FACE portrait triptych — FRONT / 3/4 / PROFILE;
2. BODY full-body triptych — FRONT / 3/4 / SIDE.

`CHARACTER_IDENTITY` binds both as the same person and resolves authority conflicts. Rear/back truth remains underconstrained. Group membership is organizational; no semantic fusion is assumed.

`@FASHION_CHARACTER`: **ACCEPTED for downstream work**.

NEW CHARACTER creation remains deferred backlog and must converge to the same interface.

## PRODUCT — accepted for current trousers
Current compiler:

`ALL RELEVANT PRODUCT VISUAL EVIDENCE + PRODUCT_SPEC -> PRODUCT_BUILD -> FASHION_PRODUCT`

### PRODUCT_SPEC
One PRODUCT text source answering **what exact SKU this is**. It may include product identity/category plus verified construction, proportions/silhouette/fit, material, absence facts and targeted disambiguation.

It does not own output packaging. Do not default to separate `PRODUCT_TARGET + PRODUCT_CLARIFICATIONS`.

### PRODUCT_BUILD
Execution text answering **what standardized PRODUCT artifact to produce now**. It owns triptych layout/views, white studio packaging, framing/scale consistency and packaging exclusions; it must not redefine SKU truth.

Canonical reusable contract:
- `06_PATTERNS/active/FASHION_PRODUCT_TRIPTYCH_PREPARATION.md`.

### Current FASHION_PRODUCT
Current trousers use exactly one accepted triptych:

`FASHION_PRODUCT = FRONT + 3/4 + SIDE`

This `FASHION_PRODUCT` is **ACCEPTED for downstream work**.

For same-PRODUCT source images, joint unlabeled visual evidence remains the default-simple path; add per-image roles only for real ambiguity/conflict or measured benefit.

`EXP-20260827-010` is optional/deferred evidence work, not a prerequisite for current acceptance.

## Prompt language
No English-by-default rule exists. Use the language that communicates the task most precisely. Keep language fixed when it is not the experimental variable. Accepted historical prompts may remain in their tested language without creating a language rule.

## Current checkpoint
Completed enough for downstream use:
- CHARACTER preparation;
- current trousers PRODUCT preparation.

Do not reopen either without a concrete downstream failure, explicit new asset task or backlog resumption.

Next task is intentionally not inferred here; follow the user's next production objective.

## Highest-priority remaining unknowns
- downstream value/failure modes of accepted CHARACTER and FASHION_PRODUCT together;
- exact current Spaces Nano Banana Pro reference budget/settings and model-specific Seed availability;
- direct Image Reference vs nested/resolved Text propagation;
- Group multi-image output semantics;
- ENVIRONMENT preparation contract;
- SERIES STYLE preparation contract;
- useful downstream runtime prompt detail;
- matched validation of SCHEME-002.

Unknowns are not blanket blockers unless the current task depends on them.

## Current authority routing
- phase/gate -> `01_ROADMAP/PROGRESS.md`;
- compact state -> this file;
- routing -> `runtime/SOURCE_INDEX.md`;
- mutable case truth -> `cases/FASHION_CASE_001/CASE.md`;
- reusable current candidates -> `06_PATTERNS/active/UNIVERSAL_SCHEME_WORKING_SET.md`.

Historical prompts/TEMP files do not override these owners.

## Project Instructions constraint
Observed ChatGPT Project Instructions limit: **8000 characters**.

Current canonical `runtime/REBUILD_ORCHESTRATOR_INSTRUCTIONS.md` is **6472 UTF-8 bytes** as reported by the GitHub contents API after final compression on 2026-08-27. Therefore its character count is necessarily <=6472 and safely below the observed 8000-character limit with substantial reserve.

Git changes do not automatically update the external ChatGPT Project Instructions field; external synchronization remains a separate user action until P7 final instructions replace the rebuild set.

## Startup
Read only:
1. `01_ROADMAP/PROGRESS.md`
2. `runtime/PROJECT_CARD.md`
3. `runtime/SOURCE_INDEX.md`

Then route only what the task needs.
