# MASTER — Source-Locked Mosaic Local Edit v1.0 CANDIDATE

**Status:** PROVISIONALLY ACCEPTED WORKING CANDIDATE after one user-run test; not validated or promoted  
**Date:** 2026-08-26  
**Scope:** Magnific Spaces + Nano Banana Pro; universal photographic mosaic-fragment local edit

## Reserved Space namespace
- `@MOSAIC_SOURCE` — sole incoming photographic reference.
- `@MASTER_MOSAIC_SOURCE_LOCK` — Text MASTER node.
- SHOT is written locally in the Image Generator; no separate SHOT reference node.

## MASTER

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

## Generator usage

```text
@MASTER_MOSAIC_SOURCE_LOCK

SHOT

<specific local edit instruction>
```

## Evidence

See `02_EMPIRICAL/OBS-20260826-010_SCHEME001_SOURCE_LOCK_TEST.md`.

One user-run stress test preserved the source sufficiently for the user's primary objective while missing the intended hidden drawstring semantics. This supports retaining the preservation MASTER as a working candidate only; it is not causal proof or a validated universal rule.