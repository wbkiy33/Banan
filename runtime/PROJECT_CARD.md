# PROJECT_CARD — CURRENT STATE

**Updated:** 2026-08-27  
**Status:** rebuild runtime; compact current-state owner

## Scope
- Magnific Spaces only;
- Nano Banana Pro through Spaces Image Generator;
- apparel high-fidelity;
- garment/SKU truth, person identity/body truth, photographic continuity.

Do not expand scope without change control.

## Foundational execution doctrine
Banan is a **knowledge-to-execution system**. Keep four levels separate:
1. Project Instructions — compact behavior/routing/authority/persistence.
2. Repository ontology/evidence — durable detailed knowledge.
3. Reusable scheme contract — authorities/invariants/boundaries/conflicts.
4. Runtime prompt — task-specific minimum sufficient specification.

Rules:
- more text is not automatically more control;
- shorter is not automatically better;
- visual References are first-class information channels;
- full repository/MASTER depth does not imply full generator prompting;
- state each instruction once unless evidence supports reinforcement;
- preserve stable truth, vary intended shot state, regenerate derived folds/shadows/perspective/occlusion/background projection.

Durable basis: `DEC-20260827-011`.

## Minimum-representation doctrine
Semantic authority does not imply one physical node/reference/text block.

Choose physical representation only after identifying required information coverage. Split one semantic authority only for a real reason: different authority/conflict rule, information scale/medium, lifecycle/reuse/independent optionality, platform requirement, or measured quality/control benefit.

If owner + authority + lifecycle + downstream consumer are the same, merge by default.

Durable basis: `DEC-20260827-014`.

## Current authority routing
- phase/gate -> `01_ROADMAP/PROGRESS.md`;
- this compact project state -> `runtime/PROJECT_CARD.md`;
- routing -> `runtime/SOURCE_INDEX.md`;
- mutable production truth -> `cases/FASHION_CASE_001/CASE.md`;
- current reusable candidates -> `06_PATTERNS/active/UNIVERSAL_SCHEME_WORKING_SET.md`.

Historical decisions/prompts/TEMP files do not override these owners.

## Current architecture
SCHEME-002 v0.2 remains an active working candidate, not an `OPERATIONAL_RULE`.

Semantic model:
- persistent truth: PRODUCT / CHARACTER / ENVIRONMENT / SERIES STYLE;
- shot state: POSE-ACTION / CAMERA-COMPOSITION / LIGHTING;
- execution: TASK + PRESERVATION/ALLOWED CHANGE + SUCCESS CRITERIA.

Current decisions:
- `DEC-20260827-012` — control architecture;
- `DEC-20260827-013` — composite CHARACTER interface;
- `DEC-20260827-014` — minimum-sufficient physical representation, PRODUCT_SPEC boundary and language-neutral runtime policy.

Active contracts:
- `06_PATTERNS/active/FASHION_CONTROL_ARCHITECTURE_V0_2.md`;
- `06_PATTERNS/active/PERSISTENT_AUTHORITY_ARTIFACT_PREPARATION.md`.

## Realized checkpoint
### CHARACTER — implemented for current stage
One semantic CHARACTER authority is represented by exactly:

`CHARACTER_FACE_ANCHOR + CHARACTER_BODY_ANCHOR + CHARACTER_IDENTITY`

- FACE Image -> face/head/skin/hair truth;
- BODY Image -> body morphology/proportions/build truth;
- IDENTITY Text -> binds both as one person, resolves conflicts, isolates preparation packaging.

Current FACE/BODY results are accepted for downstream workflow testing. Rear/back truth remains underconstrained. Group membership is organizational and is not assumed to fuse child inputs.

The accepted CHARACTER prompt wording happens to be English because that wording was tested; this is not a reusable English-prompt requirement.

Deferred backlog: NEW CHARACTER creation must later converge into this same three-block interface.

### PRODUCT — current work frontier
Persistent PRODUCT authority is required; final minimum sufficient physical representation remains **OPEN**.

Current text-side preparation interface candidate is one:

`PRODUCT_SPEC`

It owns the textual part of what exact product/SKU this is. It may be minimal (`брюки`) or enriched with verified SKU facts that add useful disambiguation/correction.

Do **not** default to:
- `PRODUCT_TARGET + PRODUCT_CLARIFICATIONS` as separate permanent blocks;
- one text block per product subdimension;
- per-image role descriptions for several images of the same PRODUCT;
- fixed product triptych/view/reference count.

Current preparation compiler candidate:

`ALL RELEVANT PRODUCT VISUAL EVIDENCE + PRODUCT_SPEC -> ONE NARROW PRODUCT_BUILD TASK -> FIXED OUTPUT CONTRACT`

PRODUCT_BUILD/runtime owns the requested artifact presentation/layout; PRODUCT_SPEC does not.

First qualitative unlabeled-input run was reported by the user as broadly good enough to continue the simple collective-evidence direction. It is evidence, not acceptance of final PRODUCT representation.

Evidence:
- `02_EMPIRICAL/OBS-20260827-015_UNLABELED_PRODUCT_FUSION_FIRST_RUN.md`.

Next matched test:
- `04_EXPERIMENTS/EXP-20260827-010_PRODUCT_SPEC_COMPLEMENT_TEST.md`.

## Current prompting evidence
Current CHARACTER preparation and first PRODUCT work support continuing the exact-stack candidate:

`ALL RELEVANT INPUTS + MINIMUM SEMANTIC SPEC -> ONE NARROW TASK -> FIXED OUTPUT CONTRACT`

This is not a universal short-prompt rule. Add text when it supplies missing semantic information, necessary authority/conflict resolution, success criteria or a measured corrective detail.

## Current project position
1. authority/evidence and hot-layer ownership established;
2. knowledge-to-runtime boundary established;
3. SCHEME-002 semantic control model established as candidate;
4. CHARACTER implemented as a concrete current interface;
5. PRODUCT text/control boundary clarified (`PRODUCT_SPEC`, physical split gate);
6. PRODUCT physical artifact/package still being empirically minimized;
7. downstream integration/validation follows after required persistent inputs exist.

Do not reopen completed layers without a concrete failure or explicit backlog resumption.

## Highest-priority unknowns
- final minimum sufficient PRODUCT physical representation;
- PRODUCT source-QC/acceptance;
- marginal benefit of enriched `PRODUCT_SPEC` vs minimal spec;
- when same-PRODUCT inputs actually require per-image role mapping;
- downstream value of composite CHARACTER;
- exact current Spaces Nano Banana Pro reference budget/settings, including model-specific Seed availability;
- direct Image Reference vs nested/resolved Text propagation;
- Group multi-image output semantics;
- useful downstream runtime prompt detail;
- matched validation of SCHEME-002 (`EXP-20260827-008`).

These are unknowns to characterize, not blockers to useful P2 production unless a specific run depends on them.

## Project Instructions constraint
Observed ChatGPT Project Instructions limit: **8000 characters**.

Current canonical `runtime/REBUILD_ORCHESTRATOR_INSTRUCTIONS.md` is **7498 UTF-8 bytes** as reported by the GitHub contents API after compression on 2026-08-27. Therefore its character count is necessarily <=7498 and safely below the observed 8000-character limit.

Git changes do not automatically update the external ChatGPT Project Instructions field; external synchronization remains a separate user action until P7 final instructions replace the rebuild set.

## Next action
Run/evaluate `EXP-20260827-010`: same unlabeled PRODUCT visual evidence and same standardized PRODUCT_BUILD contract, comparing minimal vs enriched **single `PRODUCT_SPEC`** in one fixed prompt language.

Do not work ahead on ENVIRONMENT, SERIES STYLE, NEW CHARACTER or unrelated governance unless PRODUCT exposes a dependency.

## Startup
Normal startup reads only:
1. `01_ROADMAP/PROGRESS.md`
2. `runtime/PROJECT_CARD.md`
3. `runtime/SOURCE_INDEX.md`

Everything else is cold until routed.