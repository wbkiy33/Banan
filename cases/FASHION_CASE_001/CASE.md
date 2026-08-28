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

## Domain requirement
ENVIRONMENT is a unique spatial-control contour. The input may contain any physical environment; the control method must not depend on scene-specific object names, architecture, landmarks or hand-authored descriptions.

Treat the incoming image as the **current camera view / current viewfinder** of one coherent physical environment.

The first objective is to determine the minimum scene-agnostic interface that lets the operator request another view of the same environment with maximum controllability and minimum prompt/input complexity.

Do not copy CHARACTER/PRODUCT triptych topology into this contour.

## Minimum operational representation
Current first hypothesis uses only:

1. **SOURCE_VIEW** — one incoming image connected as visual Reference; it is the current viewfinder and authoritative evidence for everything visibly present.
2. **VIEW_CONTROL** — one Text/Prompt instruction defining the requested change of view and preservation invariant.
3. **TARGET_VIEW** — generated output image.

Physical topology:

`SOURCE_VIEW + VIEW_CONTROL -> TARGET_VIEW`

Do not create separate nodes for translation, rotation, FoV, frame or scene description unless evidence later shows a concrete control benefit.

## Minimum viewfinder control model
The requested target view is fully described, at the current level, by three control groups:

### 1. CAMERA POSE
Position + orientation relative to SOURCE_VIEW.

Position changes:
- left / right;
- up / down;
- forward / backward.

Orientation changes:
- yaw left / right;
- pitch up / down;
- roll clockwise / counter-clockwise.

### 2. FIELD OF VIEW
- unchanged;
- wider;
- narrower.

Keep this concept distinct from moving the camera forward/backward.

### 3. OUTPUT FRAME
- aspect ratio/orientation;
- optional crop/reframe after projection.

Operationally, `CAMERA POSE + FOV + FRAME` is one target-view specification, not three required physical blocks.

## Generic preservation invariant
The VIEW_CONTROL prompt must be scene-agnostic and preserve the same environment without enumerating what the image contains.

Current minimum baseline wording:

```text
Используй входящее изображение как текущий вид камеры одного физически связного пространства.

Создай новый вид этого же пространства из указанной целевой конфигурации камеры.

Сохрани всё, что входящее изображение визуально устанавливает о самом пространстве: его идентичность, геометрию, материалы, масштаб и пространственные отношения. Не заменяй и не переосмысливай пространство как другое похожее место.

Если новая конфигурация камеры открывает области, которых не видно во входящем изображении, восстанови только необходимое продолжение пространства максимально согласованно с доступными визуальными данными.

TARGET VIEW:
[оператор указывает только требуемое изменение CAMERA POSE / FOV / FRAME]
```

This baseline is a production hypothesis, not yet an accepted optimal prompt.

## Operator rule
For each run, the operator changes only `TARGET VIEW` unless a concrete failure requires additional clarification.

Examples of valid scene-agnostic target instructions:
- move the camera backward; keep orientation, camera height and FoV unchanged;
- move the camera left; keep orientation and FoV unchanged;
- keep camera position fixed; yaw 30 degrees right; keep FoV unchanged;
- keep camera pose fixed; make FoV wider;
- move camera slightly backward and left, yaw slightly right, keep pitch/roll unchanged, use a slightly wider FoV, output portrait 4:5.

Do not mention scene contents merely to make the prompt longer or more specific. Add scene-specific disambiguation only after an observed failure shows that the visual reference alone is insufficient.

## Calibration boundary
An arbitrary single image does not establish absolute world coordinates, metric camera position or the original focal length.

Therefore:
- do not invent metres or exact camera coordinates without a scale/calibration source;
- rotation angles may be tested explicitly because they have an interpretable relative meaning;
- translation and FoV should initially be expressed as relative changes unless the available evidence supports stronger calibration;
- if future production requires metric navigation, that becomes a separate representation/evidence problem.

## Evidence boundary
A single 2D view contains factual evidence only for what is actually visible. New camera views may expose previously hidden/out-of-frame geometry that the model must infer.

Evaluate separately:
1. **view-control fidelity** — whether the requested camera pose/FoV/frame change was executed rather than conflated with another operation;
2. **environment fidelity** — whether established visible truth was preserved and newly inferred content remained coherent.

A plausible inferred continuation is not automatically promoted to factual ENVIRONMENT truth.

## 3D Scenes
Magnific 3D Scenes is **excluded from the current active test path** because initial user testing produced poor results.

Keep it only as research/provenance. Do not propose it as the current solution unless the user explicitly reopens that branch.

## Current work frontier
Test the universal `SOURCE_VIEW + VIEW_CONTROL -> TARGET_VIEW` interface on arbitrary environment images.

Primary question: can Nano Banana Pro reliably treat the input image as a current viewfinder and execute requested CAMERA POSE / FOV / FRAME changes while preserving the same environment, without scene-specific textual description?

Start with the minimum prompt above. Add complexity only to correct a concrete observed failure.

Do not yet create:
- ENVIRONMENT triptych;
- mandatory generated ENVIRONMENT artifact;
- scene-specific control vocabulary;
- fixed reference-count rule;
- permanent 3D pipeline;
- separate physical nodes for camera subcontrols.

## Case precedence
This file overrides historical MASTERs, TEMP builds, previous prompt candidates, old product truth manifests and deprecated runtime snapshots for current mutable case truth.
