# UNIVERSAL SCHEME WORKING SET

**Status:** active working analysis; candidate semantics only; not evidence and not an OPERATIONAL_RULE  
**Established:** 2026-08-26  
**Governing constraints:** `runtime/ACTIVE_WORK_CONSTRAINTS.md`

This file is the compact working owner for the universal schemes currently being reconstructed from legacy prompts. It records semantic analysis, unresolved questions, provisional role concepts, and namespace reservations before a clean MASTER is finalized.

---

## SCHEME-001 — Source-locked mosaic fragment restoration

### Input material
Legacy MASTER supplied by user: conservative Photoshop-fragment / mosaic-tile restoration with optional `@LOCAL_AREA` + `@LOCAL_TASK`.

### Status
SEMANTIC CONTRACT CLARIFIED. Clean MASTER not yet drafted/accepted.

### Task invariant
Given one source fragment from a photograph of arbitrary subject/content that belongs to a larger image and must later return to the same position, perform only the specific local change requested by the generator-local SHOT. Preserve all unrelated source information and preserve reconnection compatibility with the larger mosaic.

The photographic subject may be anything. The scheme must not depend on a particular object, garment, person, location, current reference image, or photographic genre.

### Confirmed workstream clarifications — 2026-08-26

1. **Source domain** — the incoming reference may be any photograph of any content. The contract remains photographic rather than media-neutral.
2. **Single SHOT contract** — defect repair, removal, correction, reconstruction, or another deliberate local modification are instances of one mechanism: SHOT specifies the intended local change; MASTER constrains execution and preserves everything else source-locked.
3. **No autonomous cleanup** — MASTER must not independently search for and repair other Photoshop artifacts, defects, or imperfections outside the SHOT-required edit. A visible defect elsewhere remains unchanged unless SHOT targets it.
4. **Perimeter precedence** — if an edit cannot be completed without risking alteration of the mosaic reconnection boundary, preservation of the original perimeter wins over task completeness.

### Core semantic controls

1. **Single-source visual authority**
   - One source reference is the sole visual truth for composition, geometry, crop, object placement, lighting, color/tonal relationships, texture, sharpness/blur/noise character, material appearance, and legitimate visible detail.
   - The output is not a new interpretation of the source.

2. **SHOT-gated edit permission**
   - SHOT is the only source of intentional edit permission.
   - SHOT may specify a local defect repair, removal, correction, reconstruction, or another narrowly defined local change.
   - The model must not infer additional edit targets elsewhere in the photograph.
   - A defect or previous Photoshop artifact outside the SHOT-required edit remains preservation-only.

3. **Minimal-change / containment rule**
   - Change only what is necessary to achieve the requested SHOT result.
   - Do not propagate the edit into unrelated regions.
   - No generalized enhancement, beautification, redesign, cleanup, relighting, grading, sharpening, denoising, or other unsolicited improvement.

4. **Source-supported local reconstruction**
   - Where SHOT requires pixels/content to change, reconstruct the edited region so it remains photographically continuous with the source.
   - Use photographic evidence available in the source; prefer the relevant surrounding context and do not import unsupported scene semantics.
   - Match legitimate texture, material behavior, grain/noise, sharpness/blur, color, exposure, contrast, light/shadow behavior, perspective, depth, and edge character.
   - The edited area must not become systematically cleaner, sharper, smoother, brighter, more saturated, more contrasty, or more detailed than the legitimate surrounding photography unless that difference is itself explicitly required by SHOT.

5. **Mosaic perimeter protection**
   - The complete outer perimeter is a protected continuity interface because the fragment must reconnect to a larger image.
   - Crop, dimensions, framing, and perimeter appearance must remain compatible with reinsertion.
   - Edits approaching the perimeter become progressively more conservative.
   - If completing SHOT would require speculative or risky modification of the protected boundary, preserve the source perimeter rather than complete that portion of the edit.
   - Perimeter preservation has higher priority than task completeness.

6. **Structural preservation outside the necessary edit**
   - Preserve geometry, perspective, silhouettes/contours, relative positions, crop, framing, and viewpoint except for the minimum local structural difference explicitly required by SHOT.
   - A local SHOT must not be interpreted as permission for recomposition or unrelated geometric redesign.

7. **Photometric / rendering preservation outside the necessary edit**
   - Preserve the existing lighting system and global color/tonal state.
   - Local reconstruction may alter pixels as necessary to integrate the requested change, but unrelated relighting, grading, denoising, sharpening, contrast redesign, or global enhancement is not authorized.

8. **Legitimate-detail protection**
   - Existing legitimate detail, irregularity, texture, noise, material variation, photographic imperfections, and even unrelated visible editing defects remain unchanged unless they are part of the requested SHOT operation.
   - Unsupported content must not be invented merely to make the image look more complete or aesthetically improved.

9. **Invisible-edit output criterion**
   - The intended output relationship is: same source fragment and same photographic system, differing only where SHOT requires change and where minimal reconstruction is necessary to integrate that change.
   - Edited regions should integrate seamlessly and should not advertise AI generation, patching, or separate retouching.

10. **MASTER / SHOT authority hierarchy**
   - Legacy `@LOCAL_AREA` and `@LOCAL_TASK` do not remain separate MASTER-side nodes in the new topology.
   - Their semantic function moves into the generator-local SHOT.
   - SHOT supplies the target and intended local difference.
   - MASTER supplies preservation boundaries, source authority, reconstruction discipline, containment, and perimeter protection.
   - SHOT can authorize a specific local difference from the source but cannot grant general creative freedom or authorize unrelated changes.

### Core control hierarchy

`SOURCE visual truth -> MASTER preservation/edit-boundary contract -> SHOT sole edit authorization -> minimum source-compatible local change`

Overriding principles:

- protected mosaic perimeter;
- outside SHOT scope -> preserve;
- uncertainty about unrelated source information -> preserve.

### Legacy noise / redundancy identified

The legacy prompt repeatedly restated the same preservation constraints across SOURCE AUTHORITY, EDIT SCOPE, BASE RESTORATION, GEOMETRY LOCK, LIGHTING LOCK, COLOR LOCK, SOURCE FIDELITY, OPTIONAL LOCAL INSTRUCTION, RETOUCHING CHARACTER, CHANGE ONLY, OUTPUT ROLE, FAILURE CONDITIONS, and the final decision rule.

The clean MASTER should represent each semantic rule once or in a small number of authoritative sections.

The long list of Photoshop artifacts is no longer a definition of the MASTER's autonomous cleanup scope, because autonomous cleanup has been rejected. Artifact types may only matter when SHOT explicitly asks for their correction.

Content-specific examples such as fabric details, body parts, props, product redesign, beauty retouch, cinematic grading, natural dirt, etc. are case noise and should be removed or generalized.

### Resolved semantic questions

1. **Arbitrary source** — any photographic subject/content; not arbitrary non-photographic raster media.
2. **Repair vs deliberate local modification** — one unified SHOT contract.
3. **Automatic cleanup outside SHOT** — rejected. No edit outside SHOT-required scope.
4. **Perimeter vs task completion** — protected perimeter wins when completion risks the mosaic seam.

### Provisional role model

No final namespace reserved yet.

- `SOURCE_FRAGMENT` — conceptual role: sole incoming photographic reference; authoritative visual truth.
- `SHOT` — generator-local text instruction specifying the intended local target/change.

Final `@...` identifiers must be globally unique across the new Space and will be assigned only after the scheme wording/namespace is agreed.

### Candidate MASTER architecture (semantic only; not wording)

A clean future MASTER likely needs these authoritative sections:

1. TASK / OUTPUT RELATIONSHIP
2. SOURCE AUTHORITY
3. SHOT-GATED EDIT PERMISSION
4. MINIMUM-CHANGE / CONTAINMENT
5. LOCAL RECONSTRUCTION / PHOTOGRAPHIC CONTINUITY
6. MOSAIC PERIMETER PROTECTION
7. STRUCTURAL + PHOTOMETRIC PRESERVATION
8. SUCCESS / FAILURE CRITERIA

This is a structural candidate for the next drafting step, not yet a finalized MASTER.
