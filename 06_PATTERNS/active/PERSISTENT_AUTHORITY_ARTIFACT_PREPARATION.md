# PERSISTENT AUTHORITY ARTIFACT PREPARATION

**Status:** ACTIVE WORKING CONTRACT  
**Updated:** 2026-08-27  
**Scope:** SCHEME-002 / Magnific Spaces + Nano Banana Pro + apparel high-fidelity

## Purpose
Prepare persistent semantic authorities with maximum useful truth, minimum ambiguity and minimum unnecessary physical controls.

Persistent authorities:
- PRODUCT;
- CHARACTER;
- ENVIRONMENT;
- SERIES STYLE.

## General doctrine
For every authority separate:
1. truth owned by the authority;
2. information coverage required;
3. incidental information that must not become authority;
4. QC before acceptance;
5. minimum-sufficient downstream interface.

Semantic authority does not imply one physical node/reference. Apply the split gate from `DEC-20260827-014`; conceptual subdimensions alone do not justify extra artifacts.

Current narrow-build compiler hypothesis:

`ALL RELEVANT INPUTS + MINIMUM SEMANTIC SPEC -> ONE NARROW TASK -> FIXED OUTPUT CONTRACT`

Same-authority images may be processed jointly without per-image labels unless ambiguity/conflict/QC demonstrates a need for role mapping.

No English-by-default rule exists.

## Accepted triptych packaging policy
Under `DEC-20260827-015`, visual preparation artifacts in the CHARACTER and PRODUCT contours are **triptychs**.

- exactly three panels per accepted visual artifact;
- prefer consistent view order/directional logic across triptychs where useful;
- exact views may differ when another view better exposes the authority truth;
- CHARACTER currently uses exactly two visual triptychs;
- PRODUCT may use one or more triptychs, with additional artifacts justified by the split gate/information coverage.

Triptych packaging is a project requirement, not a universal model-optimality claim.

---

# CHARACTER

## Authority owned
CHARACTER owns exact person identity, face/head/skin/hair identity and stable body morphology/proportions. It does not own product, current pose/action, camera, environment, shot lighting or series style.

## Accepted representation

`CHARACTER = CHARACTER_FACE_ANCHOR + CHARACTER_BODY_ANCHOR + CHARACTER_IDENTITY`

### CHARACTER_FACE_ANCHOR — visual triptych
Accepted format:
- FRONT / 3/4 / PROFILE;
- head-and-shoulders;
- same person and scale;
- neutral expression;
- pure white background;
- soft even studio light;
- no labels/borders/additional elements.

Accepted build wording:
```text
Use all input images together to preserve the exact identity of the same person.

Create exactly three photorealistic head-and-shoulders studio portraits arranged horizontally:

LEFT — exact front view.
CENTER — 45° three-quarter view, turning to the person's left.
RIGHT — true 90° profile continuing in the same direction, with the nose pointing to the right side of the image.

The person must remain exactly the same across all three views.

Use identical framing in all three portraits: full head visible with a small margin above the hair, complete shoulders visible, lower crop at the upper chest, same head size and vertical position.

Neutral expression. Eye-level camera. Soft even studio lighting. Uniform pure white background.

Exactly three portraits only. No text, labels, borders or additional elements.
```

This wording remains English because it is the accepted tested wording; it does not establish an English preference.

### CHARACTER_BODY_ANCHOR — visual triptych
Accepted format:
- FRONT / 3/4 / SIDE;
- same person/body proportions;
- neutral standing state;
- fitted neutral measurement clothing;
- barefoot;
- pure white background;
- identical scale/camera geometry.

Accepted build wording:
```text
Use all input images together to reconstruct the exact same person.

Create exactly three photorealistic full-body studio photographs arranged horizontally on a pure white background:

LEFT — exact front view.
CENTER — 45° three-quarter view, turning to the person's left.
RIGHT — true 90° side view continuing in the same direction, with the person facing the right side of the image.

Keep exactly the same person and the same body proportions in all three views.

Use the same neutral standing position in every view: upright posture, arms relaxed slightly away from the torso, feet hip-width apart, head aligned with the body.

Use identical simple fitted clothing in all three views: plain matte medium-gray short-sleeve T-shirt, plain matte medium-gray mid-thigh shorts, barefoot.

Use identical framing and scale: complete body from head to feet fully visible, centered, equal margins above the head and below the feet, same body height in all three views.

Straight level camera, neutral perspective, soft even studio lighting, pure white seamless background.

Exactly three full-body photographs only. No text, labels, borders or additional elements.
```

### CHARACTER_IDENTITY — Text
```text
@CHARACTER_FACE_ANCHOR defines the exact face, head, skin and hair identity.
@CHARACTER_BODY_ANCHOR defines the exact body morphology, proportions and physical build.

They are the same person. Use both together and preserve this exact person in the requested result.

If they conflict, follow @CHARACTER_FACE_ANCHOR for face, head, skin and hair, and @CHARACTER_BODY_ANCHOR for body morphology, proportions and build.

Their triptych layout, white studio background, neutral preparation pose and preparation clothing are reference packaging only and must not be reproduced unless explicitly requested.
```

The two image triptychs + identity text are one CHARACTER authority. Rear/back truth remains underconstrained. Group is organizational; no fusion semantics are assumed.

`@FASHION_CHARACTER`: accepted for downstream work.

Deferred NEW CHARACTER work must converge to this same interface.

---

# PRODUCT

## Authority owned
PRODUCT owns exact SKU identity, construction/design details, material character, stable proportions/cut and supported silhouette/fit/volume truth. It does not own person identity, current pose/action, camera, environment, shot lighting, series style or exact pose-dependent fold pattern.

## Accepted preparation interface

`ALL RELEVANT PRODUCT VISUAL EVIDENCE + PRODUCT_SPEC -> PRODUCT_BUILD -> FASHION_PRODUCT`

### PRODUCT_SPEC
One text source for **what exact PRODUCT/SKU this is**.

May contain:
- product identity/category;
- verified construction/design facts;
- proportions/silhouette/stable fit/volume facts;
- material character when text is useful;
- verified absences/negative SKU facts;
- targeted distinctions/corrections for ambiguity or known redesign risk.

Does not own triptych layout, panel order, background, camera/framing, studio presentation or other output packaging.

`PRODUCT_TARGET + PRODUCT_CLARIFICATIONS` is not the current default interface; same-owner facts merge into `PRODUCT_SPEC` unless a real independent boundary is introduced.

### Visual evidence
Use all relevant authoritative PRODUCT images as first-class evidence. For several images of the same PRODUCT, joint processing without per-image labels is the default-simple path. Add source-role/precedence only for real ambiguity/conflict or measured benefit.

Construction, fit, material and detail are coverage dimensions, not mandatory separate artifacts.

### PRODUCT_BUILD
Execution contract for **what standardized PRODUCT artifact to produce now**.

It owns triptych packaging, current panel views/order, white studio presentation, scale/framing/alignment and packaging exclusions. It must not redefine product truth.

Canonical prompt contract:
- `06_PATTERNS/active/FASHION_PRODUCT_TRIPTYCH_PREPARATION.md`.

## PRODUCT physical representation
Every accepted visual PRODUCT artifact is a triptych.

A PRODUCT may use one or more triptychs. Add another only when nonredundant truth cannot be carried adequately by the current artifact and information coverage/QC justifies the split.

Current trousers case:
- one accepted `FASHION_PRODUCT`;
- FRONT / 3/4 / SIDE;
- accepted for downstream use.

`EXP-20260827-010` is optional/deferred evidence work, not an acceptance prerequisite.

---

# ENVIRONMENT
Objective established; detailed reusable preparation contract not yet accepted.

ENVIRONMENT should carry location identity, architecture/material truth and stable spatial relationships while avoiding accidental ownership of camera framing, person, PRODUCT and shot-specific state.

# SERIES STYLE
Objective established; detailed reusable preparation contract not yet accepted.

STYLE should carry stable photographic language without overriding factual PRODUCT/CHARACTER/ENVIRONMENT truth or current shot state.

## Current checkpoint
CHARACTER and current trousers PRODUCT preparation are accepted and should not be reopened without concrete downstream failure, explicit new asset work or backlog resumption.

Current case truth:
- `cases/FASHION_CASE_001/CASE.md`.
