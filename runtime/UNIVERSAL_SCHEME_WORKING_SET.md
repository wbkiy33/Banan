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
SEMANTIC ANALYSIS IN PROGRESS. No new MASTER accepted yet.

### Task invariant extracted from the legacy prompt
Given one source fragment from a photograph of arbitrary subject/content that belongs to a larger image and must later return to the same position, produce the same fragment after only the permitted minimum repair / local modification. Preserve healthy source information and preserve reconnection compatibility with the larger mosaic.

The photographic subject may be anything. The scheme must not depend on a particular object, garment, person, location, current reference image, or photographic genre.

### Confirmed workstream clarifications — 2026-08-26

1. **Source domain** — the incoming reference may be any **photograph of any content**. The contract remains photographic rather than media-neutral.
2. **Single SHOT contract** — restoration of a local defect and a deliberate local change such as removing/correcting a specific element are not separate contract types. They are instances of the same mechanism: SHOT specifies the intended local change; MASTER keeps everything outside the necessary edit source-locked.
3. **Perimeter precedence** — if an edit cannot be completed without risking alteration of the mosaic reconnection boundary, preservation of the original perimeter wins over repair completeness.

### Core semantic controls

1. **Single-source visual authority**
   - One source reference is the sole visual truth for composition, geometry, crop, object placement, lighting, color/tonal relationships, texture, sharpness/blur/noise character, material appearance, and legitimate visible detail.
   - The output is not a new interpretation of the source.

2. **Constrained edit permission**
   - The MASTER permits only supported restoration work and the specific local change requested by SHOT.
   - SHOT may identify a local region and request a defect repair, removal, correction, or other deliberate local modification.
   - A SHOT request is permission to change only what is necessary for that requested local result; it is not permission for generalized improvement or unrelated changes.
   - Healthy or uncertain content outside the necessary edit is preservation-only.
   - Uncertainty resolves toward preservation rather than invention.

3. **Minimal-change / containment rule**
   - Apply the smallest edit required to restore continuity or satisfy SHOT.
   - Do not propagate a local correction into unrelated regions.
   - No generalized enhancement, beautification, redesign, or cleanup of healthy areas.

4. **Source-supported reconstruction**
   - Reconstruct changed/damaged content from photographic evidence available in the source rather than importing unsupported scene semantics.
   - Prefer local continuity; use source-supported context sufficient to preserve the existing photographic system.
   - Texture, material behavior, grain/noise, sharpness/blur, color, exposure, contrast, light/shadow behavior, perspective, depth, and edge character should remain continuous with legitimate source content.
   - A repaired/modified area must not become systematically cleaner, sharper, smoother, brighter, more saturated, more contrasty, or more detailed than the legitimate surrounding photography unless that difference is explicitly required by the local SHOT itself.

5. **Mosaic perimeter protection**
   - The complete outer perimeter is a protected continuity interface because the fragment must reconnect to a larger image.
   - Crop, dimensions, framing, and perimeter appearance must remain compatible with reinsertion.
   - Corrections approaching the perimeter become progressively more conservative.
   - If an edit would require speculative or risky modification of the protected boundary, preserve the source perimeter rather than complete the edit.
   - Perimeter preservation has higher priority than repair completeness or local-task completeness.

6. **Structural lock outside the necessary edit**
   - Preserve geometry, perspective, silhouettes/contours, relative positions, crop, framing, and viewpoint except for the minimum local structural change explicitly required by SHOT.
   - A local SHOT must not be interpreted as permission for recomposition or unrelated geometric redesign.

7. **Photometric / rendering lock outside the necessary edit**
   - Preserve the existing lighting system and global color/tonal state.
   - Local reconstruction may alter pixels as required to make the requested change photographically continuous, but the scheme does not authorize unrelated relighting, grading, denoising, sharpening, contrast redesign, or global enhancement.

8. **Legitimate-detail protection**
   - Existing legitimate detail, irregularity, texture, noise, material variation, and photographic imperfections are not defects by default.
   - Unsupported content must not be invented merely to make the image look more complete or aesthetically improved.
   - Content explicitly targeted by SHOT may change; this does not reduce protection of unrelated legitimate source detail.

9. **Invisible-edit output criterion**
   - The intended output relationship is: the same source fragment and the same photographic system, differing only where restoration or the explicit local SHOT requires change.
   - Edited regions should integrate seamlessly and should not advertise AI generation, patching, or separate retouching.

10. **MASTER / SHOT authority hierarchy**
   - Legacy `@LOCAL_AREA` and `@LOCAL_TASK` do not remain separate MASTER-side nodes in the new topology.
   - Their semantic function moves into the generator-local SHOT.
   - SHOT supplies the target/local intention; MASTER supplies the preservation boundaries and editing discipline.
   - This is one unified contract, not separate “restoration” and “deliberate edit” modes.
   - SHOT may authorize a specific local difference from the source, but it cannot grant general creative freedom or override perimeter protection, minimum-change containment, global source fidelity, or preservation of unrelated content.

### Real value vs legacy verbosity

The highest-value content is the control hierarchy, not the exhaustive negative lists:

`SOURCE visual truth -> MASTER preservation/edit-boundary contract -> SHOT specific local intention -> minimum source-compatible edit`

with two overriding principles:

- protected mosaic perimeter;
- uncertainty outside the requested/clearly damaged edit -> preserve.

Most legacy sections repeat the same constraints under different headings and can likely be compressed without losing semantics.

### Legacy noise / redundancy identified

Repeated concepts appear across SOURCE AUTHORITY, EDIT SCOPE, GEOMETRY LOCK, LIGHTING LOCK, COLOR LOCK, SOURCE FIDELITY, RETOUCHING CHARACTER, CHANGE ONLY, OUTPUT ROLE, FAILURE CONDITIONS, and the final decision rule. The following concepts recur many times and should be represented once or in a smaller number of authoritative sections:

- no unrelated scene reinterpretation / redesign;
- preserve geometry / crop / composition outside the necessary local edit;
- preserve global lighting / color / tone;
- preserve unrelated legitimate detail;
- no generalized enhancement;
- minimum contained edit only;
- no unsupported invention;
- preserve when uncertain outside the intended edit;
- maintain seamless texture/sharpness/noise continuity.

Long artifact-example lists (brush residue, clone artifacts, healing seams, halos, jagged masks, ghost pixels, etc.) are useful as examples but should not become the logical definition of allowed defects. The semantic rule is broader: **clearly identifiable prior-editing damage or clearly broken photographic continuity**.

Content-specific examples such as fabric details, body parts, props, product redesign, beauty retouch, cinematic grading, natural dirt, etc. are not universal control categories and should be removed or generalized.

### Resolved semantic tensions

1. **Meaning of “arbitrary source” — RESOLVED**
   - Any photographic subject/content; not arbitrary non-photographic raster media.

2. **SHOT edit scope — RESOLVED**
   - One unified local-change contract. A SHOT may request repair, removal, correction, or another specific local modification. The type of requested local change does not create a different MASTER contract.

3. **Perimeter vs edit precedence — RESOLVED**
   - Protected perimeter preservation wins whenever completing the requested repair/change would risk the mosaic seam.

### Remaining semantic point for discussion

**Automatic base restoration outside the SHOT target** — the legacy MASTER says base restoration is always active, meaning it may independently find and repair clearly identifiable Photoshop artifacts anywhere in the fragment even when SHOT targets a different local change.

Two possible interpretations remain to be intentionally resolved:
- keep this behavior: MASTER performs conservative automatic cleanup of obvious editing artifacts across the fragment, plus the local SHOT request;
- narrow behavior: SHOT defines the only intentional edit region, while MASTER acts primarily as preservation/continuity discipline around that edit.

This is not the same as the already-resolved repair-vs-removal distinction. It determines whether edits may occur outside the SHOT target at all.

### Provisional role model

No final namespace reserved yet.

- `SOURCE_FRAGMENT` — conceptual role: sole incoming photographic reference; authoritative visual truth.
- `SHOT` — generator-local text instruction specifying the intended local target/change when needed.

Final `@...` identifiers must be globally unique across the new Space and will be assigned only after the scheme semantics are agreed.

### Candidate MASTER architecture (semantic only; not wording)

A clean future MASTER probably needs only these authoritative sections:

1. TASK / OUTPUT RELATIONSHIP
2. SOURCE AUTHORITY
3. EDIT PERMISSION + UNCERTAINTY RULE
4. LOCAL RECONSTRUCTION / PHOTOGRAPHIC CONTINUITY
5. MOSAIC PERIMETER PROTECTION
6. STRUCTURAL + PHOTOMETRIC PRESERVATION
7. SHOT CONTRACT + PRECEDENCE
8. SUCCESS / FAILURE CRITERIA

This is a structural hypothesis for discussion, not a finalized prompt.
