# PERSISTENT AUTHORITY ARTIFACT PREPARATION

**Status:** ACTIVE WORKING CANDIDATE; not an `OPERATIONAL_RULE`  
**Updated:** 2026-08-27  
**Scope:** SCHEME-002 / Magnific Spaces + Nano Banana Pro + apparel high-fidelity

## Purpose
For each persistent semantic authority, prepare the most accurate, least ambiguous canonical representation that can carry that layer's truth into repeated generation.

Persistent authorities:
- PRODUCT;
- CHARACTER;
- ENVIRONMENT;
- SERIES STYLE.

The target is **maximum useful authority fidelity with minimum irrelevant/conflicting information**. A semantic authority may be represented by more than one physical channel when complementary information scales are materially useful.

## General preparation doctrine
For every persistent layer separate:
1. truth owned by that layer;
2. coverage needed to expose that truth;
3. incidental information that must not become authority;
4. QC required before acceptance;
5. the minimum-sufficient runtime interface used downstream.

A semantic authority does not imply one physical node/reference. Representation may use image references, multi-view artifacts, text or combinations. More inputs are not automatically better.

For narrow artifact-building tasks, current exact-stack test direction is **result-first prompting**:

`ALL INPUTS -> ONE NARROW TASK -> FIXED OUTPUT CONTRACT`

When all incoming images can be processed jointly without semantic ambiguity, do not spend runtime text explaining an internal reference map. Define the required output precisely and add only the minimum preservation/disambiguation needed. This is a working candidate supported by current CHARACTER runs, not a promoted universal rule.

---

# CHARACTER authority preparation

## Authority owned
CHARACTER owns:
- exact person identity;
- face/head/skin/hair identity;
- stable body morphology and proportions.

CHARACTER does **not** own:
- target product/SKU;
- current pose/action;
- camera/composition;
- environment;
- current lighting;
- series style.

Preparation clothing, neutral pose, white background, triptych layout and studio capture conditions are packaging only unless another contract explicitly promotes them.

## Current canonical CHARACTER representation candidate
CHARACTER is one semantic authority represented by exactly three complementary blocks:

`CHARACTER = CHARACTER_FACE_ANCHOR + CHARACTER_BODY_ANCHOR + CHARACTER_IDENTITY`

### 1. CHARACTER_FACE_ANCHOR — Image
Purpose: high-information face/head identity evidence.

Current accepted preparation format:
- horizontal triptych;
- FRONT / 3/4 / PROFILE;
- head-and-shoulders passport-like crop;
- same person, scale and camera geometry;
- neutral expression;
- pure white background;
- soft even studio light;
- no labels/borders/additional elements.

Current result-first build candidate:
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

### 2. CHARACTER_BODY_ANCHOR — Image
Purpose: stable body morphology/proportion evidence at full-body scale.

Current accepted preparation format:
- horizontal triptych;
- FRONT / 3/4 / SIDE;
- same exact person and body proportions;
- identical neutral standing state;
- fitted neutral measurement clothing;
- barefoot;
- identical scale and camera geometry;
- pure white background.

Current result-first build candidate:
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

### 3. CHARACTER_IDENTITY — Text
Purpose: semantic binding/disambiguation for the two visual artifacts. It is not a third visual description of the person.

Current accepted block:
```text
@CHARACTER_FACE_ANCHOR defines the exact face, head, skin and hair identity.
@CHARACTER_BODY_ANCHOR defines the exact body morphology, proportions and physical build.

They are the same person. Use both together and preserve this exact person in the requested result.

If they conflict, follow @CHARACTER_FACE_ANCHOR for face, head, skin and hair, and @CHARACTER_BODY_ANCHOR for body morphology, proportions and build.

Their triptych layout, white studio background, neutral preparation pose and preparation clothing are reference packaging only and must not be reproduced unless explicitly requested.
```

## CHARACTER runtime interface
The three blocks are one CHARACTER package, not three independent persistent authorities.

When full CHARACTER truth is required:
- use both image artifacts as first-class visual evidence when fidelity matters;
- use `CHARACTER_IDENTITY` as semantic binding/context;
- current task controls pose/action, clothing, environment, camera/composition and lighting unless another explicit authority controls one of them.

Do not assume Magnific Group membership performs semantic fusion. Group is currently treated as organization/container unless exact-stack evidence proves more. The model-level fusion happens when relevant text/images reach the downstream generator.

## CHARACTER QC
Accept only when:
1. both artifacts depict the same person;
2. face/head identity is internally stable across FACE views;
3. body morphology/proportions are internally stable across BODY views;
4. no meaningful perspective distortion changes morphology;
5. preparation clothing does not obscure body truth materially;
6. output packaging is clean and fixed;
7. no conflicting identity/body evidence is introduced.

Current known coverage limitation: rear/back identity and morphology remain underconstrained. Do not pretend the current FRONT/3/4/SIDE-PROFILE package contains exact rear truth.

## Current evidence status
The current case produced:
- a usable accepted `CHARACTER_FACE_ANCHOR` from the short result-first prompt;
- a good accepted `CHARACTER_BODY_ANCHOR` from the corresponding short result-first prompt.

Evidence:
- `02_EMPIRICAL/OBS-20260827-014_RESULT_FIRST_CHARACTER_PREPARATION.md`

This supports continuing the candidate but does not prove universal optimality of the prompts, triptych format or three-block package.

## Deferred CHARACTER backlog — NEW CHARACTER
Not active now.

Future work must implement a new-character entry path that:
1. starts from a semantic brief/specification;
2. establishes one exact visual person;
3. produces the same downstream canonical interface:
   `CHARACTER_FACE_ANCHOR + CHARACTER_BODY_ANCHOR + CHARACTER_IDENTITY`;
4. does not create a parallel incompatible CHARACTER definition.

Exact staging/order for NEW CHARACTER remains to be designed/tested later.

---

# PRODUCT authority preparation

**Current active next workstream.**

Objective: build the minimum necessary persistent PRODUCT representation that maximizes exact SKU truth while suppressing person/location/pose/style contamination.

The PRODUCT authority must preserve as needed:
- exact garment/SKU identity;
- construction and distinctive design details;
- stable silhouette/fit invariants supported by source truth;
- material character.

Do not assume a universal physical format or view count. The immediate task is to determine the **minimum necessary PRODUCT / clothing block** for downstream synthesis before expanding the reusable contract.

Current case truth remains in:
- `cases/FASHION_CASE_001/CASE.md`

---

# ENVIRONMENT authority preparation

Objective fixed; detailed reusable preparation contract not yet established.

The canonical ENVIRONMENT representation must maximize location identity, architecture/material truth and stable spatial relationships while minimizing accidental ownership of current camera framing, person, product and shot-specific lighting.

---

# SERIES STYLE authority preparation

Objective fixed; detailed reusable preparation contract not yet established.

The canonical SERIES STYLE representation must maximize stable photographic-language information while avoiding accidental ownership of person, SKU, location geometry, current pose or exact current camera placement.

A separate visual style artifact is optional.

---

## Validation status
This file is an active reusable candidate, not an `OPERATIONAL_RULE`.

Current CHARACTER interface is accepted for present workflow use but remains subject to downstream exact-stack validation. PRODUCT is the next active preparation problem.

Relevant research:
- `03_RESEARCH/NANO_BANANA_PRO_MULTIMODAL_REFERENCE_MECHANICS_20260827.md`
- `03_RESEARCH/COMPOSITE_CHARACTER_IDENTITY_PACKAGE_20260827.md`
- `03_RESEARCH/MAGNIFIC_SPACES_GROUP_SEMANTICS_20260827.md`

Active semantic contract:
- `06_PATTERNS/active/FASHION_CONTROL_ARCHITECTURE_V0_2.md`

Current case truth:
- `cases/FASHION_CASE_001/CASE.md`
