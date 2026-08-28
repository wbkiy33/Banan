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

First minimum-sufficient runtime baseline is accepted for production testing. Exact baseline:

```text
Используй @CHARACTER_BODY_ANCHOR как неизменную основу тела и трёх полноразмерных видов.

Одновременно одень этого персонажа в:
- точные брюки из @FASHION_PRODUCT;
- верх из @TOP_REF;
- обувь из @FOOTWEAR_REF.

Полностью замени нейтральную подготовительную одежду из @CHARACTER_BODY_ANCHOR на указанный комплект.

Сохрани то же тело: его рост, пропорции, телосложение и морфологию. Не изменяй тело под одежду — реалистично посади одежду на существующее тело.

@FASHION_PRODUCT является точным источником брюк. Сохрани тот же SKU: конструкцию, пропорции, экстремально широкий объём, силуэт и характер посадки. Не упрощай и не переосмысливай брюки как типовые спортивные штаны.

@TOP_REF определяет верх.
@FOOTWEAR_REF определяет обувь.
Эти референсы не должны изменять тело или конструкцию брюк.

Создай один фотореалистичный полноразмерный триптих:
СЛЕВА — FRONT.
ПО ЦЕНТРУ — 3/4.
СПРАВА — SIDE.

Во всех трёх видах покажи одно и то же тело и один и тот же полный комплект одежды.

Одежда должна физически правдоподобно сидеть на теле: правильная посадка, объём, драпировка, складки, перекрытия между вещами и взаимодействие брюк с обувью.

Сохрани одинаковый масштаб, кадрирование и положение персонажа во всех трёх панелях.

Чистый белый фон. Нейтральный студийный свет. Без текста, подписей, рамок и дополнительных объектов.
```

This is acceptance of the contour/runtime baseline, not acceptance of a generated `DRESSED_BODY_FIT` artifact and not evidence that the prompt is optimal.

---

# CURRENT USER-SELECTED WORKSTREAM — ENVIRONMENT / SPATIAL CONTROL

## Status
Fresh research and experiment design. **No physical ENVIRONMENT preparation contract is accepted yet.**

Current research synthesis:
- `03_RESEARCH/ENVIRONMENT_SPATIAL_CONTROL_20260828.md`.

## Requirement
ENVIRONMENT is a unique spatial-control contour. Do not copy CHARACTER/PRODUCT triptych topology or create a generated canonical environment artifact by default.

Input may be one or more arbitrary images of a physical space. People/transient objects may first be cleaned when necessary.

The goal is to learn the minimum-effort method that provides maximum useful control of the **same environment**, including where achievable:
- clean temporary people/objects;
- extend/outpaint left/right/up/down;
- crop/reframe;
- move closer/farther;
- change camera orientation;
- translate/navigate the camera through space;
- reveal previously unseen areas without unnecessarily redesigning the place;
- later integrate the accepted dressed character/face into that environment physically rather than as a foreground cutout over a background.

## Semantic boundary
ENVIRONMENT owns persistent physical-place truth:
- location identity;
- architecture/structural landmarks;
- material identity;
- stable spatial/scale relationships;
- explicitly required fixed scene elements.

ENVIRONMENT does not own current camera projection/framing or shot-specific lighting.

Source images are factual visual evidence. Cleaned plates, outpaints, novel views and reconstructed 3D scenes are derived working representations unless separately validated.

## Spatial-operation boundary
Do not collapse physically distinct operations into vague commands.

Examples:
- “zoom out” may mean canvas expansion, dolly backward, wider FoV, or crop/rescale;
- “move left” may mean reframe/pan, camera translation left, or camera yaw left.

Current experiment vocabulary only:
1. CLEAN;
2. CROP/REFRAME;
3. EXPAND/OUTPAINT;
4. FOV/OPTICAL FRAMING;
5. CAMERA ROTATION;
6. CAMERA TRANSLATION;
7. NOVEL-VIEW REVEAL;
8. SCENE-STATE EDIT;
9. SUBJECT INTEGRATION.

These are test dimensions, not mandatory physical nodes.

## Candidate paths — none accepted yet
A. raw/cleaned location references directly into Nano Banana / reference-native synthesis;
B. Magnific Spaces `Expand Image` + `Change Camera Angle` spatial edits;
C. adjacent Magnific `3D Scenes` as a navigable spatial representation;
D. hybrid: use Change Camera/3D Scenes only as target-camera/spatial scaffold, then Nano Banana Pro for final high-fidelity synthesis.

Branch D is currently a strong hypothesis, not an architecture decision.

## First experiment requirement
Use a real location with several overlapping photographs from different camera positions.

Hold one or more real views back as **ground truth**. Generate those target viewpoints from a smaller input subset and compare against the real held-out images.

Start with one input image. Add a second/third only if it carries nonredundant spatial truth and improves measured control/fidelity.

Baseline transformations should branch from authoritative source images rather than from prior generated views unless sequential behavior itself is being tested.

First comparisons:
- expand/outpaint;
- modest/medium/extreme horizontal camera change;
- vertical camera change;
- close/far framing;
- true camera-translation requests;
- 1 vs 2 vs 3 overlapping references;
- direct Nano Banana vs Spaces Change Camera vs 3D Scenes vs hybrid spatial scaffold.

## Subject-integration boundary
Do not optimize person insertion before establishing a spatial-control baseline.

Later subject-integration QC must include:
1. PRODUCT/SKU fidelity;
2. body/fit fidelity;
3. face identity where required;
4. scene-relative scale;
5. floor/surface contact;
6. perspective compatibility;
7. environment occlusion;
8. lighting/contact shadows;
9. depth/atmospheric/color integration.

A result that looks like a composited cutout fails even if the individual references are recognizable.

## Current work frontier
Build/select the held-out-view location benchmark and run the simplest single-source spatial-control tests first.

Do not yet create:
- an ENVIRONMENT triptych;
- a mandatory generated ENVIRONMENT image;
- a fixed reference-count rule;
- mandatory per-image location labels;
- a permanent 3D pipeline.

## Case precedence
This file overrides historical MASTERs, TEMP builds, previous prompt candidates, old product truth manifests and deprecated runtime snapshots for current mutable case truth.
