# PROGRESS

**Last updated:** 2026-08-26

## Overall

Current phase: `P2 Empirical intake`

## Phase status

| Phase | Status | Notes |
|---|---|---|
| P0 Bootstrap | COMPLETE | governance/runtime bootstrap established |
| P1 Legacy migration | COMPLETE | legacy freeze, audit, context extraction and refresh routing complete |
| P2 Empirical intake | IN PROGRESS | Magnific workflow clarified; active MASTER v1.2 candidate exists; current focus shifts to trousers/SKU fidelity |
| P3 Fresh research | NOT STARTED | only narrow exact-surface research performed during P2 blocker resolution |
| P4 Contradiction audit | NOT STARTED | deferred |
| P5 Controlled experiments | NOT STARTED | candidates/plans only |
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
- `EXP-20260826-003` — planned Reference-only vs Reference+image-mentions comparison.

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
1. establish authoritative trousers/SKU truth and exact product-defining details from evidence;
2. define product-first QC before generation experiments;
3. determine which reference views/detail crops/count/roles best preserve those details;
4. determine whether `Reference` only vs `Reference + resolved image mentions` changes product-role fidelity (`EXP-20260826-003`);
5. freeze exact current Nano Banana Pro Spaces controls/settings where required for controlled tests.

Do not invent garment details or promote a fixed reference count/workflow before evidence.

## Still required before P2 gate

- representative successful/failed current cases;
- reference-count/reference-role behavior;
- sequential degradation cases/counterexamples;
- apparel transfer successes/failures;
- current confirmation/correction of relevant legacy flow;
- experiment candidates with predefined QC.

## Execution order

Finish P2 -> P3 fresh research -> P4 contradiction audit -> P5 controlled experiments -> P6 synthesis -> P7 final runtime/instructions.
