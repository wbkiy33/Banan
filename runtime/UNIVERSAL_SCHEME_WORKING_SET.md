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

## Shared preparation for the next continuous-fashion scheme

Do not draft the next MASTER until its input roles are mapped against the shared control ontology in `03_RESEARCH/CONTINUOUS_FASHION_PHOTO_CONTROL_ONTOLOGY_20260826.md`.

Current candidate top-level domains:
1. **PRODUCT TRUTH** — same apparel SKU/product; current QC priority #1.
2. **PERSON TRUTH** — same person: face/head/hair identity + body morphology; current QC priority #2.
3. **WEAR / STYLING RELATION** — outfit membership and garment-person fit relation; folds/drape remain pose-dependent.
4. **LOCATION WORLD** — same physical environment/spatial topology, not an identical 2D background.
5. **SERIES PHOTOGRAPHIC SYSTEM** — bounded lighting regime + rendering/capture look; exact shadows/highlights are derived, not locked.
6. **SHOT STATE** — pose/action/expression, subject position, camera/viewpoint/lens/framing/crop/focus and current photographic emphasis.

Every visual property should be classified before entering MASTER as one of:
- HARD IDENTITY;
- BOUNDED SERIES CONTINUITY;
- SHOT VARIABLE;
- DERIVED PHYSICS / PROJECTION.

Key anti-bloat rule: a semantic domain does **not** imply one separate image reference. Assign the smallest nonredundant reference set only after authority coverage and conflicts are understood.
