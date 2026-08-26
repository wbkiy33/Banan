# FASHION_PRODUCT — trousers case 001 — temporary build layer

**Date:** 2026-08-26  
**Status:** TEMPORARY BUILD ARTIFACT / case-specific / not a permanent synthesis authority  
**Persistent output:** accepted image node `@FASHION_PRODUCT`  
**Architecture:** `DEC-20260826-008`

## Purpose

Use the current raw trouser references only to construct one canonical persistent `@FASHION_PRODUCT` asset. The raw references and this prompt are upstream preparation material; they do not remain as semantic authorities in final SCHEME-002 fashion synthesis.

The output target for the current case is one product-only horizontal triptych: front / true side / rear on white, with realistic 3D garment volume on an invisible form.

## Current four-source authority map

- `@FPROD_SRC_ON_BODY` — overall real-world silhouette, extreme width/volume, worn length behavior, fit/drape and supported side/rear appearance. Ignore person, shirt, shoes, pose, background and exact pose-dependent folds.
- `@FPROD_SRC_WAIST_POCKET` — upper-front/side construction, waistband-to-hip geometry and exact visible side-pocket opening shape/angle/placement.
- `@FPROD_SRC_WAIST` — close-up authority for elastic waistband construction and its multiple parallel gathered/stitched channels.
- `@FPROD_SRC_CUFF` — close-up authority for lower-leg construction: separate attached ankle cuff/band, with a much wider main leg above it that folds and overhangs the cuff.

## Product truth constraints

- same black very-wide loose sports trousers across all views;
- genuinely extreme leg width and high fabric volume;
- soft substantial drape; matte to low-sheen black surface;
- broad elastic waistband with visible multi-row/channel construction;
- two slightly angled side-entry pockets;
- no back pockets;
- no drawstring or cord at all; no holes, eyelets, grommets, cord ends, toggles or metal tips;
- lower termination is a separate plain cuff/band, not a gathered elastic jogger casing;
- the main leg remains much wider than the cuff and normally hangs/blouses over it;
- do not invent unsupported construction.

## Temporary build prompt

```text
Create one canonical FASHION_PRODUCT reference image of the exact same black trousers by synthesizing only the garment information supported by the linked source references.

The source references are temporary reconstruction sources. Their only purpose is to establish the exact product. Do not carry their people, poses, backgrounds, source compositions or accidental folds into the final image.

REFERENCE AUTHORITY

@FPROD_SRC_ON_BODY — use only for the trousers' true real-world silhouette, extreme leg width and volume, overall worn length behavior, loose fit and drape, and supported side/rear appearance. The trousers are substantially wider and more voluminous than ordinary joggers. Ignore the wearer, T-shirt, shoes, accessories, pose, studio background and exact pose-dependent folds.

@FPROD_SRC_WAIST_POCKET — use as authority for the upper front/side construction: waistband-to-hip geometry and the visible shape, angle, placement and seam relationship of the side-entry pocket opening. Preserve this geometry; do not redesign the pocket.

@FPROD_SRC_WAIST — use as close-up authority for the waistband construction. Preserve the broad elastic waistband and its multiple parallel horizontal gathered / stitched channels. Do not simplify it into a plain smooth waistband.

@FPROD_SRC_CUFF — use as authority for the exact lower-leg construction. Each leg ends in a separate attached plain ankle cuff/band. The main trouser leg is dramatically wider than this cuff and contains substantial loose fabric volume above it. The wide main fabric descends, folds and overhangs above the cuff, so in a neutral worn-volume presentation much of the cuff is partly hidden. Do not reinterpret this as a conventional tapered jogger leg gathered directly into a visible elastic casing.

PRODUCT IDENTITY

Reconstruct one exact pair of black very-wide loose sports trousers.

Preserve the genuinely extreme leg width and volume. Do not narrow, taper, slim, straighten or normalize the silhouette into standard sweatpants or joggers.

Preserve the soft, substantial drape and matte-to-low-sheen black material character.

Preserve the broad elastic multi-channel waistband.

Preserve exactly two slightly angled side-entry pockets. Do not add cargo pockets, patch pockets, zipper pockets or rear pockets.

There is NO DRAWSTRING OR CORD AT ALL. Do not add an external or internal drawstring, cord ends, drawstring openings, eyelets, grommets, toggles, tips or related hardware.

Preserve the lower construction as:
very wide main trouser leg -> substantial loose fabric volume -> folds / overhang above ankle -> separate narrower plain cuff underneath.

Do not transform it into:
tapered jogger leg -> gathered elastic hem.

Do not invent decorative panels, additional seams, hardware, logos or product features that are not supported by the references.

OUTPUT — ONE PERSISTENT PRODUCT TRIPTYCH

Create one single horizontal three-view product triptych of the SAME IDENTICAL TROUSERS:

LEFT — exact front view.
CENTER — exact true 90-degree side profile.
RIGHT — exact rear view.

The three panels must describe one identical SKU, not three variations. Keep the same waistband construction, overall width, leg volume, material character, cuff architecture and total product proportions in every view.

Show the complete trousers from the top edge of the waistband to the bottom edge of both cuffs in every panel. Use approximately equal scale and equal vertical placement across the three views, with clean white space around each silhouette.

Use a ghost-mannequin / invisible-form presentation. The garment must hold realistic three-dimensional worn volume so its cut and construction are unambiguous, but no mannequin surface, human body, skin, torso, legs or feet may be visible.

The invisible support exists only to give the trousers physically credible volume. It must not create a visible body identity or introduce a different garment fit.

FRONT VIEW

Show the true frontal product silhouette and preserve the extreme width of both legs. Keep the waistband and side-pocket openings source-consistent. At the ankles, the wide leg fabric must naturally hang over and partly conceal the narrower separate cuffs rather than terminating as a gathered jogger hem.

SIDE VIEW

Show a genuine orthogonal side profile, not a three-quarter view. Preserve the true depth/volume of the very-wide trousers and the supported side-pocket geometry. The separate cuff may be more legible here, but it must remain a narrower band underneath a much wider overhanging main leg.

REAR VIEW

Show the same trousers from directly behind with the same width, drape and waistband construction. There are no back pockets. Do not invent a rear yoke, patch pockets, welt pockets, decorative seams or other unsupported rear details.

STUDIO PRESENTATION

Pure seamless white background.
Neutral soft technical catalog lighting.
Maintain enough tonal separation in the black fabric to reveal silhouette, waistband construction, pocket openings, seams, material surface and cuff geometry without changing the true black color.

No person.
No visible mannequin.
No shirt.
No shoes.
No accessories.
No hanger.
No props.
No room or location.
No floor line.
No dramatic shadows.
No text, labels, arrows, measurements or captions.
No decorative panel borders.

SOURCE RESOLUTION RULE

When the references differ only because of pose, temporary folds, crop or viewing angle, preserve the stable product construction and proportions rather than copying one accidental fold pattern.

When a close-up reference gives clearer evidence for a local construction feature than the on-body image, use the close-up for that local feature without allowing it to redefine the overall silhouette.

Do not fill evidence gaps with generic sportswear conventions.

PRIORITY

1. exact product / SKU identity and construction;
2. exact extreme silhouette width and volume;
3. correct waistband, pocket and lower-cuff architecture;
4. consistent front / side / rear geometry of one product;
5. clean neutral product-reference presentation.

The final result has one purpose only: become the persistent @FASHION_PRODUCT authority used downstream in the five-role fashion synthesis system.
```

## Acceptance QC before naming output `@FASHION_PRODUCT`

Reject the output if any of the following occurs:
1. legs become materially narrower or conventionally tapered;
2. lower finish becomes gathered jogger elastic instead of a separate cuff under overhanging fabric;
3. waistband construction is simplified or materially redesigned;
4. side-pocket geometry is changed or extra pockets are invented;
5. any back pocket is invented;
6. any drawstring/cord/eyelet/grommet/tip appears;
7. three views differ in product construction/proportions;
8. visible body/mannequin/shoes/other garment remains;
9. black material becomes featureless crushed black or visibly changes color;
10. unsupported product details are invented.

Only an output that passes source-QC should be promoted in the working graph to the persistent name `@FASHION_PRODUCT`.

## Evidence boundary

This file defines the current temporary construction task and acceptance contract. It does not claim that a triptych is universally the optimal Nano Banana Pro product-reference format. That remains testable/UNKNOWN outside this chosen current workflow.
