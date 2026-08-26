# PROGRESS

**Last updated:** 2026-08-26

## Overall

Current phase: `P2 Empirical intake`

## Phase status

| Phase | Status | Notes |
|---|---|---|
| P0 Bootstrap | COMPLETE | governance/runtime bootstrap established |
| P1 Legacy migration | COMPLETE | legacy freeze, audit, context extraction and refresh routing complete |
| P2 Empirical intake | IN PROGRESS | Magnific workflow clarified; active MASTER v1.2 candidate exists; product-first trousers/SKU evidence maps, QC and controlled experiment plans now captured |
| P3 Fresh research | NOT STARTED | only narrow exact-surface/product research performed during P2 blocker/current-priority resolution |
| P4 Contradiction audit | NOT STARTED | deferred |
| P5 Controlled experiments | NOT STARTED | candidates/plans only; no product-fidelity generation experiment executed yet |
| P6 Knowledge synthesis | NOT STARTED | placeholders only |
| P7 Runtime vNext | NOT STARTED | bootstrap runtime only |

## P1 gate

COMPLETE. No current vNext rule depends on uncatalogued legacy material; migrated legacy claims affecting vNext have explicit disposition/status.

## P2 captured evidence

- `OBS-20260825-001` — legacy generation/shortlist flow, needs retest;
- `OBS-20260825-002` — legacy post-generation fileflow, needs retest;
- `OBS-20260826-003` — earlier MASTER + CURRENT_SHOT intermittently useful;
- `OBS-20260826-004` — current production surface = Magnific Spaces; initial namespace concern;
- `OBS-20260826-005` — Image Generator local prompt field supports simplified shot composition;
- `OBS-20260826-006` — resolved image-node mentions in MASTER create Magnific relations;
- `OBS-20260826-007` — current representative product is trousers/pants; real SKU-detail fidelity is priority #1;
- `EXP-20260826-001` — resolved Text mention survives source rename at UI binding/display level;
- `EXP-20260826-002` — duplicate naming characterized sufficiently for ordinary workflow;
- `EXP-20260826-003` — planned Reference-only vs Reference+image-mentions comparison;
- `EXP-20260826-004` — planned product truth reference-role / pack-size comparison;
- `EXP-20260826-005` — planned physical Reference-order sensitivity test;
- `EXP-20260826-006` — planned compact vs explicit product-preservation prompt-contract test;
- `EXP-20260826-007` — planned separate product references vs same-information contact sheet comparison.

## Narrow product-first research captured during P2

Records:
- `03_RESEARCH/NANO_BANANA_PRO_APPAREL_SKU_FIDELITY_20260826.md`
- `03_RESEARCH/NANO_BANANA_PRO_PRODUCT_REFERENCE_PRESENTATION_20260826.md`

Predefined QC:
- `04_EXPERIMENTS/PRODUCT_FIRST_APPAREL_QC_V0_1.md`

Current bounded findings:
- physical Image Generator `Reference` is still the documented Spaces visual-guidance mechanism;
- Google model-level docs support multi-image garment/person composition and explicit high-fidelity critical-detail preservation prompting;
- Google Nano Banana Pro guidance explicitly recommends defining the semantic role of each uploaded reference;
- Google multimodal guidance recommends indexing separate images when referring to them and using clear, non-blurry, high-resolution source images;
- higher image-processing resolution improves identification of small/intricate details on Google model surfaces, but this control is not documented as exposed in Magnific Spaces;
- separate clear high-resolution product refs with prompt-side role assignment are therefore the strongest current **hypothesis-to-test**, not a promoted rule;
- no reviewed official source establishes a dense multi-panel garment contact sheet as the preferred SKU-fidelity representation;
- a contact sheet remains one image input and plausibly reduces per-detail salience/effective area; this is INFERENCE requiring `EXP-007`;
- prompt-side image labels/indexes have official evidence; embedded visual labels inside a contact sheet remain UNKNOWN;
- alternate product views/detail crops are supported as truth-documentation roles but are not yet proven optimal Nano Banana Pro inputs;
- fit/drape and pose-dependent folds must be evaluated separately from stable garment construction/SKU identity;
- no fixed optimum reference count is established;
- Google model-level docs, Magnific standalone, Magnific API and Magnific vendor guidance expose different cap/recommendation numbers and must remain surface/claim-type separated;
- exact Magnific Spaces Nano Banana Pro Reference cap and settings remain account-UI UNKNOWN;
- physical Reference order and resolved-image-mention benefit remain UNKNOWN pending controlled experiments.

No new apparel SKU OPERATIONAL_RULE was promoted.

## Current accepted decisions

- `DEC-20260826-001` — exact production surface = Magnific Spaces only;
- `DEC-20260826-002` — low-value namespace edge cases are not a general blocker;
- `DEC-20260826-003` — active workflow-to-test: one resolved `@MASTER` in Image Generator local Prompt + shot text written there; no separate CURRENT_SHOT Text node required;
- `DEC-20260826-004` — current representative case is product-first: trousers/SKU detail fidelity is primary QC/optimization target.

## Active workflow candidate

```text
Visual truth images -> Image Generator / Reference

MASTER Text contains stable series/reference/continuity rules.
Resolved @BASE / @MODEL_ID / @LOCATION image mentions may also be present;
their added value vs physical Reference alone remains UNKNOWN.

Image Generator local Prompt:
@MASTER
КАДР
<shot-specific text>
```

Active MASTER:
- `06_PATTERNS/MASTER_CONTINUOUS_ON_LOCATION_V1_2_GENERATOR_SHOT_CANDIDATE.md`

Historical comparison:
- `06_PATTERNS/MASTER_CONTINUOUS_ON_LOCATION_V1_1_CANDIDATE.md`

## Established exact-surface mechanics

- Text and Image Generator prompt surfaces support resolved `@mentions`;
- Image Generator has distinct Text Prompt and multiple-image Reference inputs;
- physical `Reference` is the documented image-guidance input;
- visible node names are workflow labels, not unique identifiers;
- resolved image-node mention and physical Reference are distinct mechanisms; equivalence/benefit is not established;
- Reference limits/settings are model-specific.

## Highest-value next question

Continue with **Nano Banana Pro product/SKU fidelity** using the current trousers case:
1. obtain/review authoritative trousers/SKU truth references and build the product truth manifest without inventing details;
2. capture the exact current Nano Banana Pro Spaces model tooltip/inspector and Reference cap/settings;
3. choose the smallest non-redundant product truth set from actual evidence;
4. run `EXP-20260826-004` for product reference-role/pack behavior and `EXP-20260826-007` for separate refs vs contact sheet without mixing variables;
5. then run `EXP-20260826-003` for Reference-only vs Reference+resolved mentions on a fixed product pack;
6. test order sensitivity (`EXP-005`) and prompt-contract framing (`EXP-006`) only as separate controlled variables.

Do not rewrite MASTER v1.2 from research hypotheses before matched evidence.

## Still required before P2 gate

- representative successful/failed current cases;
- reference-count/reference-role behavior from actual product tests;
- separate-vs-contact-sheet behavior under actual SKU QC;
- sequential degradation cases/counterexamples;
- apparel transfer successes/failures;
- current confirmation/correction of relevant legacy flow;
- execution results for at least the foundational/current product experiment candidates sufficient to make captured conditions interpretable.

## Execution order

Finish P2 -> P3 fresh research -> P4 contradiction audit -> P5 controlled experiments -> P6 synthesis -> P7 final runtime/instructions.
