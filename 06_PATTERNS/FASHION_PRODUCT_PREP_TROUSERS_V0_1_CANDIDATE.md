# FASHION_PRODUCT preparation — current black wide trousers v0.1

**Date:** 2026-08-26  
**Status:** CASE-SPECIFIC WORKING CANDIDATE / not validated / not an OPERATIONAL_RULE  
**Purpose:** prepare one clean `@FASHION_PRODUCT` image for the current trousers from multiple raw references.

## Suggested Space-local raw reference names

- `@FPROD_SRC_ON_BODY` — overall worn views; authority only for overall silhouette/width/length behavior and supported rear/side appearance.
- `@FPROD_SRC_FRONT` — flat/front source; authority for front construction, waistband/pocket placement and front proportion relationships.
- `@FPROD_SRC_WAIST` — waistband close-up; authority for waistband construction.
- `@FPROD_SRC_CUFF` — lower-leg/cuff close-up; authority for hem/cuff construction.
- `@FPROD_SRC_POCKET` — pocket/upper-side close-up; authority for side-pocket construction.
- `@FPROD_SRC_SIDE` — side-seam/tag close-up; authority for side seam and small side tag where visible.

These names are case-preparation inputs, not final five-role synthesis authorities.

## Current product truth from user observation

- black wide sports trousers;
- plain elastic waistband;
- **no drawstring / no cord**;
- no drawstring eyelets or metal cord tips should be invented;
- wide relaxed leg; do not normalize into a conventionally tapered jogger silhouette;
- side-entry pockets;
- lower hem is a distinct plain cuff band, not a gathered elastic ankle hem, cinch or drawcord construction;
- wide leg fabric may hang/blouse over the cuff because of the leg volume;
- small side tag exists on the outer side seam area;
- no important rear pocket/detail should be invented.

Empirical provenance: `02_EMPIRICAL/OBS-20260826-011_TROUSERS_CONSTRUCTION_CORRECTION.md`.

## Target image format — v0.1 candidate

For this SKU, the first test target is one clean product-only canonical front reference rather than a collage:
- portrait 2:3 candidate aspect ratio;
- one garment only;
- full trousers visible from waistband through both cuffs;
- front-facing / near-orthographic, very low perspective distortion;
- centered with clean margin around the entire silhouette;
- legs separated just enough to make inner-leg contours and both cuffs readable;
- neutral seamless light grey/off-white background;
- neutral soft technical lighting with enough tonal separation to read black fabric, seams and construction;
- no person, mannequin, body parts, shoes, props, location, typography or decorative styling;
- no multi-view board in this first test.

Because the back has no positive feature that must be demonstrated, the first test prioritizes the front construction. If later back-view synthesis invents unsupported rear details, that is evidence that one product image is insufficient and a second rear product authority should be tested rather than silently expanding this image.

## Linked-reference prompt candidate

```text
Create one canonical FASHION_PRODUCT reference image of the exact same trousers by synthesizing the information from all linked source references.

REFERENCE AUTHORITY

@FPROD_SRC_ON_BODY — use only for the trousers' overall real-world silhouette, extreme leg width/volume, overall length behavior, and supported side/rear appearance. Do not copy the person, shoes, pose, background, body-dependent folds, or styling from this reference.

@FPROD_SRC_FRONT — use as the primary source for the front garment layout: waistband position and width, front body proportions, leg spacing/shape, and side-pocket placement.

@FPROD_SRC_WAIST — use as the authority for the waistband construction. The waistband is a plain gathered elastic waistband. There is NO drawstring, NO cord, NO drawstring opening, NO eyelets and NO cord tips.

@FPROD_SRC_CUFF — use as the authority for the lower hem construction. Each leg ends in a distinct plain cuff band. This is NOT a gathered elastic ankle hem, NOT a cinched hem, and NOT a drawcord hem. The wide leg meets the cuff without converting the garment into a narrowly tapered jogger.

@FPROD_SRC_POCKET — use as the authority for the side-entry pocket construction and its placement.

@FPROD_SRC_SIDE — use as the authority for the supported outer side-seam construction and the small side tag where visible. Do not enlarge or redesign the tag.

TARGET OUTPUT

Create one single clean professional catalog-style product photograph of the trousers only.

Use a portrait 2:3 composition. Show the complete garment from the top edge of the waistband to the bottom edge of both cuffs. Center the trousers in frame with a small clean margin around the entire silhouette.

Present the trousers front-facing or near-orthographic with very low perspective distortion. Keep the two legs naturally separated enough to clearly read the crotch, inner-leg contours, overall leg width and both cuff constructions.

Use a neutral seamless light-grey or off-white background and soft neutral technical lighting. Preserve enough tonal separation in the black fabric to show material surface, seams, pocket openings, waistband construction, leg volume and cuff construction without turning the garment into a featureless black shape.

PRODUCT TRUTH TO PRESERVE

- same black wide sports trousers shown across the references;
- very wide relaxed leg volume through the thigh and lower leg;
- plain elastic waistband;
- absolutely no drawstring or cord system;
- no drawstring holes, eyelets or cord tips;
- side-entry pockets matching the references;
- distinct plain cuff band at each hem;
- cuff must not be rendered as gathered elastic ruching, a cinch, or a typical elasticized jogger ankle;
- the leg may remain slightly fuller immediately above the cuff because of the garment's width;
- preserve the small side tag only at its supported location and scale;
- do not add rear pockets, cargo pockets, patch pockets, extra seams, side stripes, logos, pleats, contrast stitching or decorative elements not supported by the references.

DO NOT COPY SOURCE NOISE

Do not copy the person, shoes, hands, pose, room, table, shadows from the raw photos, collage layout, camera distortion, accidental folds caused by the source pose, or inconsistent source backgrounds.

Resolve all source images into one coherent product photograph rather than reproducing any one raw image literally.

The final image has one purpose only: to communicate exactly what this garment is as a product, as clearly and neutrally as possible for use as @FASHION_PRODUCT in the final synthesis scheme.
```

## Test interpretation

This is the first case-specific preparation candidate. It should not be promoted based on one result. QC for the first run should inspect at least:
1. silhouette/width;
2. waistband correctly shown with no cord system;
3. pocket placement/construction;
4. cuff correctly rendered as a distinct plain band rather than gathered elastic;
5. no invented rear/cargo/decorative features;
6. material/black tonal legibility;
7. product-only isolation and low perspective distortion.
