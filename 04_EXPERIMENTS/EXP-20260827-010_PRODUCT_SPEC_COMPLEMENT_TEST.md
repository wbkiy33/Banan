# EXP-20260827-010 — PRODUCT_SPEC complement test

**Status:** PLAN / NEXT PRODUCT TEST  
**Date:** 2026-08-27  
**Surface/model:** Magnific Spaces + Nano Banana Pro through Spaces Image Generator  
**Case:** `cases/FASHION_CASE_001/CASE.md`

## Question
Does adding verified product-specific semantic truth through **one combined `PRODUCT_SPEC` Text source** improve SKU fidelity over a category-only spec while keeping the same unlabeled visual evidence and the same PRODUCT_BUILD output contract?

## Architecture under test

`ALL PRODUCT VISUAL INPUTS + PRODUCT_SPEC -> ONE NARROW PRODUCT_BUILD TASK -> FIXED OUTPUT CONTRACT`

No permanent `PRODUCT_TARGET + PRODUCT_CLARIFICATIONS` split is used. Both target identity and textual clarifications are one PRODUCT semantic authority.

## Fixed variables
Keep fixed within the matched comparison:
- same complete set of product visual references;
- no per-image role descriptions;
- same Image Generator and Nano Banana Pro selection;
- same exposed model/settings/resolution/aspect ratio/generation count;
- same reference connection treatment/order where controllable;
- same PRODUCT_BUILD prompt;
- same prompt language across compared conditions;
- same output contract;
- same PRODUCT-first QC.

Exact Nano Banana Pro Seed availability in the current Spaces inspector is `UNKNOWN`; generic Spaces documentation lists Seed as model-dependent. If Seed is exposed for the selected model, freeze it within the comparison. If not, record that condition rather than treating seed absence as a model fact.

## Condition A — minimal PRODUCT_SPEC
Use only minimal object identity/category.

For a Russian-language matched family:
```text
брюки
```

## Condition B — enriched PRODUCT_SPEC
Use the same object identity plus verified current SKU truth from `CASE.md`:

```text
Брюки.

Чёрные очень широкие спортивные брюки с экстремально большим объёмом штанин.

Эластичный многоканальный пояс.

Ровно два боковых входных, слегка наклонных кармана. Задних карманов нет.

Шнурка или шнура нет. Нет отверстий, люверсов/громметов, наконечников или другой фурнитуры для шнурка.

Низ каждой штанины заканчивается отдельной простой манжетой/нижней лентой. Это не типичная собранная на резинке манжета джоггеров.

Основная штанина значительно шире манжеты и обычно нависает/блузится над ней.

Небольшая боковая бирка — второстепенная деталь.
```

This block is product truth only. It does not own triptych layout, background, camera or presentation.

## Fixed PRODUCT_BUILD candidate — Russian

```text
Используй все входящие изображения совместно как визуальные данные об одном и том же @PRODUCT_SPEC.

Создай ровно три фотореалистичных студийных вида этого же предмета, расположенных горизонтально на чистом белом фоне:

СЛЕВА — строго спереди.
ПО ЦЕНТРУ — ракурс 45° три четверти.
СПРАВА — истинный боковой профиль 90° в том же направлении поворота.

По всем входящим изображениям совместно восстанови один и тот же точный предмет: его полную видимую конструкцию, пропорции, материал и то, как он реально сидит, держит объём и драпируется в надетом состоянии.

Если визуальные данные неоднозначны или недостаточны, используй @PRODUCT_SPEC для уточнения продуктовой истины. Не заменяй подтверждённую визуальную конструкцию общими представлениями о категории предмета.

Покажи предмет в естественной надетой форме и объёме, но без видимого человека, манекена, вешалки или иной опоры.

Во всех трёх видах сохрани один и тот же предмет и одинаковые масштаб и кадрирование: предмет полностью виден, расположен по центру, имеет одинаковый размер и вертикальное положение.

Прямая нейтральная камера, мягкий ровный студийный свет, однородный чистый белый фон.

Ровно три вида. Без текста, подписей, рамок, реквизита и дополнительных элементов.
```

## Prompt-language boundary
The first qualitative baseline run used prior English candidate wording. This experiment must **not** use that fact as evidence for English superiority.

For the A/B test above both conditions use Russian so PRODUCT_SPEC richness is the principal changed factor. A Russian-vs-English comparison, if ever needed, is a separate experiment with identical semantics.

## Primary QC for current trousers
Use current `CASE.md` as the sole mutable truth owner. Score at least:
1. same SKU across all views;
2. extreme very-wide leg volume;
3. elastic multi-channel waistband;
4. exactly two side-entry/slightly angled pockets where judgeable;
5. no back pockets;
6. no drawstring/cord/related openings or hardware;
7. separate plain lower cuff/band;
8. no stereotypical gathered jogger casing redesign;
9. main leg much wider than cuff, with supported overhang/blousing behavior;
10. material character where source evidence permits judgment;
11. output-contract compliance.

## Interpretation
- B improves missing/ambiguous SKU features without degrading visual truth -> retain `PRODUCT_SPEC` enriched text as a strong current candidate.
- A performs equally -> prefer the smaller spec for this task; do not preserve redundant textual detail merely because it exists.
- B causes rigidity or conflicts with clear visual evidence -> reduce the spec to only high-value disambiguation.
- both fail the same visual-information gap -> add/prepare visual coverage rather than expanding text indefinitely.

No result establishes a universal final PRODUCT artifact count/view format.
