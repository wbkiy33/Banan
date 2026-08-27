# RESEARCH_BACKLOG

**Status:** open research questions only; this file does not own current architecture, phase or case truth.

Current state/next action comes from `runtime/PROJECT_CARD.md` + current `CASE.md`. Unknowns below are **not blanket blockers** unless a specific production/test question depends on them.

## RQ-000 — Exact Magnific Spaces binding/surface semantics
Open exact-surface questions:
- Text `@mention` delete/recreate/copy/Page/Space/duplication behavior;
- rich Text serialization into Image Generator Prompt;
- image-node `@mention` vs physical `Reference` equivalence;
- multiple physical Reference ordering/serialization;
- exact current Nano Banana Pro `Reference Images` maximum and inspector controls;
- Nano Banana Pro-specific Seed availability in the user's current Spaces inspector.

Known generic Spaces facts are in:
- `MAGNIFIC_SPACES_FOUNDATION_TEXT_REFERENCES_IMAGE_GENERATOR.md`;
- `MAGNIFIC_SPACES_CORE_INTEGRATION_CONTRACT.md`.

Characterize these when they affect a production decision; do not halt unrelated PRODUCT work.

## RQ-001 — Cross-surface discipline
Continue distinguishing:
- Magnific Spaces;
- standalone Magnific Image Generator;
- Magnific API;
- Google/Gemini API/model guidance.

Technical cap, vendor recommendation and task-specific optimum are different claims. Exact Spaces behavior takes precedence for the production stack.

## RQ-002 — Reference semantics / physical representation
Current question is **not** “how many role-labelled references should every authority have?”

Current questions:
- when multiple images of one authority work well as joint unlabeled evidence;
- when genuine ambiguity/conflict/local precedence requires explicit per-image role mapping;
- marginal SKU-fidelity benefit of an additional nonredundant PRODUCT source;
- when another information scale (detail/material/fit) warrants a physical split;
- separate images vs composite only when packaging/reference-budget pressure makes it material;
- reference order and mention-vs-Reference mechanics in exact Spaces.

Current architecture basis:
- `DEC-20260827-014`;
- `PRODUCT_MINIMUM_REPRESENTATION_AND_SPEC_INTERFACE_20260827.md`.

Do not promote one-role-one-image, fixed view sets or fixed reference counts.

## RQ-003 — Runtime prompt / PRODUCT_SPEC detail
Current active PRODUCT question:
Does an enriched single `PRODUCT_SPEC` add useful SKU fidelity over a minimal category-only `PRODUCT_SPEC` when visual evidence and PRODUCT_BUILD stay fixed?

Current plan:
- `04_EXPERIMENTS/EXP-20260827-010_PRODUCT_SPEC_COMPLEMENT_TEST.md`.

Later questions, only when needed:
- MINIMAL vs BOUNDED vs FULL CONTRACT prompt detail;
- targeted failure correction vs exhaustive invariant serialization;
- Russian vs English under a separate matched language test.

Prompt language and verbosity remain experimental variables, not defaults.

## RQ-004 — Sequential degradation
What actually degrades across repeated generative resynthesis/editing, under which stack/settings/source conditions, and when is returning to an original/trusted anchor preferable?

Do not attribute one universal cause before matched evidence.

## RQ-005 — Trusted anchors / branching
When does a prepared/generated winner become trustworthy enough to serve downstream, and when should downstream work retain or return to original truth sources?

Acceptance requires source-QC; aesthetic quality alone is insufficient.

## RQ-006 — Apparel SKU fidelity — ACTIVE PRODUCT TRACK
Current PRODUCT design goal:
**minimum necessary representation for maximum useful exact-SKU fidelity and controllability.**

Current evidence:
- visual References are first-class product evidence;
- first unlabeled same-PRODUCT fusion run was qualitatively good enough to continue the simple approach (`OBS-20260827-015`);
- current text-side candidate is one `PRODUCT_SPEC`;
- PRODUCT_BUILD owns current artifact/output presentation;
- construction / cut / worn-fit envelope / material / detail are information-coverage dimensions, not mandatory physical nodes;
- exact folds are pose/body/contact dependent and normally regenerated;
- exact reference count/order and final PRODUCT physical artifact remain UNKNOWN.

Current research:
- `NANO_BANANA_PRO_APPAREL_SKU_FIDELITY_20260826.md`;
- `PRODUCT_MINIMUM_REPRESENTATION_AND_SPEC_INTERFACE_20260827.md`.

Historical reference-presentation studies/plans may be consulted only for provenance; they do not own the current topology.

## RQ-007 — Photography continuity
How should persistent photographic language, environment truth and variable pose/camera/lighting be represented with minimum unnecessary coupling?

Current semantic architecture is already owned by `DEC-20260827-012`; this RQ is for evidence/realization details, not for inventing a parallel ontology.

## RQ-008 — Downstream validation of prepared authorities
After PRODUCT is accepted, test whether current CHARACTER + PRODUCT inputs preserve:
- exact SKU;
- person identity/body;
- requested pose/camera/lighting;
- environment/series continuity;
without unnecessary prompt/reference expansion.

## Research discipline
Every item must end as one of:
- supported bounded fact;
- USER_OBSERVATION / EXPERIMENT_RESULT;
- current candidate/hypothesis;
- UNKNOWN / further experiment;
- promoted OPERATIONAL_RULE through the normal gate.

Experiment plan ≠ result. Current case truth remains in `CASE.md`. Do not create parallel mutable truth manifests or turn research inventories into runtime requirements.