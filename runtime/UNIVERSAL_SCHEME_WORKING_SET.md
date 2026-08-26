# UNIVERSAL SCHEME WORKING SET

**Status:** active working owner; candidate semantics/patterns only; not an OPERATIONAL_RULE  
**Updated:** 2026-08-26  
**Governing constraints:** `runtime/ACTIVE_WORK_CONSTRAINTS.md`

This file is intentionally compact. Full current MASTER candidates live in `06_PATTERNS/`; evidence/research remains in its own layers.

---

## SCHEME-001 — Source-locked mosaic local edit

**Status:** PROVISIONALLY ACCEPTED WORKING CANDIDATE after one user-run test; not validated or promoted.  
**Current MASTER:** `06_PATTERNS/MASTER_MOSAIC_SOURCE_LOCK_V1_0_CANDIDATE.md`  
**Empirical record:** `02_EMPIRICAL/OBS-20260826-010_SCHEME001_SOURCE_LOCK_TEST.md`

### Task invariant
Given one photographic mosaic fragment, perform only the specific local change requested by local SHOT while preserving all unrelated source information and mosaic-boundary compatibility.

### Reserved namespace
- `@MOSAIC_SOURCE`
- `@MASTER_MOSAIC_SOURCE_LOCK`

### Authority rule
`@MOSAIC_SOURCE -> MASTER preservation contract -> local SHOT sole edit authorization -> minimum source-compatible local change`

Boundaries:
- outside SHOT -> preserve;
- no autonomous cleanup;
- uncertainty outside SHOT -> preserve;
- protected perimeter wins over SHOT completeness.

---

## SCHEME-002 — Five-role final fashion synthesis

**Status:** MASTER v0.1 WORKING CANDIDATE; not validated or promoted.  
**Current MASTER:** `06_PATTERNS/MASTER_FASHION_SYNTHESIS_FIVE_ROLE_V0_1_CANDIDATE.md`  
**Architecture decisions:** `00_SYSTEM/DECISIONS/DEC-20260826-007.md`, `00_SYSTEM/DECISIONS/DEC-20260826-008.md`  
**Official reference-role research:** `03_RESEARCH/NANO_BANANA_PRO_OFFICIAL_REFERENCE_ROLE_GUIDANCE_20260826.md`  
**Current image-reference preparation spec:** `03_RESEARCH/FASHION_REFERENCE_IMAGE_PREPARATION_SPEC_V0_1.md`

### Task invariant
Create one new highly detailed professional photorealistic fashion photograph of the exact intended character wearing the exact intended apparel product, in the exact intended environment and its lighting, captured according to the intended photographic/camera style and intended pose.

This is a **final synthesis scheme**. It assumes the five authorities have already been deliberately prepared by separate upstream tasks. The MASTER's job is to combine them without semantic cross-control.

### Exactly five authorities

#### Persistent image references
1. `@FASHION_PRODUCT` — **WHAT product**. Sole authority for apparel/SKU identity, construction, product-defining visible details, cut/proportions, material and supported color/pattern truth.
2. `@FASHION_CHARACTER` — **WHO**. Sole authority for person identity, face/head/hair and stable body morphology/proportions. Clothing visible in this reference is not product authority.
3. `@FASHION_ENVIRONMENT` — **WHERE + LIGHT**. Sole authority for physical environment identity/spatial truth and lighting regime. It does not lock one 2D background projection.

#### Text references
4. `@FASHION_STYLE` — **HOW PHOTOGRAPHED + CAMERA**. Sole authority for photographic capture/rendering style and all camera properties: capture class, lens/FOV intent, viewpoint, position/height/distance/angle, framing/crop/composition, depth of field/focus and finish character. It cannot relight the scene.
5. `@FASHION_POSE` — **HOW THE CHARACTER IS POSED**. Sole authority for pose/performance: body configuration, stance, limbs, action, head/gaze and expression as specified.

#### MASTER node
- `@MASTER_FASHION_SYNTHESIS`

### Product-preparation boundary

`@FASHION_PRODUCT` is persistent once a prepared product asset passes source-QC. Raw/detail product references such as `@FPROD_SRC_*` and the prompt/process used to build the canonical product image are a temporary upstream preparation layer, not additional final-synthesis authorities.

Current trousers build artifact:
- `04_EXPERIMENTS/FASHION_PRODUCT_TROUSERS_CASE_001_TEMP_BUILD.md`

Current chosen trousers target: one product-only front / true-side / rear triptych on white with realistic 3D garment volume and no visible person/mannequin. This is the chosen current asset format, not a proven universal optimum.

### Explicit exclusions in v0.1
There is no separate:
- `SHOT`;
- `PRODUCT_DETAILS`;
- `CHARACTER_DETAILS`;
- `CAMERA`;
- `LIGHTING`.

`CAMERA` belongs only to `@FASHION_STYLE`.  
`LIGHTING` belongs only to `@FASHION_ENVIRONMENT`.

No additional authority should be added defensively. A future extra role requires a demonstrated information/control gap and an explicit architecture decision.

### Synthesis rule

`PRODUCT + CHARACTER + ENVIRONMENT + STYLE + POSE -> one coherent photograph`

Derived rather than separately locked:
- product fit to the character body;
- pose-dependent drape/folds/tension;
- perspective/foreshortening;
- occlusion/contact;
- shadows/highlights/reflections;
- currently visible portion of the environment.

### Conflict routing
1. product identity/construction/details -> `@FASHION_PRODUCT`;
2. person identity/body -> `@FASHION_CHARACTER`;
3. environment + lighting -> `@FASHION_ENVIRONMENT`;
4. photographic capture + all camera properties -> `@FASHION_STYLE`;
5. pose/performance -> `@FASHION_POSE`.

A role may change only what it owns. It may not redefine another role's truth.

### Current candidate Magnific topology

Physical Image Generator `Reference` inputs:
- `FASHION_PRODUCT`;
- `FASHION_CHARACTER`;
- `FASHION_ENVIRONMENT`.

`MASTER_FASHION_SYNTHESIS` contains resolved references to all five authorities. Candidate Image Generator prompt:

```text
@MASTER_FASHION_SYNTHESIS
```

Exact nested/resolved Text-reference propagation versus direct generator mention remains UNKNOWN and requires exact-stack testing.

### Active experiment backlog
1. Ideal prepared format for PRODUCT across apparel generally; current trousers use the selected triptych asset format.
2. Ideal prepared format / number of views for CHARACTER.
3. Ideal prepared format / location coverage for ENVIRONMENT.
4. ENVIRONMENT-only lighting control vs alternatives.
5. Full CAMERA-inside-STYLE controllability.
6. Best professional studio-grade STYLE wording.
7. Text-only POSE vs visual pose reference for complex poses.
8. Classic-pose taxonomy/library repeatability.
9. Exact Spaces reference-budget effects.
10. Nested MASTER relations vs direct generator mentions.
11. Whether ideal PRODUCT alone is enough or SKU-critical details still need explicit product-specific text, per official high-fidelity guidance.
12. Single coherent reference image vs multi-view/contact-sheet preparation where one role needs broader truth coverage.
