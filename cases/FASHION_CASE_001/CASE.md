# FASHION_CASE_001 — CURRENT CASE STATE

**Status:** ACTIVE  
**Updated:** 2026-08-27  
**Role:** sole owner of mutable case-specific production truth.

## Objective
Build a repeatable Magnific Spaces + Nano Banana Pro fashion workflow that preserves exact PRODUCT/SKU truth, exact CHARACTER identity/body truth, environment truth and photographic continuity.

**Priority #1:** apparel/SKU fidelity. A visually attractive result does not compensate for product redesign.

## Current scheme
Use SCHEME-002 v0.2 for reasoning:
- persistent truth: PRODUCT / CHARACTER / ENVIRONMENT / SERIES STYLE;
- shot state: POSE/ACTION / CAMERA/COMPOSITION / LIGHTING;
- execution: TASK + PRESERVATION/ALLOWED CHANGE + SUCCESS CRITERIA.

Controlling preparation decisions:
- `DEC-20260827-013` — CHARACTER package;
- `DEC-20260827-014` — semantic authority vs physical split + one `PRODUCT_SPEC`;
- `DEC-20260827-015` — accepted CHARACTER/PRODUCT triptych packaging + current `FASHION_PRODUCT`;
- `DEC-20260827-016` — derived `DRESSED_BODY_FIT`, task-value authority selection and one-pass outfit assembly.

Active preparation contracts:
- `06_PATTERNS/active/PERSISTENT_AUTHORITY_ARTIFACT_PREPARATION.md`;
- `06_PATTERNS/active/FASHION_PRODUCT_TRIPTYCH_PREPARATION.md`;
- `06_PATTERNS/active/FASHION_DRESSED_BODY_FIT_PREPARATION.md`.

---

# PRODUCT — CURRENT ACCEPTED PACKAGE

Product: supplied black very-wide sports trousers.

Stable PRODUCT truth:
- extreme very-wide leg volume; do not collapse to ordinary joggers;
- elastic multi-channel waistband;
- exactly two side-entry/slightly angled pockets;
- no back pockets;
- no drawstring/cord, eyelets, grommets or tips;
- separate plain lower cuff/band;
- main leg is much wider than the cuff and normally hangs/blouses over it;
- do not reinterpret the bottom as a stereotypical gathered elastic jogger casing;
- small side tag is lower-priority detail.

## Accepted PRODUCT interface

`ALL RELEVANT PRODUCT VISUAL EVIDENCE + PRODUCT_SPEC -> PRODUCT_BUILD -> FASHION_PRODUCT`

### `PRODUCT_SPEC` — Text
Role: one textual semantic source for **what exact PRODUCT/SKU this is**.

It owns PRODUCT facts only: identity/category, verified construction/design, proportions/silhouette/fit facts, material character where useful, verified absences and targeted disambiguation/corrections.

It does **not** own triptych layout, panel order, white background, framing, studio presentation or other output-format instructions.

Do not maintain permanent separate `PRODUCT_TARGET + PRODUCT_CLARIFICATIONS`; those facts belong to the same PRODUCT authority and are consolidated into `PRODUCT_SPEC`.

Current trousers `PRODUCT_SPEC`:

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

### `PRODUCT_BUILD` — Text / execution
Role: define **what standardized PRODUCT artifact to produce now** from all product visual evidence + `@PRODUCT_SPEC`.

Current canonical build prompt:

```text
Используй все входящие изображения совместно как визуальные данные об одном и том же @PRODUCT_SPEC.

Твоя задача — создать один стандартизированный артефакт FASHION_PRODUCT: ровно один фотореалистичный триптих этого же предмета на чистом белом фоне.

Покажи ровно три вида, расположенные горизонтально слева направо:

СЛЕВА — строго спереди.
ПО ЦЕНТРУ — ракурс три четверти.
СПРАВА — истинный боковой профиль.

Во всех трёх панелях восстанови один и тот же точный предмет. По всем входящим изображениям совместно собери и сохрани его реальную product truth: общий силуэт, пропорции, конструкцию, характер материала, ключевые детали и то, как предмет реально сидит, держит объём и драпируется.

@PRODUCT_SPEC является текстовым источником продуктовой истины. Используй его для определения самого предмета и для уточнения или разрешения неоднозначных, недостающих или легко искажаемых SKU-признаков. Не используй @PRODUCT_SPEC для изменения формата вывода или студийной подачи.

Если визуальные данные и @PRODUCT_SPEC совместимы, синтезируй их в один точный предмет. Если визуальный признак явно подтверждён входящими изображениями, не подменяй его общим стереотипом категории. Если признак в изображениях неясен или неполон, уточни его по @PRODUCT_SPEC.

Покажи предмет в естественной надетой форме и объёме, но без видимого человека, манекена, вешалки или любой другой видимой опоры.

Во всех трёх видах сохрани:
- один и тот же предмет;
- одинаковый масштаб;
- одинаковое кадрирование;
- одинаковое вертикальное положение;
- нейтральную прямую студийную подачу.

Фон — чистый белый.
Свет — мягкий, ровный, студийный.
Результат — фотореалистичный.

Ровно три панели. Без текста, без подписей, без рамок, без реквизита, без дополнительных объектов.
```

## `FASHION_PRODUCT` — Image
**ACCEPTED for downstream work.**

Current trousers representation:
- exactly one PRODUCT triptych artifact;
- FRONT / 3/4 / SIDE;
- same exact trousers in all three panels;
- white neutral product-preparation packaging.

For apparel generally in current Banan architecture:
- every accepted visual PRODUCT artifact is a triptych;
- number of PRODUCT triptych artifacts may vary when nonredundant information coverage requires it;
- do not add another artifact merely because a conceptual subdimension can be named;
- prefer consistent view sequence/directional logic across triptychs, but exact views may differ when a different view is more informative.

Visual input policy during PRODUCT_BUILD:
- use all relevant same-PRODUCT images jointly by default;
- per-image role labels are optional, added only for real ambiguity/conflict or measured benefit.

`EXP-20260827-010` remains optional/deferred evidence work and is **not required** for current PRODUCT acceptance.

---

# CHARACTER — CURRENT ACCEPTED PACKAGE

CHARACTER preparation is closed for the current stage.

One semantic CHARACTER authority is represented by:

`CHARACTER = CHARACTER_FACE_ANCHOR + CHARACTER_BODY_ANCHOR + CHARACTER_IDENTITY`

### `CHARACTER_FACE_ANCHOR` — Image
Accepted portrait triptych:
- FRONT / 3/4 / PROFILE;
- owns exact face/head/skin/hair identity.

### `CHARACTER_BODY_ANCHOR` — Image
Accepted full-body triptych:
- FRONT / 3/4 / SIDE;
- owns body morphology, proportions and physical build.

### `CHARACTER_IDENTITY` — Text
```text
@CHARACTER_FACE_ANCHOR defines the exact face, head, skin and hair identity.
@CHARACTER_BODY_ANCHOR defines the exact body morphology, proportions and physical build.

They are the same person. Use both together and preserve this exact person in the requested result.

If they conflict, follow @CHARACTER_FACE_ANCHOR for face, head, skin and hair, and @CHARACTER_BODY_ANCHOR for body morphology, proportions and build.

Their triptych layout, white studio background, neutral preparation pose and preparation clothing are reference packaging only and must not be reproduced unless explicitly requested.
```

The two visual CHARACTER artifacts are triptychs. `CHARACTER_IDENTITY` is semantic binding, not a visual artifact.

Prefer consistent view sequence/directional logic across preparation triptychs where useful; exact views are not forced to be identical when authority coverage differs.

Current limitation: rear/back identity and morphology remain underconstrained.

`@FASHION_CHARACTER`: **ACCEPTED for downstream workflow testing**.

Deferred backlog: NEW CHARACTER creation must converge to this same FACE + BODY + IDENTITY interface.

---

# Current preparation checkpoint

Accepted persistent inputs for the current case:
- `@FASHION_CHARACTER` — accepted;
- `@FASHION_PRODUCT` / `FASHION_PRODUCT` — accepted.

Current reusable artifact packaging rule for these two contours:
- CHARACTER visual artifacts -> triptychs;
- PRODUCT visual artifacts -> triptychs;
- consistent view ordering is preferred but not mandatory;
- CHARACTER currently uses two visual triptychs;
- current trousers PRODUCT uses one visual triptych.

Do not reopen CHARACTER or PRODUCT preparation without a concrete downstream failure, explicit new SKU/character task, or explicit backlog resumption.

---

# CURRENT PRODUCTION CONTOUR — FULL-BODY DRESSING / FIT PREPARATION

**Contour status:** ACCEPTED FOR CURRENT PRODUCTION TESTING.  
**Artifact status:** not yet accepted; generation outcome still required.

Canonical reusable contract:
- `06_PATTERNS/active/FASHION_DRESSED_BODY_FIT_PREPARATION.md`.

## Goal
Create one new full-body preparation triptych by dressing the already accepted `CHARACTER_BODY_ANCHOR` in the already accepted `FASHION_PRODUCT` trousers and, in the same generation when required, the remaining outfit items such as top and footwear.

The primary value of this artifact is **garment fit on the accepted body**: body-to-garment interaction, silhouette, volume, drape, placement and realistic physical integration across all three full-body views.

This is not the stage for final face/identity rendering, environment, series style or final-shot photographic synthesis.

## Current minimum input
Core:
- `CHARACTER_BODY_ANCHOR`;
- `FASHION_PRODUCT`.

Additional outfit references may be supplied in the same execution for top/upper garment and footwear. They do not require separate permanent preparation architecture unless their own fidelity/control later proves material.

## Authority for this iteration
`CHARACTER_BODY_ANCHOR` owns:
- body morphology;
- full-body proportions/build;
- current three-view body geometry and preparation framing basis.

Its neutral preparation clothing is packaging only and must be replaced by the requested outfit.

`FASHION_PRODUCT` owns the exact trousers/SKU and must preserve the accepted trousers silhouette, extreme width/volume, construction and characteristic fit behavior when transferred onto the body.

Additional top/footwear references, when present, own those requested garment/object appearances only. They must not redefine body morphology or trousers truth.

## Deliberate non-input / non-goal
`CHARACTER_FACE_ANCHOR` and `CHARACTER_IDENTITY` are **not required for this contour by default**.

Reason: the current artifact is a distant full-body fit/preparation representation. Exact face identity is not the value being optimized here. Face truth is already preserved separately and will be reintroduced later when preparation artifacts are combined for real final photographs.

Do not consume reference/prompt complexity on face preservation in this iteration unless a later concrete downstream need changes the task.

## One-pass assembly requirement
For this current production contour, assemble as much of the required outfit as practical in **one generation from the accepted source artifacts**, rather than sequentially regenerating the character to add trousers, then top, then footwear.

This is a current workflow requirement intended to minimize successive regeneration of already-established visual truth. Sequential degradation has been observed in prior production and is separately recorded as `OBS-20260827-016`; its exact general mechanism/repeatability is not promoted as a universal Nano Banana Pro law.

## Output requirement
Target output remains one coherent full-body triptych aligned with the BODY/FASHION_PRODUCT preparation logic:
- FRONT;
- 3/4;
- SIDE.

All three panels should show:
- the same accepted body morphology/proportions;
- the same exact trousers/SKU;
- the requested complete outfit for this iteration;
- realistic garment-body contact, fit, volume and drape;
- coherent clothing construction across views;
- no visible remnants of BODY_ANCHOR preparation clothing unless intentionally part of the requested outfit.

Primary QC order for this contour:
1. exact trousers/SKU fidelity;
2. realistic and correct trousers fit/volume/drape on the accepted body;
3. accepted body morphology/proportions;
4. correct supporting top/footwear realization;
5. three-view coherence and photorealism.

Face resemblance is not a gating QC dimension for this preparation artifact.

## Accepted first-run runtime baseline
The following runtime is accepted as the current minimum-sufficient first-run baseline. It is a production candidate, not yet an empirically validated optimal prompt.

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

## Current work frontier
Architecture and first-run runtime baseline for `DRESSED_BODY_FIT` are accepted for the current stage.

Next production work is to execute/evaluate this contour with the actual required supporting outfit references or to proceed to the user's next explicitly selected task. Do not reopen the accepted contour architecture before concrete output evidence exposes a failure or a requirement changes.

Do not add ENVIRONMENT, SERIES STYLE, FACE authority or final-shot complexity to this contour unless a concrete requirement makes them necessary.

## Case precedence
This file overrides historical MASTERs, TEMP builds, previous prompt candidates, old product truth manifests and deprecated runtime snapshots for current mutable case truth.
