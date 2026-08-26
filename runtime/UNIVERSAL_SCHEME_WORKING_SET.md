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
Given one arbitrary source fragment that belongs to a larger image and must later return to the same position, produce the same fragment after only the minimum necessary repair of genuine editing damage / broken local continuity. Preserve healthy source information and preserve reconnection compatibility with the larger mosaic.

The content of the source may vary; the scheme must not depend on a particular object, garment, person, location, or current reference image.

### Core semantic controls

1. **Single-source visual authority**
   - One source reference is the sole visual truth for composition, geometry, crop, object placement, lighting, color/tonal relationships, texture, sharpness/blur/noise character, material appearance, and legitimate visible detail.
   - The output is not a new interpretation of the source.

2. **Evidence-gated edit permission**
   - Editing is allowed only where there is a clearly supported defect or a valid local SHOT instruction.
   - Healthy or uncertain content is preservation-only.
   - Uncertainty resolves toward preservation rather than invention.

3. **Minimal-change / containment rule**
   - Apply the smallest edit required to restore continuity or satisfy a valid local instruction.
   - Do not propagate a local repair into unrelated regions.
   - No generalized enhancement, beautification, redesign, or cleanup of healthy areas.

4. **Source-supported reconstruction**
   - Reconstruct damaged content from source-supported surrounding context rather than invented scene semantics.
   - Local texture, material behavior, noise/grain, sharpness/blur, color, exposure, contrast, light/shadow behavior, perspective, depth, and edge character should remain continuous with legitimate neighboring source content.
   - A repaired area must not become systematically cleaner, sharper, smoother, brighter, more saturated, more contrasty, or more detailed than its legitimate context.

5. **Mosaic perimeter protection**
   - The complete outer perimeter is a protected continuity interface because the fragment must reconnect to a larger image.
   - The scheme should strongly bias against modifications near the perimeter.
   - If repairing a defect would require speculative perimeter modification, preservation of the source perimeter wins over repair completeness.
   - Crop, dimensions, framing, and perimeter appearance must remain compatible with reinsertion.

6. **Structural lock**
   - Preserve geometry, perspective, silhouettes/contours, relative positions, crop, framing, and viewpoint.
   - Restoration is not recomposition or geometric redesign.

7. **Photometric / rendering lock**
   - Preserve the existing lighting system and global color/tonal state.
   - Local repair may match damaged continuity, but the scheme does not authorize global relighting, grading, denoising, sharpening, contrast redesign, or other global enhancement.

8. **Legitimate-detail protection**
   - Existing legitimate detail, irregularity, texture, noise, material variation, and photographic imperfections are not defects by default.
   - Unsupported content must not be invented to make the image look more complete or aesthetically improved.

9. **Invisible-restoration output criterion**
   - The intended output relationship is: same source fragment, same visual system, with only supported repair differences.
   - A successful repair should be locally seamless and should not advertise an AI-generated or separately retouched region.

10. **MASTER / SHOT authority hierarchy**
   - Legacy `@LOCAL_AREA` and `@LOCAL_TASK` should not remain separate required MASTER-side reference nodes in the new topology.
   - Their semantic function moves to the generator-local SHOT: the SHOT may identify an area and request a narrowly scoped correction.
   - MASTER remains the higher-priority preservation contract.
   - SHOT can narrow or request an allowed edit but cannot grant general creative freedom or override source fidelity, perimeter protection, structural lock, or conservative reconstruction.

### Real value vs legacy verbosity

The highest-value content is the control hierarchy, not the exhaustive negative lists:

`SOURCE visual truth -> MASTER preservation/edit-permission contract -> SHOT local request -> minimal source-supported repair`

with two overriding safety principles:

- protected mosaic perimeter;
- uncertainty -> preserve.

Most legacy sections repeat the same constraints under different headings and can likely be compressed without losing semantics.

### Legacy noise / redundancy identified

Repeated concepts appear across SOURCE AUTHORITY, EDIT SCOPE, GEOMETRY LOCK, LIGHTING LOCK, COLOR LOCK, SOURCE FIDELITY, RETOUCHING CHARACTER, CHANGE ONLY, OUTPUT ROLE, FAILURE CONDITIONS, and the final decision rule. The following concepts recur many times and should be represented once or in a smaller number of authoritative sections:

- no scene reinterpretation / redesign;
- preserve geometry / crop / composition;
- preserve lighting / color / tone;
- preserve legitimate detail;
- no generalized enhancement;
- minimal local repair only;
- no unsupported invention;
- preserve when uncertain;
- maintain seamless texture/sharpness/noise continuity.

Long artifact-example lists (brush residue, clone artifacts, healing seams, halos, jagged masks, ghost pixels, etc.) are useful as examples but should not become the logical definition of allowed defects. The semantic rule is broader: **clearly identifiable non-source editing damage or clearly broken continuity caused by prior editing**.

Content-specific examples such as fabric details, body parts, props, product redesign, beauty retouch, cinematic grading, natural dirt, etc. are not universal control categories and should either be removed or generalized.

### Potential semantic tensions to resolve

1. **Meaning of “arbitrary source”**
   - UNKNOWN: does “can be anything” mean any photographic subject/content while remaining a photograph, or literally any raster image including illustration/graphics?
   - This matters because the legacy contract is strongly photographic (`grain`, `sensor noise`, `depth of field`, `material behavior`, etc.).

2. **Strength of “immediate surrounding context only”**
   - The legacy text restricts reconstruction to immediate surroundings. This is conservative but may be unnecessarily strict if another source-supported region inside the same fragment is the closest valid texture/structure analogue.
   - Candidate abstraction: use the nearest relevant source-supported context, preferring local continuity and never importing unsupported semantics.

3. **Perimeter vs defect repair precedence**
   - The intended precedence appears clear: perimeter preservation wins if repair would require speculative border modification.
   - This should become explicit rather than being distributed across several sections.

4. **SHOT edit scope**
   - New topology removes `@LOCAL_AREA` / `@LOCAL_TASK` as standalone inputs.
   - Need to decide whether SHOT is allowed only to request restoration/cleanup, or may request a deliberate local modification while still constrained by source fidelity elsewhere. This is a substantive contract boundary.

### Provisional role model

No final namespace reserved yet.

- `SOURCE_FRAGMENT` — conceptual role: sole incoming visual reference; authoritative visual truth.
- `SHOT` — generator-local text instruction; may specify optional target region + requested local operation.

Final `@...` identifiers must be globally unique across the new Space and will be assigned only after the scheme semantics are agreed.

### Candidate MASTER architecture (semantic only; not wording)

A clean future MASTER probably needs only these authoritative sections:

1. TASK / OUTPUT RELATIONSHIP
2. SOURCE AUTHORITY
3. EDIT PERMISSION + UNCERTAINTY RULE
4. RECONSTRUCTION / LOCAL MATCHING RULE
5. MOSAIC PERIMETER PROTECTION
6. STRUCTURAL + PHOTOMETRIC LOCKS
7. SHOT CONTRACT + PRECEDENCE
8. SUCCESS / FAILURE CRITERIA

This is a structural hypothesis for discussion, not a finalized prompt.
