# UNIVERSAL SCHEME WORKING SET

**Status:** active working analysis; candidate semantics only; not evidence and not an OPERATIONAL_RULE  
**Established:** 2026-08-26  
**Governing constraints:** `runtime/ACTIVE_WORK_CONSTRAINTS.md`

This file is the compact working owner for the universal schemes currently being reconstructed from legacy prompts. It records semantic analysis, unresolved questions, provisional role concepts, namespace reservations, and current candidate MASTER text before empirical acceptance.

---

## SCHEME-001 — Source-locked mosaic local edit

### Input material
Legacy MASTER supplied by user: conservative Photoshop-fragment / mosaic-tile restoration with optional `@LOCAL_AREA` + `@LOCAL_TASK`.

### Status
CLEAN MASTER v1.0 CANDIDATE DRAFTED. Not yet empirically accepted.

### Task invariant
Given one source fragment from a photograph of arbitrary subject/content that belongs to a larger image and must later return to the same position, perform only the specific local change requested by the generator-local SHOT. Preserve all unrelated source information and preserve reconnection compatibility with the larger mosaic.

The photographic subject may be anything. The scheme must not depend on a particular object, garment, person, location, current reference image, or photographic genre.

### Confirmed workstream clarifications — 2026-08-26

1. **Source domain** — the incoming reference may be any photograph of any content. The contract remains photographic rather than media-neutral.
2. **Single SHOT contract** — defect repair, removal, correction, reconstruction, or another deliberate local modification are instances of one mechanism: SHOT specifies the intended local change; MASTER constrains execution and preserves everything else source-locked.
3. **No autonomous cleanup** — MASTER must not independently search for and repair other Photoshop artifacts, defects, or imperfections outside the SHOT-required edit. A visible defect elsewhere remains unchanged unless SHOT targets it.
4. **Perimeter precedence** — if an edit cannot be completed without risking alteration of the mosaic reconnection boundary, preservation of the original perimeter wins over task completeness.

### Reserved Space namespace

- `@MOSAIC_SOURCE` — sole incoming photographic reference for SCHEME-001.
- `@MASTER_MOSAIC_SOURCE_LOCK` — Text MASTER node for SCHEME-001.
- SHOT is not a separate reference node; it is written locally in the Image Generator after `@MASTER_MOSAIC_SOURCE_LOCK`.

These names are reserved and must not be reused for another role anywhere in the new Space.

### Reference authority

**`@MOSAIC_SOURCE`**
- **Authoritative layers:** complete source appearance outside the SHOT-required local change: composition, framing, crop, aspect ratio, geometry, perspective, object positions, contours, lighting, exposure, white balance, color/tonal relationships, material appearance, texture, grain/noise character, sharpness/blur, depth characteristics, legitimate visible detail, and complete outer perimeter.
- **Non-authority boundary:** it does not prevent the exact local difference explicitly required by SHOT.
- **Variable layer:** only the minimum region/content necessary to execute SHOT and integrate that change photographically.
- **Conflict rule:** SHOT may authorize a local difference, but source preservation wins everywhere outside that necessary edit; protected perimeter preservation wins even over SHOT completion.

### Core control hierarchy

`@MOSAIC_SOURCE visual truth -> @MASTER_MOSAIC_SOURCE_LOCK preservation/edit-boundary contract -> local SHOT sole edit authorization -> minimum source-compatible local change`

Overriding principles:
- protected mosaic perimeter;
- outside SHOT scope -> preserve;
- uncertainty about unrelated source information -> preserve.

---

# MASTER — Source-Locked Mosaic Local Edit v1.0 CANDIDATE

## REFERENCE

**@MOSAIC_SOURCE** — the sole visual source of truth. It is one photographic fragment from a larger continuous image mosaic and must be able to return to its original position after editing.

## MASTER PROMPT

Create an edited version of @MOSAIC_SOURCE that performs only the specific local change described by the SHOT instructions placed after this MASTER in the Image Generator.

The result must remain the same photographic fragment in every respect except where the SHOT explicitly requires a local difference and where the minimum surrounding reconstruction is necessary to integrate that difference naturally.

### SOURCE AUTHORITY

@MOSAIC_SOURCE is authoritative for the complete existing photograph, including composition, framing, crop, aspect ratio, geometry, perspective, object positions, visible contours, lighting, exposure, white balance, color and tonal relationships, material appearance, texture, grain/noise character, sharpness, blur, depth characteristics, legitimate photographic detail, and the complete outer perimeter.

Do not reinterpret, redesign, beautify, recompose, restyle, or generally improve the source.

Outside the minimum edit required by SHOT, preserve @MOSAIC_SOURCE.

### SHOT-GATED EDIT PERMISSION

The SHOT is the only authorization to change image content.

Apply only the specific local change requested by SHOT. The request may involve repair, removal, correction, reconstruction, replacement, or another clearly defined local modification.

Do not search for additional defects, Photoshop artifacts, imperfections, cleanup opportunities, or aesthetic improvements elsewhere in the image.

A defect or imperfection outside the SHOT-required edit must remain unchanged.

Do not infer additional edit targets from the photograph.

### MINIMUM CHANGE AND CONTAINMENT

Change only what is necessary to achieve the requested local result.

Keep the edit spatially contained. Do not propagate it into unrelated regions.

Modify neighboring pixels only when necessary to make the requested change photographically continuous and invisible as an edit.

Do not use a local SHOT as permission for global or unrelated cleanup, enhancement, denoising, sharpening, smoothing, relighting, grading, recoloring, contrast changes, redesign, or recomposition.

### LOCAL RECONSTRUCTION AND PHOTOGRAPHIC CONTINUITY

Where SHOT requires source content to change, reconstruct only what is necessary to integrate the edit into the existing photograph.

Use photographic evidence available in @MOSAIC_SOURCE. Prefer relevant surrounding source context and do not invent unsupported scene semantics.

Match the legitimate surrounding photographic system, including as applicable:
- texture and material behavior;
- grain and photographic noise character;
- sharpness, blur, edge softness, and depth characteristics;
- color, exposure, local contrast, and tonal relationships;
- light direction, shadow behavior, and highlight behavior;
- perspective, scale, surface continuity, and spatial depth.

Unless explicitly required by SHOT, the edited region must not become cleaner, smoother, sharper, brighter, darker, more saturated, more contrasty, or more detailed than the legitimate surrounding photography.

Do not replace real photographic character with generic synthetic texture or repeated generated patterns.

### MOSAIC PERIMETER PROTECTION

The complete outer perimeter of @MOSAIC_SOURCE is a protected continuity interface with the larger mosaic.

Preserve the original crop, dimensions, framing, and perimeter appearance.

Do not intentionally repaint, clean, sharpen, blur, denoise, recolor, relight, reshape, extend, crop, or otherwise modify the outer perimeter.

As an edit approaches the perimeter, become progressively more conservative.

If completing any part of SHOT would require speculative or risky alteration of the protected perimeter, preserve the original perimeter and leave that part of the requested edit incomplete.

Perimeter preservation has higher priority than SHOT completeness.

### STRUCTURAL AND PHOTOMETRIC PRESERVATION

Outside the minimum local difference required by SHOT, preserve:
- geometry, perspective, silhouettes, contours, relative positions, viewpoint, framing, and crop;
- the existing lighting system, exposure, white balance, color relationships, tonal balance, contrast structure, shadow behavior, and highlight behavior;
- existing material character, texture scale, grain/noise, local sharpness, local blur, and depth characteristics;
- all unrelated legitimate photographic details, irregularities, imperfections, and even unrelated visible editing defects.

Do not create unrelated changes merely because they appear more plausible, cleaner, more realistic, or more aesthetically pleasing.

### SUCCESS CRITERION

The output must read as the same original mosaic fragment after one controlled local edit.

The only intended differences from @MOSAIC_SOURCE are:
1. the exact local change required by SHOT; and
2. the minimum source-compatible reconstruction necessary to make that change seamless.

Everything else remains source-locked.

### FAILURE CONDITIONS

The result is incorrect if it:
- changes content outside the necessary SHOT scope;
- autonomously repairs or cleans unrelated defects;
- alters the protected perimeter or mosaic compatibility;
- changes crop, framing, dimensions, geometry, perspective, viewpoint, or unrelated object positions;
- introduces global lighting, color, tonal, sharpness, blur, noise, or texture changes;
- removes unrelated legitimate detail or imperfections;
- invents unsupported content outside what is necessary for the local reconstruction;
- produces visible seams, halos, patch boundaries, material mismatch, grain mismatch, sharpness mismatch, blur mismatch, or synthetic-looking texture around the edit.

### FINAL DECISION RULE

SHOT defines what may change. @MOSAIC_SOURCE defines everything that must remain.

When uncertain whether an unrelated source element should change, preserve it.

When SHOT conflicts with protected perimeter continuity, preserve the perimeter.

---

## Generator usage

Use in the Image Generator as:

`@MASTER_MOSAIC_SOURCE_LOCK`

`SHOT`

`<specific local edit instruction>`

SHOT should state the desired local result as directly as possible. It does not need a separate `@LOCAL_AREA` or `@LOCAL_TASK` node; location and requested change are expressed in the local generator instruction itself.

## Candidate assessment

This v1.0 is a semantic cleanup and restructuring of the legacy MASTER. It is not yet a validated Nano Banana Pro performance rule. Empirical use should determine whether further compression, stronger wording, or additional failure constraints materially improve source preservation and local-edit fidelity.
