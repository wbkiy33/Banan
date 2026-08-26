# PROGRESS

**Last updated:** 2026-08-26

## Overall

Current phase: `P2 Empirical intake`

## Phase status

| Phase | Status | Notes |
|---|---|---|
| P0 Bootstrap | COMPLETE | governance/runtime bootstrap established |
| P1 Legacy migration | COMPLETE | legacy freeze, audit, context extraction and refresh routing complete |
| P2 Empirical intake | IN PROGRESS | current trousers product truth now captured; product-first MASTER v1.3 is active candidate; reference behavior still requires controlled testing |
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
- `OBS-20260826-004` — current production surface = Magnific Spaces;
- `OBS-20260826-005` — Image Generator local prompt field supports simplified shot composition;
- `OBS-20260826-006` — resolved image-node mentions in MASTER create Magnific relations;
- `OBS-20260826-007` — current representative product is trousers/pants; real SKU-detail fidelity is priority #1;
- `OBS-20260826-008` — current trousers high-leverage details, user weighting and lower-cuff failure mode captured;
- `PRODUCT_TRUTH_MANIFEST_TROUSERS_CASE_001` — current case-specific product invariants and reject conditions captured;
- `EXP-20260826-001` — resolved Text mention survives source rename at UI binding/display level;
- `EXP-20260826-002` — duplicate naming characterized sufficiently for ordinary workflow;
- `EXP-20260826-003` — planned Reference-only vs Reference+image-mentions comparison;
- `EXP-20260826-004` — planned product truth reference-role / pack-size comparison;
- `EXP-20260826-005` — planned physical Reference-order sensitivity test;
- `EXP-20260826-006` — planned compact vs explicit product-preservation prompt-contract test;
- `EXP-20260826-007` — planned separate product references vs same-information contact sheet comparison.

## Current trousers truth

Case-specific record:
- `04_EXPERIMENTS/PRODUCT_TRUTH_MANIFEST_TROUSERS_CASE_001.md`

Current critical/major product truths include:
- black very wide-leg silhouette;
- elastic waistband with multiple horizontal stitch/seam rows;
- exactly two slightly angled side pockets;
- no back pockets;
- lower-leg volume normally overhangs and partly hides a narrower lower cuff/band;
- reject stereotypical exposed gathered jogger-cuff/tapered-jogger reinterpretation;
- preserve smooth black matte-to-low-sheen material character and soft/substantial drape.

Production simplifications are explicitly separated from physical product truth:
- visible drawstring/cord ends may be suppressed in ordinary series shots;
- small side tab label is non-gating.

## Narrow product-first research captured during P2

Records:
- `03_RESEARCH/NANO_BANANA_PRO_APPAREL_SKU_FIDELITY_20260826.md`
- `03_RESEARCH/NANO_BANANA_PRO_PRODUCT_REFERENCE_PRESENTATION_20260826.md`

Predefined QC:
- `04_EXPERIMENTS/PRODUCT_FIRST_APPAREL_QC_V0_1.md`

Current bounded findings remain:
- physical Image Generator `Reference` is the documented Spaces visual-guidance mechanism;
- official Google guidance supports multi-image garment/person composition, explicit critical-detail preservation and semantic role definition for references;
- separate clear product refs are the strongest current hypothesis-to-test, not a promoted rule;
- no fixed optimum reference count is established;
- exact Magnific Spaces Nano Banana Pro Reference cap/settings remain account-UI UNKNOWN;
- physical Reference order and resolved-image-mention benefit remain UNKNOWN pending controlled experiments.

No new apparel SKU OPERATIONAL_RULE was promoted.

## Current accepted decisions

- `DEC-20260826-001` — exact production surface = Magnific Spaces only;
- `DEC-20260826-002` — low-value namespace edge cases are not a general blocker;
- `DEC-20260826-003` — active workflow-to-test: resolved `@MASTER` in Image Generator local Prompt + shot text written there; no separate CURRENT_SHOT Text node;
- `DEC-20260826-004` — trousers/SKU detail fidelity is the primary optimization/QC target;
- `DEC-20260826-005` — active case-specific MASTER candidate = product-first trousers v1.3 while preserving DEC-003 topology.

## Active workflow candidate

```text
Visual truth images -> Image Generator / Reference

MASTER Text -> resolved @MASTER mention

Image Generator local Prompt:
@MASTER
КАДР
<shot-specific text>
```

Active MASTER:
- `06_PATTERNS/MASTER_CONTINUOUS_ON_LOCATION_V1_3_TROUSERS_PRODUCT_FIRST_CANDIDATE.md`

Historical/general comparison:
- `06_PATTERNS/MASTER_CONTINUOUS_ON_LOCATION_V1_2_GENERATOR_SHOT_CANDIDATE.md`
- `06_PATTERNS/MASTER_CONTINUOUS_ON_LOCATION_V1_1_CANDIDATE.md`

## Established exact-surface mechanics

- Text and Image Generator prompt surfaces support resolved `@mentions`;
- Image Generator has distinct Text Prompt and multiple-image Reference inputs;
- physical `Reference` is the documented image-guidance input;
- visible node names are workflow labels, not unique identifiers;
- resolved image-node mention and physical Reference are distinct mechanisms; equivalence/benefit is not established;
- Reference limits/settings are model-specific.

## Highest-value next question

Continue with the current trousers case:
1. capture exact current Nano Banana Pro Spaces model tooltip/inspector and Reference cap/settings;
2. choose the smallest non-redundant reference pack from the now-established product truth;
3. run `EXP-004` and `EXP-007` without mixing variables;
4. then test Reference-only vs Reference+mentions (`EXP-003`), order sensitivity (`EXP-005`) and prompt-contract variants (`EXP-006`) separately;
5. evaluate MASTER v1.3 only as a candidate under matched product-first QC.

## Still required before P2 gate

- representative successful/failed current cases;
- reference-count/reference-role behavior from actual product tests;
- separate-vs-contact-sheet behavior under actual SKU QC;
- sequential degradation cases/counterexamples;
- apparel transfer successes/failures;
- current confirmation/correction of relevant legacy flow;
- execution results sufficient to make captured product/reference conditions interpretable.

## Execution order

Finish P2 -> P3 fresh research -> P4 contradiction audit -> P5 controlled experiments -> P6 synthesis -> P7 final runtime/instructions.
