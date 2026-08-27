# Banan — Repository clarity audit 2026-08-27

**Status:** AUDIT UPDATED THROUGH PRODUCT INTERFACE PASS  
**Scope:** current-vs-history clarity, authority/physical representation, PRODUCT preparation/prompting  
**Phase:** does not change phase; `01_ROADMAP/PROGRESS.md` remains phase owner

## Purpose
Ensure a new operator can recover one unambiguous current Banan state without reviving superseded MASTERs, fixed reference maps, conflicting SKU truth, unnecessary physical nodes or unsupported prompt-language assumptions.

Git history preserves prior wording; the working tree should expose current authority clearly.

---

## Current authority model
- phase/gate -> `01_ROADMAP/PROGRESS.md`;
- compact state -> `runtime/PROJECT_CARD.md`;
- routing -> `runtime/SOURCE_INDEX.md`;
- mutable case truth -> `cases/FASHION_CASE_001/CASE.md`;
- reusable current candidates -> `06_PATTERNS/active/`;
- architecture lineage -> `00_SYSTEM/DECISIONS/INDEX.md`.

Historical MASTERs/TEMP builds/old manifests do not own current truth.

## Current controlling decisions
- `DEC-20260826-010` — single-owner/hot-layer state;
- `DEC-20260827-011` — knowledge/scheme/runtime boundary;
- `DEC-20260827-012` — SCHEME-002 persistent truth + shot state;
- `DEC-20260827-013` — accepted composite CHARACTER interface;
- `DEC-20260827-014` — minimum-sufficient physical split + consolidated PRODUCT_SPEC + language neutrality.

---

## Ambiguity classes corrected

### 1. Accepted-at-the-time workflow decisions looked current
Old MASTER-centric and five-role realizations remain historical only. Decision index now makes current lineage explicit.

### 2. Root-level long MASTER files could win by search/length
`06_PATTERNS/README.md` and the active working set define current selection. Especially misleading trousers v1.3/v1.4 full MASTERs were converted to provenance stubs; full content remains in Git history.

### 3. Mutable SKU truth existed outside CASE
Historical PRODUCT truth manifests duplicated current trousers truth and one contained a now-invalid internal-drawstring statement.

Correction:
- `CASE.md` is sole mutable SKU owner;
- old truth manifests are deprecated stubs;
- experiments freeze case truth at a run/commit point rather than creating another mutable owner.

### 4. Semantic categories leaked into physical graph design
Earlier reasoning could turn conceptual categories such as construction, fit, material and detail into assumed separate nodes/artifacts.

Correction under `DEC-20260827-014`:
- conceptual category = information/coverage dimension;
- physical split requires functional/evidence justification;
- same owner + authority + lifecycle + consumer -> merge by default.

### 5. PRODUCT target and corrections were unnecessarily split
A proposed `PRODUCT_TARGET + PRODUCT_CLARIFICATIONS` interface had no durable semantic/lifecycle boundary.

Correction:
- current text-side interface candidate is one `PRODUCT_SPEC`;
- it may be minimal or enriched;
- PRODUCT_BUILD/runtime separately owns output format/task.

### 6. Per-image role maps were becoming an implicit default
Google guidance for explicit roles is useful when different authorities/subjects conflict, but does not require one role per same-PRODUCT image.

Current exact-stack evidence includes a broadly promising first run using many heterogeneous unlabeled same-PRODUCT images.

Correction:
- joint same-authority evidence first;
- per-image role/precedence only for real ambiguity/conflict or measured benefit.

### 7. English became an accidental default
Existing accepted CHARACTER prompts are English because those wordings were tested, not because English was proven superior.

Fresh official review found no English-only requirement; Google DeepMind explicitly supports multilingual/localized prompting.

Correction:
- prompt language is task/operator chosen;
- no English-by-default quality rule;
- keep language fixed in matched tests when it is not the variable.

### 8. Seed semantics were overstated
Older wording inferred no useful seed control too broadly from adjacent interfaces.

Fresh Magnific Spaces documentation lists Seed as a **model-dependent** Image Generator control.

Correction:
- exact Nano Banana Pro Seed availability in the user's current Spaces inspector = `UNKNOWN` until observed;
- adjacent Google API absence/presence does not define Spaces;
- this unknown is not a blanket production blocker.

### 9. Foundational Spaces research still contained superseded MASTER topology
`MAGNIFIC_SPACES_CORE_INTEGRATION_CONTRACT.md` and `MAGNIFIC_SPACES_FOUNDATION_TEXT_REFERENCES_IMAGE_GENERATOR.md` were rewritten as architecture-neutral surface contracts. Old MASTER/CURRENT_SHOT topology remains only in Git history.

### 10. Old PRODUCT physical formats looked like current candidates
Historical FRONT/SIDE/REAR ghost-mannequin build, exactly-three-reference basis and one-image preparation baseline were converted to explicit provenance stubs.

Current PRODUCT physical representation remains OPEN.

---

## Current realized checkpoint

### CHARACTER
Closed for current stage:

`CHARACTER_FACE_ANCHOR + CHARACTER_BODY_ANCHOR + CHARACTER_IDENTITY`

Do not reopen without concrete downstream failure.

### PRODUCT
Text/control boundary is now clear:

`ALL RELEVANT PRODUCT VISUAL EVIDENCE + PRODUCT_SPEC -> ONE NARROW PRODUCT_BUILD TASK -> FIXED OUTPUT CONTRACT`

Physical final PRODUCT artifact/package remains under test.

First qualitative unlabeled-input run:
- `OBS-20260827-015` — broadly promising, not formally scored.

Next matched test:
- `EXP-20260827-010` — minimal vs enriched single PRODUCT_SPEC, fixed Russian language/visuals/build contract.

---

## Remaining legitimate unknowns
- final minimum sufficient PRODUCT physical representation;
- enriched PRODUCT_SPEC marginal benefit;
- exact point where same-PRODUCT sources need explicit roles;
- exact current Spaces reference maximum/settings;
- exact Nano Banana Pro Seed and other inspector controls;
- direct Reference vs nested/resolved image mention propagation;
- Group multi-image output semantics;
- downstream benefit of composite CHARACTER;
- SCHEME-002 matched benefit;
- useful downstream runtime detail.

These are legitimate evidence questions, not repository ambiguity and not blanket blockers.

## Audit result
Current hot-layer and active reusable semantics now have one consistent hierarchy:

**truth/authority -> required information coverage -> minimum physical representation -> task-specific runtime -> QC/evidence**.

The project should proceed by testing the smallest current PRODUCT representation and adding complexity only when a concrete information/control failure requires it.
