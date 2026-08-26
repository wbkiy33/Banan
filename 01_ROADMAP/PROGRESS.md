# PROGRESS

**Last updated:** 2026-08-26

## Overall

Current phase: `P2 Empirical intake`

## Phase status

| Phase | Status | Notes |
|---|---|---|
| P0 Bootstrap | COMPLETE | Architecture, governance, roadmap, domain shells and bootstrap runtime established |
| P1 Legacy migration | COMPLETE | Nine available legacy files frozen; integrity, missing-reference decisions, claim-level audit, context extraction, contradiction inventory and P3 refresh routing complete |
| P2 Empirical intake | IN PROGRESS | Current MASTER experience captured; Magnific core Text/Reference/Image Generator mechanics defined; generator-local shot composition is now a candidate workflow branch |
| P3 Fresh research | NOT STARTED | General P3 not started; narrow current-surface research during P2 resolved immediate integration questions |
| P4 Contradiction audit | NOT STARTED | P1 contradiction/authority inventory exists; full audit deferred |
| P5 Controlled experiments | NOT STARTED | provisional candidate families only; prompt-composition/reference-role comparisons will start after current Nano Banana Pro Spaces settings are frozen |
| P6 Knowledge synthesis | NOT STARTED | placeholders only |
| P7 Runtime vNext | NOT STARTED | bootstrap runtime only; final Instructions not yet written |

## P1 gate result

P1 is COMPLETE. Gate evidence remains unchanged and exit criterion remains satisfied.

## P2 current work

Required by `MASTER_PLAN.md` / `REBUILD_PROTOCOL.md`:
- conduct structured current production interview;
- capture recent MASTER + shot experience;
- capture sequential degradation observations;
- capture reference-count/reference-role observations;
- capture successful/failed apparel transfer patterns;
- separate observations from interpretations;
- create experiment candidates.

Captured for P2:
- `OBS-20260825-001` legacy generation/shortlist flow — `needs-retest`;
- `OBS-20260825-002` legacy post-generation fileflow — `needs-retest`;
- `OBS-20260826-003` direct current report: role-separated MASTER + CURRENT_SHOT intermittently produces useful continuous on-location fashion-shoot outputs;
- `OBS-20260826-004` current Magnific Spaces UI/surface report and initial namespace concern;
- `OBS-20260826-005` current Image Generator card exposes a local Prompt field; user proposes moving shot-specific text there and dropping the separate CURRENT_SHOT node;
- `EXP-20260826-001` resolved Text mention survives source rename at UI binding/display level;
- `EXP-20260826-002` standard Duplicate auto-suffixes the copy; exact duplicate visible names are manually allowed.

## Magnific core integration — current state

Accepted decisions:
- `DEC-20260826-001` — exact production surface is Magnific Spaces and exact-surface facts must not be imported from other Magnific/API surfaces;
- `DEC-20260826-002` — namespace edge cases are no longer a general blocker; focus advances to the core Text/Reference/Image Generator contract.

Proposed workflow decision:
- `DEC-20260826-003` — for ordinary single-generator use, keep MASTER as an independent Text node and compose the generator's local Prompt as one resolved `@MASTER` mention plus the current shot text. This avoids assuming undocumented merge behavior between a connected Prompt input and simultaneous local card text. Not yet accepted/validated.

Current technical contract:
- `03_RESEARCH/MAGNIFIC_SPACES_CORE_INTEGRATION_CONTRACT.md`.

Current pattern comparison:
- `06_PATTERNS/MASTER_PLUS_SHOT.md` now tracks two candidates:
  - A: separate CURRENT_SHOT Text -> resolved mention inside MASTER -> Prompt input;
  - B: local Image Generator Prompt contains one resolved `@MASTER` mention + current shot text.

Established exact-surface mechanics:
- Text is a source node with dynamic resolved `@mentions`;
- Image Generator has a local Prompt field supporting `@mentions`;
- Image Generator also exposes a Text Prompt input and a distinct multiple-image Reference input;
- official docs describe direct card prompt authoring or connected Text/Assistant prompt authoring, but reviewed docs do not establish additive merge semantics if both are populated;
- `Reference Images` maximum and many controls are model-specific and must be read from the current Nano Banana Pro Spaces UI;
- visible node names are workflow labels, not unique technical identifiers.

## Highest-value unresolved technical questions

1. exact Nano Banana Pro model feature tags/settings in the user's current Magnific Spaces account, especially Reference Images max, resolution, Seed, Smart Prompt, Negative Prompt, Image Prompt Strength/Guidance Scale or equivalents;
2. how multiple connected visual Reference images are associated with semantic roles such as BASE / MODEL_ID / LOCATION;
3. whether candidate A or B gives better operational reproducibility and/or image fidelity under matched conditions;
4. then, under a frozen topology, whether the current MASTER architecture actually improves continuity/fidelity across successful and failed shots.

## Still required before P2 gate

1. capture current Nano Banana Pro model-selector tooltip/feature tags and exposed generator settings/ports;
2. capture representative successful and failed MASTER + shot cases under the frozen Magnific topology;
3. capture reference-count/reference-role behavior across representative runs;
4. capture sequential degradation cases and counterexamples;
5. capture representative apparel transfer successes/failures;
6. current confirmation/correction of legacy production flow where relevant;
7. create controlled experiment candidates from the observed recurring patterns/failures.

## Bootstrap gate

P0 remains closed. Structural changes require `00_SYSTEM/CHANGE_CONTROL.md`.

## Next execution order

1. freeze exact Nano Banana Pro Spaces generator settings and continue P2 empirical intake under the known topology;
2. P3 fresh research sequentially by exact current-surface/domain need;
3. P4 contradiction audit;
4. P5 controlled experiments;
5. P6 synthesis;
6. P7 final runtime and ChatGPT Project Instructions.

## Rule

Update this file whenever a phase gate is crossed or material phase evidence changes. Detailed evidence belongs in its domain folders, not here.
