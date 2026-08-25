# EMPIRICAL INBOX

**Status:** P2 active intake

Сюда временно записываются сырые замечания пользователя до структурирования.

Не редактировать смысл пользовательского наблюдения ради согласования с текущей теорией.

## Already known from repository — do not ask user to repeat as baseline facts

Two legacy-derived records already exist in `USER_OBSERVATIONS.md`:
- `OBS-20260825-001` — legacy generation/shortlist flow; `needs-retest`;
- `OBS-20260825-002` — legacy post-generation fileflow; `needs-retest`.

They may be confirmed, corrected or deprecated by current user input, but they are not substitutes for current observations.

## Current P2 intake queue

The user may answer freely and out of order. Normalize into structured OBS records after each meaningful report.

### Q1 — Recent MASTER + CURRENT SHOT case
Need one or more current examples containing, when available:
- task and exact Freepik surface;
- what content was stable MASTER vs variable CURRENT SHOT;
- reference images and their roles/count;
- prompt structure or exact prompt if available;
- observed result and what specifically improved/degraded;
- comparison against monolithic/previous framing if one exists;
- repeatability/frequency;
- known confounders;
- user confidence in the observation.

Do not assume this pattern is validated merely because a useful result exists.

### Q2 — Sequential degradation
Capture concrete chains where repeated generation/edit/resynthesis made the image more synthetic/plastic or otherwise degraded fidelity:
- starting anchor;
- sequence of passes;
- which pass first showed degradation;
- what changed (skin, cloth, texture, geometry, light, identity, etc.);
- whether branch-from-anchor or local edit behaved differently;
- counterexamples where repeated passes did not degrade.

Separate observation from causal explanation.

### Q3 — Reference count and role behavior
Capture cases involving 1 / 2 / 3 / 4+ refs where possible:
- exact roles;
- whether refs were original truth, generated anchors, crops, person/location refs;
- what improved or conflicted;
- whether more refs helped, saturated or harmed control;
- surface/model/settings if known.

No fixed optimum is assumed.

### Q4 — Apparel transfer successes/failures
Capture representative person/mannequin/location transfer cases:
- source garment/SKU truth inputs;
- target person/mannequin/location inputs;
- direct transfer vs staged chain;
- fidelity result by garment dimensions;
- person/scene continuity result;
- failure details and repair attempts;
- whether result was reproducible.

### Q5 — Reconfirm or correct legacy production flow
Only after/alongside current cases, determine whether `OBS-20260825-001` and `OBS-20260825-002` are still accurate, partially accurate or obsolete.

## P2 completion condition

P2 does not close until major recurring practices/failures are represented as structured USER_OBSERVATION records with conditions, known unknowns, and experiment candidates where needed.
