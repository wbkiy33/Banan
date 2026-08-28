# FASHION_CASE_001 — CURRENT CASE STATE

**Status:** ACTIVE  
**Updated:** 2026-08-28  
**Role:** sole owner of mutable case-specific production truth.

## Objective and priority
Build a repeatable Magnific Spaces + Nano Banana Pro fashion workflow preserving exact PRODUCT/SKU truth, exact CHARACTER identity/body truth, environment truth and photographic continuity.

Priority order:
1. PRODUCT/SKU fidelity;
2. CHARACTER/body fidelity where active;
3. task-specific control;
4. photographic coherence/continuity.

Aesthetic success does not compensate for a gating factual-authority failure.

## Current architecture pointers
Semantic architecture:
- `06_PATTERNS/active/FASHION_CONTROL_ARCHITECTURE_V0_2.md`.

Current preparation contracts:
- `06_PATTERNS/active/PERSISTENT_AUTHORITY_ARTIFACT_PREPARATION.md`;
- `06_PATTERNS/active/FASHION_PRODUCT_TRIPTYCH_PREPARATION.md`;
- `06_PATTERNS/active/FASHION_DRESSED_BODY_FIT_PREPARATION.md`.

Controlling decisions:
- `DEC-20260827-013` — CHARACTER package;
- `DEC-20260827-014` — semantic authority vs physical split + one `PRODUCT_SPEC`;
- `DEC-20260827-015` — CHARACTER/PRODUCT triptych packaging + current trousers PRODUCT acceptance;
- `DEC-20260827-016` — derived `DRESSED_BODY_FIT`, task-value input selection and one-pass outfit assembly.

Do not reconstruct current truth from historical MASTERs/TEMP/legacy files.

---

# PRODUCT — ACCEPTED CURRENT PACKAGE

Product: supplied black very-wide sports trousers.

Stable case-specific PRODUCT truth:
- extreme very-wide leg volume; do not collapse to ordinary joggers;
- elastic multi-channel waistband;
- exactly two side-entry/slightly angled pockets;
- no back pockets;
- no drawstring/cord, eyelets, grommets or tips;
- separate plain lower cuff/band;
- main leg is much wider than the cuff and normally hangs/blouses over it;
- do not reinterpret the bottom as a stereotypical gathered elastic jogger casing;
- small side tag is lower-priority detail.

Current `PRODUCT_SPEC`:

```text
Предмет: брюки.

Чёрные очень широкие спортивные брюки с экстремально большим объёмом штанин.

Эластичный многоканальный пояс.

Ровно два боковых входных слегка наклонных кармана. Задних карманов нет.

Шнурка нет. Нет отверстий, люверсов, наконечников и другой фурнитуры для шнурка.

Низ каждой штанины заканчивается отдельной простой нижней манжетой/лентой. Это не типичная собранная манжета джоггеров.

Основная штанина значительно шире нижней манжеты и обычно своим объёмом нависает над ней и частично её скрывает.

Нужно сохранить именно этот объём, посадку и характер формы, а не упрощать предмет до типовых чёрных спортивных штанов.

Небольшая боковая бирка — второстепенная деталь.
```

Accepted interface:

`ALL RELEVANT PRODUCT VISUAL EVIDENCE + PRODUCT_SPEC -> PRODUCT_BUILD -> FASHION_PRODUCT`

`PRODUCT_BUILD` is reusable and owned by `06_PATTERNS/active/FASHION_PRODUCT_TRIPTYCH_PREPARATION.md`; do not duplicate its full prompt here.

Current `FASHION_PRODUCT`:
- ACCEPTED for downstream work;
- exactly one triptych;
- FRONT / 3/4 / SIDE;
- same exact trousers in all panels;
- white neutral preparation packaging.

Do not reopen current PRODUCT preparation without a concrete downstream failure or explicit new SKU task.

---

# CHARACTER — ACCEPTED CURRENT PACKAGE

Current semantic CHARACTER:

`CHARACTER_FACE_ANCHOR + CHARACTER_BODY_ANCHOR + CHARACTER_IDENTITY`

- `CHARACTER_FACE_ANCHOR`: accepted portrait triptych, FRONT / 3/4 / PROFILE; face/head/skin/hair authority.
- `CHARACTER_BODY_ANCHOR`: accepted full-body triptych, FRONT / 3/4 / SIDE; body morphology/proportions/build authority.
- `CHARACTER_IDENTITY`: accepted binder/conflict policy; exact reusable wording lives in the active preparation contract.

`@FASHION_CHARACTER`: ACCEPTED for downstream testing.

Current limitation: rear/back character truth remains underconstrained.

Do not reopen CHARACTER preparation without a concrete downstream failure, explicit new character task or backlog resumption.

---

# DRESSED_BODY_FIT — ACCEPTED CONTOUR, OUTPUT NOT YET ACCEPTED

Canonical contract:
- `06_PATTERNS/active/FASHION_DRESSED_BODY_FIT_PREPARATION.md`.

Accepted compiler:

`CHARACTER_BODY_ANCHOR + FASHION_PRODUCT + REQUIRED SUPPORTING OUTFIT REFERENCES -> ONE DRESSED_BODY_FIT GENERATION`

Purpose: derive full-body garment-on-body FIT truth, not final face identity or final scene.

Default excluded from this preparation contour:
- FACE authority;
- ENVIRONMENT;
- SERIES STYLE;
- final-shot complexity.

One-pass assembly is accepted for current production: add required trousers/top/footwear together where practical instead of sequentially regenerating the dressed body.

Primary QC:
1. exact trousers/SKU;
2. correct trousers fit/volume/drape;
3. accepted body morphology/proportions;
4. supporting outfit fidelity;
5. garment/body physical coherence;
6. three-view coherence/photorealism.

Face resemblance is not a gating QC dimension for this preparation artifact.

First minimum-sufficient runtime baseline is accepted for production testing and is owned by the canonical reusable contract/current Git history. This is acceptance of the contour/runtime baseline, not acceptance of a generated `DRESSED_BODY_FIT` artifact and not evidence that the prompt is optimal.

---

# CURRENT USER-SELECTED WORKSTREAM — ENVIRONMENT / VIEWFINDER CONTROL

## Status
Fresh research and controlled production testing. **No physical ENVIRONMENT preparation contract is accepted yet.**

Research/provenance:
- `03_RESEARCH/ENVIRONMENT_SPATIAL_CONTROL_20260828.md`.

## Current requirement
Treat an incoming location image as the **current viewfinder image**: one camera-dependent view into a physical space.

The immediate task is not general scene editing and not subject insertion. First determine the minimum control model that lets the operator intentionally change that view while preserving the identity and coherent structure of the same environment.

Current test image: supplied red/white parking-garage interior.

## Active viewfinder model
For current testing, use the minimum complete perspective-camera control set:

1. **CAMERA TRANSLATION — 3 DoF**
   - left / right;
   - up / down;
   - forward / backward.

2. **CAMERA ROTATION — 3 DoF**
   - yaw: look left / right;
   - pitch: look up / down;
   - roll: rotate horizon/viewfinder clockwise / counter-clockwise.

3. **FIELD OF VIEW / FOCAL BEHAVIOR — 1 control**
   - wider / narrower field of view while distinguishing this from camera translation.

4. **FRAME — output boundary**
   - aspect ratio / orientation and, when needed, crop/reframe inside the projected image.

Operational shorthand:

`MOVE + LOOK + LENS/FOV + FRAME -> TARGET VIEW`

This is an execution/test vocabulary, not four mandatory nodes and not a new semantic authority layer.

The supplied image is the zero/baseline view. Camera operations are specified as deltas relative to that view unless a later representation provides an absolute coordinate system.

## Critical distinction
Do not use ambiguous commands such as “отдалиться” without specifying the intended physical operation.

Examples:
- camera backward = translation; perspective/parallax may change;
- wider FoV = camera position stays fixed, viewing cone changes;
- crop/scale = no new scene geometry;
- yaw left = rotate camera left;
- translate left = move camera left and reveal parallax/occluded content.

Previously listed CLEAN / OUTPAINT / SCENE-STATE / SUBJECT-INTEGRATION operations are not part of this first viewfinder-control minimum. They may be tested later as separate tasks when needed.

## Evidence boundary
A single 2D view does not contain factual evidence for geometry hidden behind columns, outside the frame or behind the camera. When camera movement exposes such regions, Nano Banana must infer/reconstruct them.

Therefore evaluate two things separately:
1. **control fidelity** — did the requested camera/view change occur correctly?;
2. **environment fidelity** — did the same location remain coherent without unnecessary redesign?

A plausible unseen continuation is not automatically promoted to factual ENVIRONMENT truth.

## 3D Scenes
Magnific 3D Scenes is **excluded from the current test program** because initial user testing produced poor results.

Keep it only as adjacent research/provenance. Do not propose or use it as the current solution unless the user explicitly reopens that branch later.

## First practical test sequence
Use the same supplied parking-garage image as the baseline for every first-order test. Do not chain generated outputs.

Test one variable family at a time:
1. translation backward / forward;
2. translation left / right;
3. translation up / down;
4. yaw left / right;
5. pitch up / down;
6. roll;
7. wider / narrower FoV;
8. frame/aspect change.

Start with modest changes, then increase amplitude only after the operation is correctly understood and the environment remains coherent.

Do not yet add CHARACTER, PRODUCT, cleaning, scene-state editing or other unrelated objectives.

## Current work frontier
Design the smallest prompt/control commands for the baseline parking-garage image and test whether Nano Banana Pro can independently execute `MOVE`, `LOOK`, `LENS/FOV` and `FRAME` without conflating them or redesigning the environment.

Only after this minimum viewfinder control is characterized should the project decide whether additional representations or operations are needed.

## Case precedence
This file overrides historical MASTERs, TEMP builds, previous prompt candidates, old product truth manifests and deprecated runtime snapshots for current mutable case truth.
