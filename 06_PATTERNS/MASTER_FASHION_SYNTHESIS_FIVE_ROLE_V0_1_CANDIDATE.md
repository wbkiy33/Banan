# MASTER — Five-Role Fashion Synthesis v0.1 CANDIDATE

**Status:** WORKING CANDIDATE / not validated / not an OPERATIONAL_RULE  
**Created:** 2026-08-26  
**Updated:** 2026-08-27  
**Scope:** Magnific Spaces + Nano Banana Pro + apparel high-fidelity  
**Purpose:** semantic final-synthesis contract for five deliberately separated authorities. This file documents the full authority model; under `DEC-20260827-011`, its full text is **not presumed to be the optimal runtime Image Generator prompt**. Preparation of the five authorities is handled by separate schemes.

## Task invariant

Create one new photograph of the exact intended character wearing the exact intended apparel product, inside the exact intended environment and lighting condition, photographed according to the intended photographic/camera style and the intended pose.

The scheme does not create or repair the five authorities. It combines them without allowing one authority to redefine another.

## Runtime compilation boundary

Separate the **semantic contract** in this file from the **runtime prompt** used for one generation.

Runtime target: the minimum sufficient current-task specification that preserves:
- the task invariant;
- required authority bindings/conflict boundaries;
- required success criteria;
- case-specific corrective details when evidence shows they are needed.

Do not repeat the full ontology merely because it exists. Do not remove required constraints merely to shorten the prompt. Visual References remain first-class inputs and should not be text-serialized redundantly without a reason.

Until controlled evidence exists, treat prompt detail as an experiment variable with three useful comparison classes:
- `MINIMAL` — task invariant + necessary role bindings/current-shot instructions;
- `BOUNDED` — MINIMAL + only material conflict/fidelity/derived-physics boundaries;
- `FULL CONTRACT` — the complete contract rendering below, retained as a baseline candidate.

No class is validated as universally superior.

## Space-wide reserved names

### Image references
- `@FASHION_PRODUCT`
- `@FASHION_CHARACTER`
- `@FASHION_ENVIRONMENT`

### Text references
- `@FASHION_STYLE`
- `@FASHION_POSE`

### MASTER Text node
- `@MASTER_FASHION_SYNTHESIS`

No `SHOT`, `PRODUCT_DETAILS`, `CHARACTER_DETAILS`, separate `CAMERA`, or separate `LIGHTING` authority exists in this v0.1 contract.

---

## Reference contracts

### `@FASHION_PRODUCT` — WHAT product

**Role:** sole authority for the apparel product itself.

The reference is deliberately prepared as a clear, correctly oriented, non-blurry product source in which the product and its fidelity-critical visible information are legible.

**Authoritative for:**
- exact product / SKU identity;
- visible construction and components;
- product-defining visible details;
- cut, silhouette and proportion relationships;
- material character;
- stable color/pattern information supported by the image.

**Not authoritative for:**
- person identity or body;
- pose;
- environment;
- lighting;
- photographic/camera style;
- exact pose-dependent folds, wrinkles, tension, shadows or highlights.

**Conflict rule:** whenever another reference incidentally shows clothing that differs from `@FASHION_PRODUCT`, product truth comes from `@FASHION_PRODUCT`.

**Evidence boundary:** separate garment/person inputs and explicit reference-role assignment are supported by official Google guidance. The exact ideal product-reference format remains experiment-required.

### `@FASHION_CHARACTER` — WHO

**Role:** sole authority for the person.

The reference is deliberately prepared as a clear, correctly oriented, non-blurry character source in which the identity and body information needed for the intended fashion image are legible. For a full-body task, the body proportions must be visible well enough to preserve them.

**Authoritative for:**
- exact person identity;
- face/head identity and individual facial features;
- intrinsic skin characteristics subject to scene lighting;
- hairline and hairstyle identity;
- body morphology and stable body proportions.

**Not authoritative for:**
- apparel/product identity, even if clothing is visible in the character reference;
- pose for the new image;
- environment;
- lighting;
- photographic/camera style.

**Conflict rule:** `@FASHION_CHARACTER` defines the body that wears the product; `@FASHION_PRODUCT` defines the product placed on that body. Clothing visible in `@FASHION_CHARACTER` cannot override `@FASHION_PRODUCT`.

**Evidence boundary:** character-consistency references and a separate full-body person input in fashion composition are supported by official Google guidance. The exact ideal character-reference format remains experiment-required.

### `@FASHION_ENVIRONMENT` — WHERE + LIGHT

**Role:** sole authority for the physical environment and the lighting regime.

The reference is deliberately prepared as a clear, correctly oriented, non-blurry environment source in which the intended location and intended lighting condition are visually legible.

**Authoritative for:**
- physical environment identity;
- recognizable architecture and fixed structural elements;
- materials and base material colors;
- supported scale and spatial relationships;
- lighting regime visible in the environment: source-direction logic, softness/hardness, color-temperature family, time/weather condition where relevant, and broad illumination/exposure relationship.

**Not authoritative for:**
- product identity;
- person identity;
- pose;
- camera specification;
- photographic capture style;
- one immutable 2D background view;
- pixel-identical shadows/highlights on the future character/product.

**Conflict rule:** all lighting instructions come from `@FASHION_ENVIRONMENT`. `@FASHION_STYLE` may change photographic capture/rendering character but may not relight the scene.

**Continuity rule:** preserve the same physical environment, not the same background pixels. The visible view of the environment may change according to the camera specification in `@FASHION_STYLE` while remaining spatially plausible for the same location. Shadows and highlights recompute naturally for the new character position and pose while remaining consistent with the environment's lighting regime.

**Evidence boundary:** an explicit background-environment reference role is supported by official Google guidance. Binding lighting exclusively to the environment reference is a Banan architecture choice requiring exact-stack testing.

### `@FASHION_STYLE` — HOW PHOTOGRAPHED + CAMERA

**Type:** Text reference.

**Role:** sole authority for photographic capture/rendering style and the complete camera specification.

This text defines, as needed:
- photographic medium / capture class;
- professional vs consumer capture character;
- photographic realism and finish level;
- camera type/look;
- lens / focal-length or field-of-view intent;
- camera position, height, distance and angle;
- framing, crop and composition;
- depth of field / focus behavior;
- grain/noise/sharpness character;
- retouching / finish character.

**Not authoritative for:**
- lighting direction, softness, color or time/weather condition — these come only from `@FASHION_ENVIRONMENT`;
- product identity;
- person identity;
- pose;
- environment identity.

**Current default intent for v0.1:** professional studio-grade photographic quality and professional fashion-shoot capture, even when the physical environment is an on-location setting. The content of this Text reference may later be replaced with another capture mode such as a smartphone photograph without changing the MASTER architecture.

**Conflict rule:** `@FASHION_STYLE` controls how the existing scene is photographed; it does not alter what the product/person/environment are and does not relight the environment.

**Evidence boundary:** official Google guidance explicitly treats style, camera angle, composition and depth of field as controllable prompt concepts. Combining all camera control into the `STYLE` Text reference is a Banan architecture choice requiring testing.

### `@FASHION_POSE` — HOW THE CHARACTER IS POSED

**Type:** Text reference.

**Role:** sole authority for the character's current pose/performance state.

This text defines, as needed:
- body pose and orientation;
- stance;
- arm/hand/leg placement;
- action or movement;
- head direction;
- gaze;
- facial expression when relevant.

**Not authoritative for:**
- person identity or body morphology;
- product identity;
- environment;
- lighting;
- camera/framing/composition;
- photographic style.

**Conflict rule:** use the requested pose without redesigning the product or changing the character's stable body identity. Product drape, folds, tension and visibility may change only as natural consequences of the pose.

**Evidence boundary:** official Google guidance supports explicit pose control and recommends a pose image for complex poses. This v0.1 intentionally uses a Text pose authority; whether difficult poses require a future visual pose reference remains experiment-required.

---

# FULL CONTRACT RENDERING — baseline candidate

The following text is the complete semantic rendering of the scheme. It is retained for documentation and as the `FULL CONTRACT` experiment baseline; it is not the default verbosity rule.

Create one new highly detailed, professional, photorealistic fashion photograph by combining the five declared authorities.

`@FASHION_PRODUCT` defines **what product** must appear.  
`@FASHION_CHARACTER` defines **who the person is**.  
`@FASHION_ENVIRONMENT` defines **where the photograph exists and how that environment is lit**.  
`@FASHION_STYLE` defines **how the photograph is captured, including the complete camera specification**.  
`@FASHION_POSE` defines **how the character is posed**.

Treat these roles as separate. Information outside a reference's declared role must not override the authority assigned to another reference.

## PRODUCT

Place the exact product from `@FASHION_PRODUCT` on the exact character from `@FASHION_CHARACTER`.

Preserve the product's established identity, construction, product-defining visible details, cut/proportions, material character and supported color/pattern information. The final image must depict the same product, not a similar redesign.

Adapt only pose-dependent drape, wrinkles, tension and occlusion as physically required by the character's body and `@FASHION_POSE`.

## CHARACTER

Preserve the exact person from `@FASHION_CHARACTER`: face/head identity, individual features, hair identity and stable body morphology/proportions.

Do not inherit clothing identity from the character reference when it conflicts with `@FASHION_PRODUCT`.

## ENVIRONMENT + LIGHTING

Place the character naturally inside the exact environment from `@FASHION_ENVIRONMENT`.

Preserve its recognizable architecture, structures, materials, supported scale/spatial logic and lighting regime.

Do not copy one fixed background frame. Show the physically plausible view of the same environment produced by the camera specification in `@FASHION_STYLE`.

Do not invent a second lighting design. Recompute character/product shadows, highlights, reflections and contact lighting naturally from the lighting regime already established by `@FASHION_ENVIRONMENT`.

## STYLE + CAMERA

Follow `@FASHION_STYLE` for the complete photographic capture specification: photographic quality/class, camera/lens language, viewpoint, camera position/height/distance/angle, framing/crop/composition, depth of field/focus and rendering/finish character.

`@FASHION_STYLE` changes how the scene is photographed, not the product, character, environment or lighting truth.

## POSE

Follow `@FASHION_POSE` for the character's body configuration, action, head/gaze direction and expression where specified.

Preserve the character's stable body identity and the product's physical construction while allowing physically plausible pose-dependent garment behavior.

## PHYSICAL SYNTHESIS

Generate as consequences of the five authorities rather than copying them mechanically from one reference:
- garment fit to the character's body;
- pose-dependent folds, drape, tension and compression;
- perspective and foreshortening;
- occlusion;
- ground/environment contact;
- shadows, highlights and reflections;
- the currently visible portion of the environment.

The result must read as one coherent real photograph, not a collage of reference fragments.

## AUTHORITY / CONFLICT ORDER

When information overlaps, resolve it by semantic role rather than by whichever reference is visually strongest:

1. apparel product identity/construction/details -> `@FASHION_PRODUCT`;
2. person identity/body morphology -> `@FASHION_CHARACTER`;
3. environment identity + lighting -> `@FASHION_ENVIRONMENT`;
4. photographic capture + all camera properties -> `@FASHION_STYLE`;
5. pose/performance -> `@FASHION_POSE`.

No lower role may redefine the truth owned by another role. If the requested camera or pose cannot be satisfied without materially redesigning the product or changing the person's identity, preserve product/person truth and approximate the requested camera/pose as closely as physically plausible.

## OUTPUT CRITERION

The output is successful when it reads as a real photograph of:
- the exact `@FASHION_CHARACTER`,
- wearing the exact `@FASHION_PRODUCT`,
- physically present in `@FASHION_ENVIRONMENT` under its lighting,
- photographed according to `@FASHION_STYLE`,
- in `@FASHION_POSE`.

Do not introduce an additional visual authority that is not one of these five roles.

---

## Candidate Magnific topology

### Image Generator / physical `Reference` input
Connect:
- `FASHION_PRODUCT`;
- `FASHION_CHARACTER`;
- `FASHION_ENVIRONMENT`.

### Text relations
The full `MASTER_FASHION_SYNTHESIS` Text node may retain the complete scheme contract and resolved references for documentation/testing.

The exact runtime text passed to Image Generator is a separate experiment variable. Direct use of:
```text
@MASTER_FASHION_SYNTHESIS
```
is retained only as the `FULL CONTRACT` baseline candidate, not as a validated default.

`MINIMAL` and `BOUNDED` runtime realizations must preserve the same semantic authority contract while emitting less text. Exact implementation through manual Text, Assistant compilation, nested/resolved mentions or direct generator mentions remains an exact-Magnific-Spaces implementation question and must be tested before promotion.

---

## Experiment backlog created by v0.1

1. Exact best prepared format for `@FASHION_PRODUCT`: isolation/background/view/scale and when additional product views are required.
2. Exact best prepared format for `@FASHION_CHARACTER`: one vs multiple identity views; full-body/face information balance.
3. Exact best prepared format and view coverage for `@FASHION_ENVIRONMENT`.
4. Whether lighting carried exclusively by `@FASHION_ENVIRONMENT` gives more controllable continuity than explicit lighting text or a separate lighting authority.
5. Whether all camera properties grouped into `@FASHION_STYLE` remain sufficiently controllable across different shots.
6. Best `@FASHION_STYLE` wording for professional studio-grade fashion photography; compare alternative capture classes later.
7. Text-only `@FASHION_POSE` versus visual pose reference for complex poses.
8. Whether one text pose taxonomy/classic-pose library improves repeatability.
9. Exact physical Reference count/allocation limits and marginal conflict cost in current Nano Banana Pro Spaces.
10. Nested MASTER relations vs direct generator mentions for the five roles.
11. Whether explicit text enumeration of SKU-critical features is needed in addition to an ideal prepared `@FASHION_PRODUCT`, as official high-fidelity guidance recommends describing critical details when preservation matters.
12. Controlled `MINIMAL` vs `BOUNDED` vs `FULL CONTRACT` runtime prompt comparison on the same references/settings/shot using SKU, character, environment, camera, pose and photographic-coherence QC.

No backlog item is a validated rule.
