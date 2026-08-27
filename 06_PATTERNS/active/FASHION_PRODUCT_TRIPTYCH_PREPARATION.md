# FASHION PRODUCT TRIPTYCH PREPARATION

**Status:** ACTIVE CURRENT CONTRACT  
**Updated:** 2026-08-27  
**Scope:** SCHEME-002 PRODUCT preparation  
**Decision:** `00_SYSTEM/DECISIONS/DEC-20260827-015.md`

## Purpose
Define the current accepted interface for building a persistent visual PRODUCT artifact for apparel.

Current compiler:

`ALL RELEVANT PRODUCT VISUAL EVIDENCE + PRODUCT_SPEC -> PRODUCT_BUILD -> FASHION_PRODUCT`

The PRODUCT semantic authority remains one authority even when several images or several triptych artifacts are used physically.

## Physical packaging rule
Every accepted visual PRODUCT artifact is a **three-panel triptych**.

A PRODUCT may use one or more triptych artifacts when different nonredundant information coverage requires them. Do not add another triptych merely because construction, fit, material or detail can be named conceptually.

Apply `DEC-20260827-014` before splitting PRODUCT into additional artifacts.

Prefer consistent panel sequence and directional logic across PRODUCT/CHARACTER triptychs when useful, but exact views may differ when information coverage requires it.

## PRODUCT_SPEC — semantic role
`PRODUCT_SPEC` is the single default PRODUCT text source.

It answers:

**What exact product/SKU is this?**

It may encode only facts belonging to PRODUCT truth:
- product identity/category;
- verified construction/design facts;
- proportions, silhouette and stable fit/volume facts supported by evidence;
- material character when useful;
- verified absences/negative facts;
- targeted distinctions that prevent known SKU redesign or resolve genuine visual ambiguity.

`PRODUCT_SPEC` must not own:
- triptych layout;
- panel order/view names;
- white background;
- camera/framing/scale;
- studio lighting/presentation;
- labels/borders/other packaging rules;
- person/environment/series-style controls.

Do not split `PRODUCT_TARGET + PRODUCT_CLARIFICATIONS` by default. If both texts describe the same PRODUCT truth and share owner/lifecycle/consumer, merge them into `PRODUCT_SPEC`.

## Visual evidence role
All relevant supplied PRODUCT images are first-class product evidence.

For several images of the same PRODUCT:
- use them jointly by default;
- do not require per-image role labels merely because the images differ;
- add local source-role/precedence text only when ambiguity, conflict or measured QC failure makes it useful.

Visual evidence carries high-bandwidth continuous information; `PRODUCT_SPEC` adds semantic facts and disambiguation rather than narrating every visible pixel.

## PRODUCT_BUILD — semantic role
`PRODUCT_BUILD` is the execution contract.

It answers:

**What standardized PRODUCT artifact must be produced now from the evidence and PRODUCT_SPEC?**

It owns:
- exactly three panels for each artifact;
- required current view sequence;
- white-background studio packaging;
- consistent scale/framing/alignment;
- no visible person/mannequin/hanger/support when product-only packaging is requested;
- no text/labels/borders/props;
- photorealistic coherent reconstruction of one same SKU across panels.

It does not redefine PRODUCT truth.

## Canonical PRODUCT_BUILD prompt — current general form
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

## Current trousers realization
For `FASHION_CASE_001`, current accepted artifact:

`FASHION_PRODUCT = FRONT + 3/4 + SIDE`

Exactly one PRODUCT triptych is accepted for the current trousers. Case-specific `PRODUCT_SPEC` truth is owned by `cases/FASHION_CASE_001/CASE.md`.

## Acceptance boundary
Triptych packaging is an accepted project requirement for the PRODUCT contour. It is not asserted as universally optimal model behavior.

The number of PRODUCT triptychs remains information/QC dependent. Current trousers require one accepted `FASHION_PRODUCT` artifact.
