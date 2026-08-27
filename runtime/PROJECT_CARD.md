# PROJECT_CARD — CURRENT STATE

**Updated:** 2026-08-27  
**Status:** rebuild runtime; compact current-state owner

## Scope
- Magnific Spaces only;
- Nano Banana Pro through Spaces Image Generator;
- apparel high-fidelity;
- garment/SKU, person identity and photographic continuity.

Do not expand scope without change control.

## Foundational execution doctrine
Banan is a **knowledge-to-execution system**. Detailed project knowledge and runtime instructions are different artifacts.

Use this representation stack for every task:
1. **Project Instructions** — compact operator behavior, routing, authority and persistence policy; not a knowledge dump.
2. **Repository ontology/evidence** — detailed durable conceptual and factual knowledge.
3. **Reusable scheme contract** — semantic authorities, invariants, boundaries and conflict policy.
4. **Runtime prompt** — task-specific **minimum sufficient specification** compiled from the above.

Rules:
- more text is not automatically more control; state each instruction once unless evidence shows reinforcement is useful;
- shorter is not automatically better; preserve every required constraint, success criterion and measured corrective detail;
- visual References are first-class information channels; do not automatically serialize all visible reference truth into text;
- full MASTER/ontology depth does not imply full-text generator prompting;
- prompt verbosity/structure is experiment-required: compare representative `MINIMAL` / `BOUNDED` / `FULL CONTRACT` variants rather than guessing;
- for photographic synthesis, preserve stable truth and bounded continuity, vary shot state, and regenerate derived physics/projection such as folds, shadows, perspective, occlusion and current background view.

Durable basis: `DEC-20260827-011`. Evidence/rationale are cold by default in `03_RESEARCH/PROMPT_RUNTIME_BOUNDARY_20260827.md`.

## Project Instructions delivery constraint
User-supplied current ChatGPT UI evidence on 2026-08-27 shows the Project Instructions field rejects strings over **8000 characters**.

Therefore:
- `runtime/REBUILD_ORCHESTRATOR_INSTRUCTIONS.md` must stay below 8000 characters with safety margin;
- before handing the full instruction to the user, count actual characters rather than estimating;
- repository detail belongs in repository files, not in the external Project Instructions merely because it is important.

## Phase
Phase/gate status is owned only by `01_ROADMAP/PROGRESS.md`.

## Current case
`cases/FASHION_CASE_001/CASE.md`

That file is the sole owner of mutable case-specific production truth. Do not reconstruct current product/character requirements from historical decisions or prompt candidates when the case file exists.

## Active reusable architecture
SCHEME-002 v0.2 is the current working fashion-control candidate, not an `OPERATIONAL_RULE`.

Use this control separation for production reasoning:
- persistent truth: PRODUCT / CHARACTER / ENVIRONMENT / SERIES STYLE;
- per-shot state: POSE-ACTION / CAMERA-COMPOSITION / LIGHTING;
- execution: TASK + PRESERVATION / ALLOWED CHANGE + SUCCESS CRITERIA.

A semantic dimension does **not** require a separate physical reference/node. Use the minimum sufficient representation for the current task.

Active semantic contract:
`06_PATTERNS/active/FASHION_CONTROL_ARCHITECTURE_V0_2.md`

Persistent-authority preparation:
`06_PATTERNS/active/PERSISTENT_AUTHORITY_ARTIFACT_PREPARATION.md`

Decision:
`00_SYSTEM/DECISIONS/DEC-20260827-012.md`

The former five-role MASTER remains historical/full-contract baseline material and no longer owns active SCHEME-002 semantics.

## Current CHARACTER state
CHARACTER preparation is closed for the current stage and accepted for downstream workflow testing as one semantic package with exactly three blocks:

`CHARACTER_FACE_ANCHOR + CHARACTER_BODY_ANCHOR + CHARACTER_IDENTITY`

- FACE image -> exact face/head/skin/hair truth;
- BODY image -> exact body morphology/proportions/build truth;
- IDENTITY text -> semantic binding/conflict policy and packaging isolation.

This is one CHARACTER authority, not three persistent authorities. Magnific Group membership is organizational and must not be assumed to fuse child data; exact multi-image Group output behavior remains unknown.

Deferred backlog: implement NEW CHARACTER creation later so it converges into the same three-block CHARACTER interface. Do not work on it during the current PRODUCT task.

## Current prompting evidence
Short, precise result-first prompts produced an accepted usable FACE artifact and a good accepted BODY artifact in the current exact stack.

Working candidate:
`ALL INPUTS -> ONE NARROW TASK -> FIXED OUTPUT CONTRACT`

This is evidence-supported for the current preparation runs but is not yet a universal prompting rule.

Evidence:
`02_EMPIRICAL/OBS-20260827-014_RESULT_FIRST_CHARACTER_PREPARATION.md`

## Highest-priority blockers
- minimum sufficient PRODUCT/clothing representation and authority block are not yet resolved;
- acceptance state of persistent PRODUCT remains unresolved until QC;
- exact current Spaces reference budget/settings are not fully established;
- nested/resolved Text-reference propagation vs direct generator mentions remains experiment-required;
- Group multi-image output semantics remain unknown;
- reusable preparation formats are candidates, not proven universal optima;
- exact useful prompt detail for current Nano Banana Pro fashion synthesis remains experiment-required;
- SCHEME-002 v0.2 control benefit remains hypothesis until matched exact-stack validation (`EXP-20260827-008`);
- external ChatGPT Project Instructions remain unsynchronized until the user replaces the project field with the current `runtime/REBUILD_ORCHESTRATOR_INSTRUCTIONS.md`; Git edits do not automatically change that product setting.

## Next action
Continue `cases/FASHION_CASE_001/CASE.md` with the **minimum necessary PRODUCT / clothing block**. Do not reopen CHARACTER unless downstream QC exposes a concrete failure or the NEW CHARACTER backlog is explicitly resumed.

## Startup contract
Normal repository startup uses only:
1. `01_ROADMAP/PROGRESS.md`
2. `runtime/PROJECT_CARD.md`
3. `runtime/SOURCE_INDEX.md`

Everything else is cold by default.
