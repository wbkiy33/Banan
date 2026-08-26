# FASHION_PRODUCT preparation — current black wide trousers v0.2

**Date:** 2026-08-26  
**Status:** CASE-SPECIFIC WORKING CANDIDATE / not validated / not an OPERATIONAL_RULE  
**Purpose:** prepare one clean `@FASHION_PRODUCT` image for the current trousers from multiple raw references.

## Evidence separation

Do not force one raw photograph to prove information it does not visibly contain.

- visual references control only what is actually legible in them;
- product facts explicitly supplied by the user remain `USER_OBSERVATION` and may constrain synthesis even when the fact is an absence not directly provable from one image.

## Exact current raw-source mapping

1. `@FPROD_SRC_WORN` — the first collage with trousers worn on a person.
   - authority only for real-world garment silhouette/volume, very wide leg behavior, worn length behavior, supported side/rear appearance, and the way the wide leg can blouse over the cuff;
   - not authority for person identity, shoes, pose, exact pose-dependent folds, lighting, or background.

2. `@FPROD_SRC_FLAT_UPPER` — the second raw product photograph showing the upper garment in a flat/folded state.
   - authority only for supported upper-front garment geometry: waistband outline, hip/upper-front body and beginning of the legs insofar as visible;
   - not authority for full-length proportions or cuff construction.

3. `@FPROD_SRC_WAIST_CLOSE` — the third photograph, close-up of the waistband.
   - authority for the visible elastic-waistband construction and gathered/channel texture;
   - does not by itself prove the absence of a hidden cord system.

4. `@FPROD_SRC_CUFF_CLOSE` — the fourth photograph, close-up of the lower leg and cuff.
   - authority for the exact lower-hem construction: a distinct plain cuff band rather than a gathered elastic ankle termination.

5. `@FPROD_SRC_POCKET_CLOSE` — the fifth photograph, upper-side/pocket close-up.
   - authority for the side-entry pocket opening, its seam geometry and its relationship to the upper garment/waistband insofar as visible.

6. `@FPROD_SRC_SIDE_TAG_CLOSE` — the sixth photograph, side-seam/tag close-up.
   - authority for the supported side seam and the small side tag, including approximate location and scale where visible.

These are case-preparation references, not final five-role synthesis authorities.

## Product facts supplied by user — USER_OBSERVATION

- black very wide sports trousers;
- plain elastic waistband;
- **there is no drawstring or cord at all**;
- therefore do not invent drawstring holes, eyelets, cord ends or metal tips;
- wide relaxed leg; do not normalize into a conventionally tapered jogger silhouette;
- side-entry pockets;
- lower hem is a distinct plain cuff band, not gathered ankle elastic, cinch or drawcord construction;
- because the leg is wide, fabric may hang/blouse over the cuff when worn;
- small side tag exists on the outer side seam area;
- rear has no additional pocket or product-defining construction detail that should be invented.

Empirical provenance: `02_EMPIRICAL/OBS-20260826-011_TROUSERS_CONSTRUCTION_CORRECTION.md`.

## Target image format — v0.2 candidate

The first target is one coherent product-only canonical front image, not a collage:
- portrait 2:3 candidate aspect ratio;
- one garment only;
- full trousers visible from waistband through both cuffs;
- direct front / near-orthographic presentation with very low perspective distortion;
- centered with a clean margin around the entire silhouette;
- both legs separated just enough to make the crotch, inner-leg contours, total leg width and both cuffs readable;
- neutral seamless light-grey/off-white background;
- soft neutral technical lighting with enough tonal separation to read black fabric, seams and construction;
- no person, mannequin, body parts, shoes, props, location, typography or decorative styling;
- no multi-view board in this first test.

The desired image is a technical product truth reference, not an on-body fit photograph. Worn references provide evidence for real garment volume but their body-dependent folds must not be copied literally.

## Linked-reference prompt candidate v0.2

```text
Create one canonical FASHION_PRODUCT reference image of the exact same trousers by synthesizing only the relevant product information from the linked source references and the explicit PRODUCT FACTS below.

REFERENCE AUTHORITY

@FPROD_SRC_WORN — use only for the real-world silhouette and behavior of the trousers: their genuinely very wide leg volume, overall worn length behavior, supported side/rear appearance, and the fact that the loose leg can blouse over the lower cuff. Do not copy the person, shoes, pose, background, lighting, styling, or exact pose-dependent folds.

@FPROD_SRC_FLAT_UPPER — use only for the supported upper-front garment geometry visible in the flat/folded source: waistband outline, upper-front body/hip region and the beginning of the legs. Do not extrapolate full-length proportions from this reference alone.

@FPROD_SRC_WAIST_CLOSE — use as visual authority for the visible elastic-waistband construction and its gathered/channel texture.

@FPROD_SRC_CUFF_CLOSE — use as visual authority for the lower-hem construction. Each leg ends in a distinct plain cuff band. Do not reinterpret this cuff as gathered elastic ruching, an elastic ankle casing, a cinch, or a drawcord hem.

@FPROD_SRC_POCKET_CLOSE — use as visual authority for the side-entry pocket opening, pocket seam geometry and its relationship to the upper garment where visible.

@FPROD_SRC_SIDE_TAG_CLOSE — use as visual authority for the supported outer side seam and the small side tag. Preserve the tag only at its supported approximate location and scale; do not enlarge or redesign it.

PRODUCT FACTS

These facts describe the actual garment and override generic assumptions about jogger construction:
- this is the same pair of black very wide sports trousers shown across the references;
- the waistband is elastic;
- THERE IS NO DRAWSTRING OR CORD AT ALL;
- do not add drawstring openings, eyelets, cord ends, toggles or metal tips;
- the trousers have side-entry pockets;
- the lower hem is a distinct plain cuff band, not gathered elastic;
- the legs remain genuinely wide through the lower leg rather than tapering into a typical jogger shape;
- the rear has no additional pocket or product-defining feature that should be invented;
- a small side tag exists only where supported by the side-detail reference.

TARGET OUTPUT

Create one single clean professional product-reference photograph of the trousers only.

Use a portrait 2:3 composition. Show the complete garment from the top edge of the waistband to the bottom edge of both cuffs. Center the trousers with a small clean margin around the entire silhouette.

Present the garment direct front or near-orthographic with very low perspective distortion. Keep the legs separated just enough to make the crotch, inner-leg contours, true extreme width and both cuff bands unambiguous.

The trousers should appear in a neutral product-only presentation under gravity, without a body or mannequin defining their fit. Preserve the wide cut rather than allowing the legs to collapse into a narrow tapered jogger silhouette.

Use a neutral seamless light-grey or off-white background and soft neutral technical lighting. Maintain enough tonal separation in the black material to reveal the waistband, pocket openings, seams, leg volume, material surface and cuff construction without changing the actual fabric character.

DO NOT COPY SOURCE NOISE

Do not copy the person, shoes, hands, pose, room, table, raw-photo backgrounds, collage layout, source camera distortion, accidental source folds, or source-specific shadows.

Do not invent unsupported garment features simply because they are common on sports trousers.

Resolve the linked sources into one coherent technically truthful product image. The final image has one purpose only: to communicate exactly what this garment is for use as @FASHION_PRODUCT in the final synthesis scheme.
```

## First-run QC

Inspect at least:
1. genuinely wide silhouette preserved;
2. waistband correct and no cord/drawstring system invented;
3. side-entry pocket geometry plausible and source-consistent;
4. lower termination is a distinct plain cuff band, not gathered elastic;
5. no unsupported rear/cargo/decorative features;
6. small side tag not enlarged or moved arbitrarily;
7. black material remains visually legible;
8. clean product-only isolation and low perspective distortion.

## Remaining evidence gap

A first test is possible with the current sources. For a stronger canonical product reconstruction, the most valuable additional raw source would be one clean full-length product-only front photograph with the garment fully extended and minimally distorted. A clean full back product-only view should be added only if rear hallucination becomes an observed problem or rear truth becomes acceptance-critical.
