# Banan — Repository clarity audit 2026-08-27

**Status:** AUDIT COMPLETE THROUGH PRODUCT ARCHITECTURE CLEANUP  
**Scope:** current-vs-history clarity, authority/physical representation, PRODUCT preparation, prompt/reference architecture  
**Phase:** unchanged; `01_ROADMAP/PROGRESS.md` remains sole phase owner

## Purpose
Ensure a new operator can recover one unambiguous current Banan state without reviving superseded MASTERs, fixed reference maps, competing SKU truth, unnecessary physical nodes, stale experiment topology or unsupported prompt-language assumptions.

Git history preserves prior wording; the working tree exposes current authority through explicit routing/status.

---

## Current authority model
- phase/gate -> `01_ROADMAP/PROGRESS.md`;
- compact state -> `runtime/PROJECT_CARD.md`;
- routing -> `runtime/SOURCE_INDEX.md`;
- mutable case truth -> `cases/FASHION_CASE_001/CASE.md`;
- reusable current candidates -> `06_PATTERNS/active/`;
- architecture lineage -> `00_SYSTEM/DECISIONS/INDEX.md`.

Historical MASTERs, TEMP builds, old manifests, deferred experiment plans and superseded research do not own current execution.

## Current controlling decisions
- `DEC-20260826-010` — single-owner/hot-layer state;
- `DEC-20260827-011` — knowledge/scheme/runtime boundary;
- `DEC-20260827-012` — SCHEME-002 persistent truth + shot state;
- `DEC-20260827-013` — accepted composite CHARACTER interface;
- `DEC-20260827-014` — minimum-sufficient physical split, consolidated PRODUCT_SPEC, conditional reference-role mapping and language neutrality.

---

# Ambiguity classes corrected

## 1. Accepted-at-the-time workflow decisions looked current
Old MASTER-centric, five-role and single-triptych realizations remain traceable decisions/history but are explicitly superseded in `00_SYSTEM/DECISIONS/INDEX.md`.

## 2. Root-level long MASTER files could win by search/length
Misleading full prompt files were converted to provenance stubs while full historical content remains in Git history, including:
- Continuous On-Location v1.1;
- v1.2 generator-shot;
- v1.2 Magnific-safe;
- trousers v1.3/v1.4;
- MASTER+SHOT/current-shot integration notes;
- old case-specific PRODUCT build material.

`06_PATTERNS/PROMPT_PATTERN_REGISTRY.md` was also corrected: old v1.2 is no longer marked `active`.

## 3. Mutable SKU truth existed outside CASE
Historical PRODUCT truth manifests duplicated current trousers truth and one contained a superseded drawstring statement.

Correction:
- `CASE.md` is sole mutable SKU owner;
- old truth manifests are provenance stubs;
- experiments may freeze a case snapshot but do not create a second current truth owner.

## 4. Semantic categories leaked into physical graph design
Conceptual dimensions such as construction, fit, material and detail had started to imply separate physical artifacts/nodes.

Correction under `DEC-20260827-014`:
- conceptual category = information/coverage dimension;
- physical split requires concrete functional/evidence justification;
- same owner + authority + lifecycle + consumer -> merge by default.

## 5. PRODUCT target and corrections were unnecessarily split
`PRODUCT_TARGET + PRODUCT_CLARIFICATIONS` had no durable authority/lifecycle boundary.

Correction:
- current text-side candidate = one `PRODUCT_SPEC`;
- it may be minimal or enriched with verified SKU facts;
- PRODUCT_BUILD/runtime separately owns current task/output format.

## 6. Per-image role maps were becoming an implicit default
Official Google examples support explicit roles when multiple images have distinct intended functions. Earlier Banan research over-generalized that into one-role-per-reference guidance.

Correction:
- same-PRODUCT images -> joint evidence first when no concrete conflict exists;
- per-image role/local precedence -> only for different authorities, genuine ambiguity/conflict or measured benefit;
- affected reference-role/product-presentation research was converted to historical/bounded provenance.

## 7. Old PRODUCT experiments encoded obsolete topology
`EXP-004`, `EXP-006` and `EXP-007` still assumed combinations of MASTER, separate truth manifests, predeclared physical roles or explicit per-image role maps.

Correction:
- those plans are now explicitly DEFERRED/HISTORICAL;
- current experiment sequence is owned by `EXP-009` observation + `EXP-010` PRODUCT_SPEC complement test.

## 8. Research backlog had become a second current-state owner
It called UI/binding work an `ACTIVE P2 blocker`, routed to old experiments and described separate role-labelled references as the strongest PRODUCT hypothesis.

Correction:
- `RESEARCH_BACKLOG.md` is now open questions only;
- UNKNOWN is not a blanket blocker;
- current architecture/next action remain in PROJECT_CARD + CASE.

## 9. SOURCE_REGISTRY mixed source facts with architecture recommendations
The registry contained correct source material but also stale “required next” assumptions and current-manifest language.

Correction:
- registry now catalogs sources + applicability boundaries only;
- current research needs are phrased as questions;
- mutable SKU truth remains outside the registry;
- DeepMind multilingual/short-vs-detailed prompt guidance is explicitly recorded.

## 10. Knowledge shells contained stale current candidates
`05_KNOWLEDGE/PROMPT_FRAMING.md` still called MASTER + CURRENT SHOT a high-priority candidate; reference semantics lacked the current split gate.

Correction:
- MASTER topologies are historical unless explicitly selected;
- current preparation hypothesis and PRODUCT_SPEC boundary are reflected in the shells;
- one-role-one-image/fixed reference count are not promoted.

## 11. English became an accidental default
Accepted CHARACTER prompts are English because those exact wordings were tested, not because English was proven superior.

Correction:
- no project-wide English default;
- prompt language is chosen for clarity/task needs;
- matched tests keep language fixed unless language itself is the variable;
- Russian-vs-English performance remains experiment-required if it ever becomes material.

## 12. Seed semantics were overstated
Generic Spaces documentation exposes Seed as model-dependent; this does not establish Nano Banana Pro-specific availability in the user's current inspector.

Correction:
- exact Nano Banana Pro Seed availability in current Spaces = `UNKNOWN` until observed;
- this unknown does not block unrelated PRODUCT work.

## 13. Canonical Project Instructions exceeded the intended safety margin
After the first PRODUCT architecture pass, `runtime/REBUILD_ORCHESTRATOR_INSTRUCTIONS.md` was 9673 UTF-8 bytes, inconsistent with the observed <=8000-character product limit and the requirement to leave margin.

Correction:
- instructions were compressed without removing startup/authority/split-gate/PRODUCT_SPEC/exact-surface/persistence/image-tool rules;
- GitHub contents API now reports **7498 UTF-8 bytes**;
- therefore character count is necessarily <=7498 and below the observed 8000-character limit.

---

# Current realized checkpoint

## CHARACTER
Closed for the current stage:

`CHARACTER_FACE_ANCHOR + CHARACTER_BODY_ANCHOR + CHARACTER_IDENTITY`

Do not reopen without a concrete downstream failure or explicit backlog resumption.

## PRODUCT
Current text/execution boundary:

`ALL RELEVANT PRODUCT VISUAL EVIDENCE + PRODUCT_SPEC -> ONE NARROW PRODUCT_BUILD TASK -> FIXED OUTPUT CONTRACT`

- `PRODUCT_SPEC` = textual PRODUCT/SKU truth needed by the current execution;
- PRODUCT visual inputs = high-bandwidth visual evidence;
- PRODUCT_BUILD = what artifact/result to make now;
- final persistent PRODUCT physical artifact/package = still OPEN and evidence-driven.

First same-PRODUCT unlabeled-input run:
- `OBS-20260827-015` / `EXP-009 Run 1` — qualitatively broadly promising; not formally scored.

Current next matched test:
- `EXP-20260827-010` — minimal vs enriched **single PRODUCT_SPEC**, with visuals/build contract/language held fixed.

---

# Remaining legitimate unknowns
- final minimum sufficient PRODUCT physical representation;
- marginal benefit of enriched PRODUCT_SPEC;
- exact point where same-PRODUCT sources need explicit role/local precedence;
- exact current Spaces Nano Banana Pro reference maximum/settings;
- Nano Banana Pro-specific Seed/inspector controls;
- direct Reference vs nested/resolved image mention propagation;
- Group multi-image output semantics;
- downstream benefit/failure modes of composite CHARACTER;
- matched benefit of SCHEME-002;
- useful downstream runtime detail;
- sequential degradation/branching behavior.

These are evidence questions, not repository ambiguity and not blanket blockers.

## Final audit result
A full repository tree inventory plus targeted review of current/hot/active and high-risk historical PRODUCT/prompt/reference files found **no known remaining current/hot/active contradiction in the audited contour**.

Cold decisions, migration files, empirical history and `legacy/` intentionally preserve obsolete/rejected ideas, but canonical routing/status prevents them from owning current execution.

Current project direction is now singular:

**truth/authority -> required information coverage -> minimum physical representation -> task-specific runtime -> QC/evidence**.

Proceed with `EXP-20260827-010`; add PRODUCT complexity only when a concrete information/control failure requires it.