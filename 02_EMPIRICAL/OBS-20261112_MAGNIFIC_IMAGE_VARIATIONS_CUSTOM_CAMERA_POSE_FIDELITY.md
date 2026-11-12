# OBS-20261112 — Magnific Image Variations Custom: camera/pose diversity versus reference fidelity

**Date:** 2026-11-12
**Status:** USER-SUPPLIED OUTPUT COMPARISON / EXPLORATORY PRODUCTION OBSERVATION; not a controlled validation
**Exact surface:** Magnific **Image → Tools → Variations (Experimental) → Custom**; **not** the Magnific Spaces Variations node
**Use case:** advertising-style varied poses / low camera perspectives featuring baggy trousers on a model

## Surface and source boundary
- UI screenshot shows one Custom text field, a 3×3 output grid, a 3:4 aspect selection, a 4K selection, and four image thumbnails in the input preview.
- User reports a **500-character** Custom text limit.
- The exact backend model, reference ordering/weighting, whether thumbnails are individually addressable, and the internal semantics of the 3×3 outputs are **UNKNOWN**.
- A collection of thumbnail previews does not establish independent named reference authorities. Do not assume Spaces node semantics or an @reference binding on this surface.
- User-provided source/output photographs are the evidence; no independent backend logs or exact source-side metadata were inspected. Outfit SKU/product current truth remains in its separate product workspace; this record does not own it.

## Goal and evaluative criteria
Goal: nine **distinct** still images exploring leg poses and camera viewpoints around the lower body, ideally a near-floor 360-degree sweep, while retaining the supplied person, trousers, material appearance, fit and shoes.

Separate QC dimensions:
1. Different leg positions (not just repeated poses);
2. Distinct camera azimuth / visible side;
3. Camera height and optical foreground exaggeration (not equivalent to changing azimuth);
4. Source fidelity: person, footwear, trouser silhouette/construction, fabric appearance;
5. Framing/product visibility and photographic plausibility.

## Supplied comparison sets
The filenames are user-uploaded output identifiers from the 2026-11-12 Banan chat, **not evidence that the images are archived in Git**.

**A. Early mixed/full-figure grid:** `magnific_nine-visually-distinct-professional-studio_XmyGjNfBfo.png`
- Many ordinary studio full-/three-quarter-body views; distinct poses, some rear/profile and one lower-body close-up.
- Limited extreme low-position perspective despite the intended dynamic camera brief.
- Exact text actually accepted by the field is unverified (a long chat-drafted prompt exceeded the later confirmed 500-character UI limit). Do not treat that long draft as an exact executed test input.

**B. Camera-heavy cropped grid:** `magnific_keep-dynamic-poses_SyIHqtdUb8.png`
- Strong foreground shoe/leg enlargement and intentional lower-body cropping in several cells.
- Repetition/near-duplication of a similar wide-leg foreground stance across multiple cells, reducing useful diversity.
- Establishes feasibility of *some* low/close perspective-like outcomes on this surface, **not** reliable execution of nine distinct viewpoints or physically calibrated focal lengths.

**C. First floor/360 brief output:** `magnific_camera-always-on-the-floor_LwXuUc2swO.png`
- Multiple directions (front/profile/rear/diagonal) and changes of leg pose.
- Most images still resemble ordinary raised-camera fashion/catalog viewpoints rather than camera literally on the floor.
- Compared with the provided target, apparent identity drift: mainly gray shoes instead of the white/black reference footwear; changed face/hair, and narrower trouser appearance. Exact fabric identity cannot be resolved reliably from the contact sheet.

**D. User-reported repeat of the same floor/360 brief:** `magnific_camera-always-on-the-floor_SyIqza4Ub8.png`
- Shoes again resemble the white/black reference; trousers look fuller/closer to the target, though precise SKU/material fidelity is unverified.
- Framing shifts largely to waist/lower-body crops; face preservation cannot be assessed in most cells.
- Front/rear/three-quarter views and leg changes remain, but a literal floor-level camera for all nine is **not** evident; multiple compositions are similar or nearly repeated, especially the repeated angled near-leg stance.

### Repeated Custom text (user reports identical prompt for C and D)
```text
Create 9 distinct studio shots of the same model in the exact black baggy pants outfit. Camera always on the floor, orbiting 360° around the legs: front, back, left, right, 3/4 front, 3/4 back, diagonal low angles. Maximize leg-position variety: step, wide stance, cross-step, lunge, deep bend, crouch, knee forward, one leg extended, weight shift. Focus on pants drape, shoe perspective, exact material and fit.
```
The repeat is user-reported. The exact source image bytes, seed, backend version, and all settings were not independently reverified, so this is a **practical repeat**, not a fully matched reproducibility test.

## Bounded observations
1. On this case, Custom produced recognizable pose and azimuth/view-direction changes. However **camera direction**, **camera height**, **crop**, **lens-like perspective** and **limb pose** are distinct controls and should not be conflated.
2. The explicit `Camera always on the floor` instruction **did not consistently manifest across the 3×3 set** in either C or D. One should not infer the camera was physically at floor level merely because the footwear was prominent.
3. With the repeated prompt, output framing and reference fidelity differed materially between C and D; the first showed prominent footwear/identity drift while the second partially recovered reference resemblance. This is evidence of output variability under user-reported repeated conditions, **not** proof of its mechanism.
4. Some near-floor, strongly enlarged foreground lower-body compositions were achieved in B, but repeated near-identical arrangements persisted. Requiring nine outputs is **not** equivalent to guaranteeing nine meaningfully different poses/viewpoints.
5. In contact-sheet QC, material, stitching, true sneaker SKU details and face fidelity cannot be conclusively verified. An appealing crop/perspective does not establish product truth.

## Interpretations to keep separate from observations
- **Hypothesis:** asking for a 360-degree sweep may preferentially encourage front/profile/rear views, overshadowing camera-height control. Not isolated as a causal factor.
- **Hypothesis:** the backend may share a visual interpretation across grid cells, contributing to correlated drift or repetition. Internal implementation is UNKNOWN.
- **Unknown:** whether a short, camera-only prompt, a different reference subset, different grid size, or a different surface would resolve the issues.
- **Not supported:** claims that Variations uses Nano Banana Pro specifically, that the model cannot lower a camera, that 500 characters imply a weak backend, or that a fixed reference count/prompt length is optimal.

## Practical consequence (local/candidate, NOT universal rule)
Use Image Variations Custom provisionally for **exploring/selecting compositions and pose directions**, while treating outputs as candidates requiring source-based QC rather than accepting them as SKU-faithful masters. For prompt tests under the 500-character limit, prioritize one photographic control family and avoid spending most of the budget repeating visually provided attributes. Do not assert that any requested nine-cell camera/pose assignment is deterministic.

## Highest-value next checks
- Matched input/settings with **camera-height-only** prompt versus **azimuth-only** prompt; evaluate the two dimensions independently.
- For low-camera prompts, compare **single strong source authority** versus the currently previewed multi-image input, with no simultaneous prompt change; track shoes/trouser/material/identity explicitly.
- Consider image count and duplicate rate, not only aesthetic quality. Document actual on-screen reference behavior / version if available.
- Keep the original images and accepted SKU-specific run/QC in the product workspace; link this observation to that owner if/when identified. Do not transfer mutable product state into Banan.

**Scope limit:** one garment/person/example and a handful of user-supplied 3×3 grids on the exact Image Variations Custom UI, including one reported repeat. Insufficient for universal performance claims or a validated reusable scheme.
