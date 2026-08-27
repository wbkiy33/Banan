# RESEARCH_BACKLOG

**Status:** open research questions only; this file does not own current architecture, phase or case truth.

Current state comes from `runtime/PROJECT_CARD.md` + current `CASE.md`. Unknowns below are not blanket blockers.

## RQ-000 — Exact Magnific Spaces binding/surface semantics
Open exact-surface questions:
- Text `@mention` delete/recreate/copy/Page/Space/duplication behavior;
- rich Text serialization into Image Generator Prompt;
- image-node `@mention` vs physical `Reference` equivalence;
- multiple physical Reference ordering/serialization;
- exact current Nano Banana Pro `Reference Images` maximum and inspector controls;
- Nano Banana Pro-specific Seed availability in the user's current Spaces inspector.

Characterize only when material to a production decision.

## RQ-001 — Cross-surface discipline
Continue distinguishing Magnific Spaces, standalone Magnific Image Generator, Magnific API and Google/Gemini API/model guidance. Technical cap, vendor recommendation and task-specific optimum are different claims.

## RQ-002 — Reference semantics / physical representation
Current accepted packaging under `DEC-20260827-015`:
- CHARACTER visual artifacts are triptychs;
- PRODUCT visual artifacts are triptychs;
- current trousers use one accepted `FASHION_PRODUCT` = FRONT / 3/4 / SIDE.

Open evidence questions are now narrower:
- when multiple same-authority images work well as joint unlabeled evidence;
- when ambiguity/conflict/local precedence requires per-image role mapping;
- when PRODUCT needs an **additional triptych artifact** for another nonredundant information scale;
- separate images vs composite only when reference-budget/packaging pressure makes it material;
- reference order and mention-vs-Reference mechanics in exact Spaces.

Triptych packaging is a project requirement, not a research hypothesis here. Do not reopen it without a new architecture decision.

## RQ-003 — Runtime prompt / PRODUCT_SPEC detail
Current PRODUCT interface is accepted:

`visual evidence + PRODUCT_SPEC -> PRODUCT_BUILD -> FASHION_PRODUCT`

Optional/deferred evidence question:
Does an enriched `PRODUCT_SPEC` add measurable SKU fidelity over a minimal category-only spec under matched conditions?

Plan:
- `04_EXPERIMENTS/EXP-20260827-010_PRODUCT_SPEC_COMPLEMENT_TEST.md`.

This is not a production prerequisite.

Later optional questions:
- MINIMAL vs BOUNDED vs FULL CONTRACT runtime detail;
- targeted failure correction vs exhaustive invariant serialization;
- Russian vs English under a separate matched language test.

## RQ-004 — Sequential degradation
What degrades across repeated resynthesis/editing, under which stack/settings/source conditions, and when is returning to original/trusted truth preferable?

## RQ-005 — Trusted anchors / branching
When does a prepared/generated winner become trustworthy enough downstream, and when should downstream retain original truth sources?

Current CHARACTER and trousers `FASHION_PRODUCT` are accepted for production use, but broader transfer behavior remains evidence territory.

## RQ-006 — Apparel SKU fidelity
Current accepted preparation architecture:
- all relevant PRODUCT images may be used jointly;
- one `PRODUCT_SPEC` text authority;
- one `PRODUCT_BUILD` execution contract;
- visual PRODUCT artifact(s) are triptychs;
- current trousers use one accepted triptych;
- extra PRODUCT triptychs require nonredundant information/QC justification.

Open questions:
- which SKU types require more than one PRODUCT triptych;
- which information scale triggers an additional artifact;
- how much textual SKU detail adds real value once visual truth is strong;
- downstream SKU survival under pose/camera/environment changes.

## RQ-007 — Photography continuity
How should ENVIRONMENT and SERIES STYLE be prepared and how much shot/runtime detail is required while preserving accepted CHARACTER + PRODUCT truth?

## RQ-008 — Downstream validation
Use accepted `@FASHION_CHARACTER` + `@FASHION_PRODUCT` in downstream production and record concrete success/failure for:
- SKU preservation;
- person identity/body;
- pose/camera/lighting control;
- environment/series continuity;
- unnecessary prompt/reference expansion.

## Research discipline
Every item must end as supported fact, USER_OBSERVATION/EXPERIMENT_RESULT, candidate/hypothesis, UNKNOWN, or promoted rule through the normal gate.

Experiment plan ≠ result. Current case truth remains in `CASE.md`. Research does not create parallel current architecture.
