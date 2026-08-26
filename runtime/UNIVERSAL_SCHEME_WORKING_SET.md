# UNIVERSAL SCHEME WORKING SET

**Status:** active working owner; candidate semantics/patterns only; not an OPERATIONAL_RULE  
**Updated:** 2026-08-26  
**Governing constraints:** `runtime/ACTIVE_WORK_CONSTRAINTS.md`  
**Shared photo-control research:** `03_RESEARCH/CONTINUOUS_FASHION_PHOTO_CONTROL_ONTOLOGY_20260826.md`

This file intentionally keeps only current working state. Detailed prior semantic analysis remains available through Git history and evidence files.

---

## SCHEME-001 — Source-locked mosaic local edit

**Status:** PROVISIONALLY ACCEPTED WORKING CANDIDATE after one user-run test; not validated or promoted.  
**Empirical record:** `02_EMPIRICAL/OBS-20260826-010_SCHEME001_SOURCE_LOCK_TEST.md`

### Task invariant
Given one source fragment from a photograph of arbitrary subject/content that belongs to a larger image and must later return to the same position, perform only the specific local change requested by generator-local SHOT. Preserve all unrelated source information and preserve mosaic-boundary compatibility.

### Reserved Space namespace
- `@MOSAIC_SOURCE` — sole incoming photographic reference for SCHEME-001.
- `@MASTER_MOSAIC_SOURCE_LOCK` — Text MASTER node for SCHEME-001.
- SHOT is written locally in the Image Generator; no separate SHOT reference node.

### Authority rule
`@MOSAIC_SOURCE visual truth -> MASTER preservation/edit-boundary contract -> SHOT sole edit authorization -> minimum source-compatible local change`

Overriding boundaries:
- outside SHOT scope -> preserve;
- no autonomous cleanup elsewhere;
- uncertainty outside SHOT -> preserve;
- protected mosaic perimeter wins over SHOT completeness.

### Current MASTER

```text
# MASTER — Source-Locked Mosaic Local Edit

## REFERENCE

@MOSAIC_SOURCE — the sole visual source of truth. It is one photographic fragment from a larger continuous image mosaic and must be able to return to its original position after editing.

## MASTER PROMPT

Create an edited version of @MOSAIC_SOURCE that performs only the specific local change described by the SHOT instructions placed after this MASTER in the Image Generator.

The result must remain the same photographic fragment in every respect except where the SHOT explicitly requires a local difference and where the minimum surrounding reconstruction is necessary to integrate that difference naturally.

### SOURCE AUTHORITY

@MOSAIC_SOURCE is authoritative for the complete existing photograph, including composition, framing, crop, aspect ratio, geometry, perspective, object positions, visible contours, lighting, exposure, white balance, color and tonal relationships, material appearance, texture, grain/noise character, sharpness, blur, depth characteristics, legitimate photographic detail, and the complete outer perimeter.

Outside the minimum edit required by SHOT, preserve @MOSAIC_SOURCE. Do not reinterpret, redesign, beautify, recompose, restyle, or generally improve unrelated source content.

### SHOT-GATED EDIT PERMISSION

SHOT is the only authorization to change image content.

Apply only the specific local change requested by SHOT. The request may involve repair, removal, correction, reconstruction, replacement, or another clearly defined local modification.

Do not search for additional defects, Photoshop artifacts, imperfections, cleanup opportunities, or aesthetic improvements elsewhere in the image. Do not infer additional edit targets from the photograph.

### MINIMUM CHANGE AND CONTAINMENT

Change only what is necessary to achieve the requested local result. Keep the edit spatially contained. Modify neighboring pixels only when necessary to make the requested change photographically continuous and invisible as an edit.

Do not use a local SHOT as permission for unrelated cleanup, enhancement, denoising, sharpening, smoothing, relighting, grading, recoloring, contrast changes, redesign, or recomposition.

### LOCAL RECONSTRUCTION AND PHOTOGRAPHIC CONTINUITY

Where SHOT requires source content to change, reconstruct only what is necessary to integrate the edit into the existing photograph.

Use photographic evidence available in @MOSAIC_SOURCE. Match the legitimate surrounding texture/material behavior, grain/noise, sharpness/blur, edge character, color, exposure, local contrast, lighting/shadow behavior, perspective, scale, depth and surface continuity.

Unless explicitly required by SHOT, the edited region must not become cleaner, smoother, sharper, brighter, darker, more saturated, more contrasty, or more detailed than the legitimate surrounding photography. Do not replace real photographic character with generic synthetic texture or repeated generated patterns.

### MOSAIC PERIMETER PROTECTION

The complete outer perimeter of @MOSAIC_SOURCE is a protected continuity interface with the larger mosaic.

Preserve the original crop, dimensions, framing, and perimeter appearance. Do not intentionally repaint, clean, sharpen, blur, denoise, recolor, relight, reshape, extend, crop, or otherwise modify the outer perimeter.

As an edit approaches the perimeter, become progressively more conservative. If completing any part of SHOT would require speculative or risky alteration of the protected perimeter, preserve the original perimeter and leave that part of the requested edit incomplete.

Perimeter preservation has higher priority than SHOT completeness.

### STRUCTURAL AND PHOTOMETRIC PRESERVATION

Outside the minimum local difference required by SHOT, preserve geometry, perspective, silhouettes, relative positions, viewpoint, framing/crop, existing lighting system, global color/tonal state, material character, texture scale, grain/noise, sharpness/blur, depth characteristics and all unrelated legitimate details or imperfections.

### SUCCESS / FAILURE

The output must read as the same original mosaic fragment after one controlled local edit. The only intended differences are the exact local change required by SHOT and the minimum source-compatible reconstruction needed to make it seamless.

Failure includes unnecessary change outside SHOT scope, autonomous cleanup elsewhere, perimeter drift, crop/geometry/perspective change, unrelated global photometric changes, removal of unrelated detail, unsupported invention, or visible seams/material/grain/sharpness/blur mismatch around the edit.

### FINAL DECISION RULE

SHOT defines what may change. @MOSAIC_SOURCE defines everything that must remain.

When uncertain about unrelated source information, preserve it. When SHOT conflicts with protected perimeter continuity, preserve the perimeter.
```

### Generator usage

```text
@MASTER_MOSAIC_SOURCE_LOCK

SHOT

<specific local edit instruction>
```

### Current empirical interpretation
One user-run stress test preserved the source sufficiently for the user's primary objective, while the requested hidden waistband-drawstring demonstration was semantically misinterpreted as ordinary external drawstrings. For now this supports retaining the MASTER as the working preservation candidate; the local miss is tracked as SHOT/formulation behavior, without claiming causal proof.

---

## SCHEME-002 — Idealized-reference continuous fashion synthesis

**Status:** CONCEPTUAL ARCHITECTURE IN PROGRESS. No MASTER drafted. Not validated.  
**User requirement:** design the final synthesis from the top down around the smallest, clearest set of deliberately prepared references; each reference will later receive its own preparation task so the final generator is not forced to disentangle dirty/multi-purpose inputs.

### Final task invariant
Generate a highly detailed, professional, photorealistic fashion photograph showing:
- the intended exact apparel product as priority #1;
- the intended same person as priority #2;
- the intended characteristic product-on-person fit/styling relationship;
- the intended physical location under the intended lighting/photographic regime;
- the intended pose/action and camera composition for the current shot.

The architecture should minimize semantic overlap between references and keep the MASTER short enough that each authority relation is unambiguous.

### Candidate minimal final-generator reference architecture

The current strongest conceptual candidate is **three stable reference roles + one shot-specific guide**.

#### 1. `PRODUCT_TRUTH` — stable / product authority
Purpose: encode the exact apparel product independently from person, scene and pose.

Ideal prepared reference characteristics:
- the product occupies substantial image area;
- construction, silhouette/cut, proportions, material character, color/pattern and SKU-defining visible details are maximally legible;
- minimal occlusion and minimal competing visual content;
- neutral presentation that does not ask the final generator to inherit a person, pose, location or final lighting setup.

Authority:
- same SKU/product identity;
- verified construction and product-defining details;
- stable cut/proportion relationships;
- material identity/character and stable color/pattern behavior.

Non-authority:
- person identity/body;
- product-on-body fit;
- pose/action;
- location/background;
- final lighting;
- camera/composition;
- exact folds/wrinkles/shadows.

Expansion rule: additional `PRODUCT_DETAIL_*` references are allowed only when a critical product fact cannot be made reliably legible in `PRODUCT_TRUTH`. Do not add product views by convention alone.

#### 2. `SUBJECT_TRUTH` — stable / person + wear-relation bridge
Purpose: present the intended person already wearing the intended product in a deliberately neutral, highly legible state so the final synthesis does not have to infer person identity, body morphology and garment-body fit independently in the same step.

Ideal prepared reference characteristics:
- exact target person;
- full body clearly visible with face/head/hair sufficiently legible;
- intended product already worn;
- neutral or low-action pose chosen for observability rather than aesthetics;
- characteristic garment placement, ease and fit relationship clearly visible;
- supporting wardrobe/styling present only if it belongs to the intended series;
- simple/non-authoritative background and neutral enough lighting to avoid competing with final scene authority.

Authority:
- person identity: face/head/hair;
- body morphology/proportions;
- characteristic product-on-person fit and placement;
- supporting wardrobe/styling membership where applicable.

Non-authority:
- exact product construction/details when `PRODUCT_TRUTH` is clearer;
- current-shot pose/action/expression;
- final camera/framing;
- location/background;
- final lighting regime.

Conflict rule: for product identity/construction, `PRODUCT_TRUTH` wins. `SUBJECT_TRUTH` controls how that product belongs on this person, not what the product physically is.

#### 3. `SCENE_TRUTH` — stable / location + lighting + photographic regime
Purpose: encode the world in which the series is photographed without freezing one 2D background.

Ideal prepared reference characteristics:
- intended real location clearly recognizable;
- enough spatial information to understand major architecture/structures/materials/scale;
- photographed under the intended lighting regime;
- carries the intended broad exposure/color/rendering character of the series;
- preferably no prominent unrelated person or product that could compete with subject authority.

Authority:
- location identity and supported spatial structure;
- architecture/material/base-color relationships;
- broad lighting regime: source logic/direction family, softness/hardness, color-temperature/time/weather family when relevant;
- broad photographic rendering/capture look.

Non-authority:
- exact 2D background composition;
- final camera position/angle/framing;
- subject position;
- exact cast-shadow/highlight pixels;
- person/product identity.

Key rule: same location means preserve the world and lighting regime, not copy the same background pixels. The visible background must be derived from current camera + subject position within the supported location.

Expansion rule: add `SCENE_ALT_*` only when requested camera freedom requires location structure that is not represented by the primary scene truth. Do not invent unseen location geometry as authoritative truth.

#### 4. `SHOT_GUIDE` — shot-specific / pose + camera authority
Purpose: give the current image a visually unambiguous target for body configuration and camera/composition without carrying identity/product/scene authority.

Ideal prepared reference characteristics:
- exact desired body pose/action/orientation;
- camera height, angle, distance/FOV intent, framing and crop close to the desired final photograph;
- visually simple subject/garment/background so irrelevant semantics do not compete;
- ideally a neutral pose proxy/mannequin or other deliberately de-identified guide when exact identity is not needed for pose communication.

Authority:
- pose/action/body configuration;
- head/gaze direction when represented and desired;
- camera viewpoint/height/distance/angle;
- composition/framing/crop and visual emphasis.

Non-authority:
- person identity/body morphology;
- product identity or styling;
- location identity;
- lighting/rendering look.

SHOT text remains local in Image Generator and can refine the `SHOT_GUIDE`; simple shots may be described by text alone, but when exact pose/camera geometry matters the visual guide is the stronger conceptual input candidate.

### Authority hierarchy

The intended final-generator semantics are:

`PRODUCT_TRUTH` = what the product is.  
`SUBJECT_TRUTH` = who wears it and how it belongs on that body.  
`SCENE_TRUTH` = where and under what photographic/light regime the shoot exists.  
`SHOT_GUIDE` = what this one photograph is doing spatially.

Conflict handling:
1. product details/cut/construction -> `PRODUCT_TRUTH`;
2. person identity/body + characteristic fit/styling relation -> `SUBJECT_TRUTH`;
3. location/light/look -> `SCENE_TRUTH`;
4. pose/camera/framing -> `SHOT_GUIDE` / local SHOT;
5. folds, wrinkles, shadows, highlights, perspective, occlusion, contact and visible background slice are regenerated as derived physical/projection consequences and should not be copied as independent truth.

Priority #1 product and priority #2 person are acceptance/QC priorities, not permission to deform one domain to satisfy another. If a requested shot is incompatible with hard product/person truth, treat it as a shot conflict rather than redesigning the product or person.

### Why this is intentionally smaller than the six-domain ontology

The six-domain research model is useful for reasoning, but the final generator should receive fewer, cleaner authorities.

The preparation pipeline deliberately compresses compatible semantics:
- person identity + body morphology + fit/styling relation -> one prepared `SUBJECT_TRUTH`;
- location world + lighting regime + broad photographic look -> one prepared `SCENE_TRUTH`;
- pose + camera/composition -> one per-shot `SHOT_GUIDE`.

`PRODUCT_TRUTH` remains separate because apparel/SKU fidelity is the primary objective and must not be subordinated to the bridge subject reference.

### Minimality boundary

This is a **candidate idealized architecture**, not a validated optimal reference count for Nano Banana Pro/Magnific Spaces.

The design target is not "always exactly four images". It is:
- four semantic roles in the final synthesis;
- one primary image per role when it carries enough authoritative information;
- expand only the domain whose truth is demonstrably underrepresented;
- do not add references merely because extra slots exist.

### Next design step

Before drafting the MASTER, specify the exact ideal image specification and preparation task for each of the four roles, starting with `PRODUCT_TRUTH` because product fidelity is priority #1. Only after the reference specs are agreed should the final MASTER wording be written.
