# TROUSERS GHOST-MANNEQUIN TRIPTYCH v0.1 — CANDIDATE

**Date:** 2026-08-26  
**Status:** CANDIDATE / non-authoritative reusable prompt pattern  
**Scope:** Magnific Spaces + Nano Banana Pro; current black very-wide trousers case; garment-only canonical product reference generation.

## Purpose
Generate one neutral three-view product triptych of the exact trousers from user-supplied references, without a person, shoes, shirt, accessories or environment. The output is intended as a canonical garment reference, not a fashion/editorial image.

## Current four-reference role map
The four currently supplied inputs should be named/resolved as:

- `@TROUSERS_ON_BODY` — authoritative for overall real-world silhouette, extreme width/volume, length behavior, fit/drape, and supported front/side/rear relationships. Ignore the wearer, shirt, shoes and original studio composition.
- `@TROUSERS_WAIST_POCKET` — authoritative for upper-front/side construction, elastic waistband appearance and side-pocket opening/shape.
- `@TROUSERS_WAIST` — authoritative close-up for waistband construction and its multiple parallel elastic/stitch channels.
- `@TROUSERS_CUFF` — authoritative for the lower cuff/band: a separate attached band, narrower than the main leg, with the much wider trouser fabric folding/overhanging above and partly hiding it.

When references disagree only because of pose or temporary folds, preserve the stable construction and proportions rather than copying one transient fold pattern.

## Prompt

```text
Create one canonical studio product triptych of the exact same black trousers shown in the linked references.

REFERENCE AUTHORITY

@TROUSERS_ON_BODY — use as the primary authority for the trousers' true overall silhouette, extreme leg width and volume, overall length behavior, loose fit, natural drape, and the supported front / true-side / rear appearance. Use only the trousers. Ignore the person, body identity, T-shirt, shoes, accessories, pose, original background and collage layout.

@TROUSERS_WAIST_POCKET — use as the authority for the upper trouser construction: elastic waistband appearance, front/side waist area, and the shape, angle and placement of the side-pocket opening. Do not redesign the pocket.

@TROUSERS_WAIST — use as the close-up authority for the waistband construction, including its broad elastic structure and multiple parallel horizontal stitched / gathered channels. Preserve this construction rather than simplifying it into a plain waistband.

@TROUSERS_CUFF — use as the authority for the exact lower-leg finish. The cuff is a separate attached ankle band. The main trouser leg is much wider than this cuff and carries substantial fabric volume above it, so the wide leg folds and overhangs above the band and normally partly hides it. Do not reinterpret the bottom as a conventional outwardly gathered elastic jogger hem.

GARMENT IDENTITY

Reconstruct only the garment that is actually supported by the references. It is one pair of black, very-wide, loose, high-volume trousers with a soft substantial drape and a matte-to-low-sheen surface.

Preserve the extreme width and volume. Do not narrow, taper, slim, straighten or modernize the silhouette into standard joggers.

Preserve the elastic waistband with its visible multi-row construction.

Preserve exactly two slightly angled side pockets. Do not add cargo pockets, patch pockets, zipper pockets or any back pockets.

Do not add a drawstring, exposed cord ends, eyelets, grommets, metal hardware, decorative seams, logos or other construction not supported by the references.

The lower cuff must remain structurally narrower than the main leg. The large leg volume must visibly descend over the cuff and partially cover it, especially in the neutral front and rear views. The cuff may be more legible in the side view, but it must still read as a separate attached band under an overhanging very-wide leg, not as a gathered elastic casing made from the whole leg opening.

OUTPUT

Create a single clean horizontal triptych on a seamless pure white studio background.

LEFT PANEL — exact front view.
CENTER PANEL — exact true side profile view.
RIGHT PANEL — exact rear view.

Show the same trousers at the same scale, same vertical position and same neutral three-dimensional volume in all three panels. Each panel must show the complete garment from waistband to cuffs with comfortable white margin around it.

Use ghost-mannequin / invisible-form product photography: the trousers should hold a realistic three-dimensional worn shape and internal volume as if supported by an invisible body, but absolutely no mannequin, human body, legs, skin, feet, shoes, shirt or accessories may be visible.

Keep the garment centered and isolated. No model. No hanger. No visible mannequin. No props. No floor line. No environmental context. No text, captions, borders, arrows, measurements or labels.

The three views must describe one identical SKU, not three redesigned variants. Construction, proportions, waistband, pockets, fabric behavior and cuff architecture must remain consistent across all panels.

Priority order: exact garment identity and construction first; correct three-view geometry second; clean catalog presentation third. Do not invent missing design features for visual completeness.
```

## Evidence boundary
This is a candidate prompt contract, not an OPERATIONAL_RULE. It encodes the current product truth and the user's requested canonical triptych task. Performance in Nano Banana Pro remains to be tested and recorded before promotion.
