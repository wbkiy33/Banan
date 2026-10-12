# FASHION PRODUCT TRIPTYCH PREPARATION

**Status:** ACTIVE CURRENT CONTRACT
**Updated:** 2026-10-12
**Scope:** SCHEME-002 PRODUCT preparation

## Purpose
Build a reusable visual PRODUCT artifact from authoritative product evidence without turning the runtime prompt into a textual reconstruction of everything already visible.

Semantic interface:

`ALL RELEVANT PRODUCT VISUAL EVIDENCE + PRODUCT_SPEC -> PRODUCT_BUILD -> FASHION_PRODUCT`

PRODUCT remains one semantic authority even when several source images or several prepared artifacts are used physically.

## PRODUCT_SPEC
One text source answering:

**What exact PRODUCT/SKU is this?**

Use it for facts that are valuable in text:
- identity/category;
- verified construction/design facts;
- stable proportions/silhouette/fit facts;
- verified absences;
- targeted disambiguation or correction for known failure modes.

Do not put output layout, panel order, background, framing or studio presentation into PRODUCT_SPEC.

Visual references carry visual truth by default. Do not narrate them exhaustively in text without a reason.

## PRODUCT_BUILD
Execution contract answering:

**What artifact must be produced now?**

Current project packaging for accepted PRODUCT visual artifacts:
- exactly three panels;
- one same exact product across panels;
- requested informative views;
- neutral white studio presentation;
- consistent scale/framing/alignment;
- photorealistic result;
- no text/labels/borders/props;
- no visible person/mannequin/hanger/support when product-only packaging is requested.

Exact case-specific view set and artifact count belong to the applicable `CASE.md`.

## Runtime compilation default
For straightforward PRODUCT preparation, start from the minimum sufficient result-oriented instruction and let the visual references carry geometry/material/appearance.

Default baseline:

```text
Используй все входящие изображения как визуальные референсы одного и того же точного предмета.

Создай один фотореалистичный горизонтальный триптих этого же предмета на чистом белом фоне:
СЛЕВА — вид спереди.
ПО ЦЕНТРУ — ракурс три четверти.
СПРАВА — истинный боковой профиль.

Во всех трёх панелях сохрани один и тот же точный SKU: его реальный силуэт, пропорции, конструкцию, материал, объём и характер посадки из референсов.

@PRODUCT_SPEC используй только для продуктовых фактов, которые нужно уточнить, защитить от типового переосмысления или восстановить при неоднозначности.

Покажи предмет в естественной надетой форме и объёме, но без видимого человека, манекена, вешалки или другой опоры.

Одинаковый масштаб, кадрирование и вертикальное положение во всех трёх видах. Мягкий ровный студийный свет.

Ровно три панели. Без текста, подписей, рамок, реквизита и дополнительных объектов.
```

This is a starting runtime, not an immutable full prompt.

## Expansion rule
Add text only when it contributes one of:
- a current task requirement;
- necessary authority/conflict disambiguation;
- a visible success criterion;
- a verified SKU fact that is ambiguous/hidden/easily stereotyped;
- a targeted correction for an observed failure.

Do not add generic reconstruction prose merely to make the prompt feel more controlled.

Evidence boundary: `OBS-20260909-017` reports one production case where a short PRODUCT-triptych prompt outperformed a verbose prompt. It supports this short-first default but does not prove that shorter prompts are universally superior.

## Visual evidence and conflicts
Use all relevant same-PRODUCT images jointly by default.

Add per-image role/precedence only when:
- different authorities are present;
- sources materially conflict;
- local precedence is required;
- measured QC shows benefit.

When a visual feature is clearly supported by the references, do not replace it with a category stereotype. When evidence is genuinely ambiguous, use PRODUCT_SPEC only to the extent that the fact is verified.

## Mandatory PRODUCT preflight and named-reference use
Before compiling PRODUCT_BUILD, resolve internally:
1. The target garment and whether isolation / invisible-wearer form is appropriate for the visible sources and fidelity goal. Product-only packaging is a target, not proof that extraction is lossless.
2. Actual connected inputs and visible node names. Where role mapping is beneficial, use the exact names visible to the user (e.g. `@FRONT_JACKET_REF`) and identify what each owns. Do not silently replace them with invented aliases or rely solely on unspecified input order. An `@name` in text is a semantic/operator reference, not a verified native Spaces binding; confirm physical node connections separately.
3. Per-region observability: directly visible SKU facts versus occluded, absent or obliquely viewed areas. A requested straight back from a rear three-quarter source is constrained reconstruction, not exact copying.
4. Conflicts and incidental source material (wearer, pose, other clothes, background) which must not override PRODUCT truth.
5. Gating QC ordered by the current target: exact SKU/construction, material fidelity when critical, proportions/fit, cross-view coherence, then presentation. Do not sacrifice hard product truth for aesthetic improvements.

Make these determinations before writing the prompt, but do not serialize the checklist into runtime or burden the user with it unless a decision/uncertainty materially affects their task.

## Failed-generation response
When the user reports an unacceptable result, do not generate multiple progressively longer "stronger" variants by default. First examine the actual output if provided; otherwise distinguish an observed failure from a hypothesis. Diagnose whether the limitation arises in sources/role mapping, hidden construction, representation (e.g. invisible wearer versus worn garment), material microtexture/sheen, pose, packaging or prompt wording. Revise only the implicated part or choose a more informative input/representation. No untested variant is a validated fix.

## Layered / visually entangled garment boundary
The ordinary contour assumes the target garment is sufficiently observable in the source evidence.

If the target garment is strongly overlapped/interleaved with another garment, clean isolation and exact reconstruction may compete. `OBS-20260909-001` records repeated production difficulty of this type.

Operational consequence:
- do not assume the standard PRODUCT contour can infer hidden SKU construction reliably;
- do not promote invented hidden areas from category priors into PRODUCT truth;
- treat such work as an extraction/reconstruction exception requiring better evidence, a dedicated test, or a case-specific staged method only if the task justifies it.

This exception is not evidence that layered garment extraction is impossible.

## Acceptance boundary
Triptych packaging is a Banan project requirement for PRODUCT preparation, not a universal Nano Banana Pro optimum.

Additional PRODUCT artifacts require nonredundant information/QC justification under the project split gate.

Case-specific PRODUCT truth and accepted artifact state live only in the applicable `cases/<CASE_ID>/CASE.md`.