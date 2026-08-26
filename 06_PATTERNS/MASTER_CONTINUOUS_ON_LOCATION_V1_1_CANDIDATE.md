# MASTER v1.1 CANDIDATE — Continuous On-Location Fashion Photoshoot

**Status:** ACTIVE CANDIDATE / not validated  
**Created:** 2026-08-26  
**Source:** `OBS-20260826-003` + `02_EMPIRICAL/P2_MASTER_PROMPT_ANALYSIS.md`  
**Exact surface:** Magnific Spaces + Nano Banana Pro  
**Evidence class:** reusable prompt pattern candidate; effectiveness remains HYPOTHESIS pending matched tests

## Current Magnific integration — corrected 2026-08-26

Per `DEC-20260826-002`, v1.1 remains the active MASTER candidate. The prior attempt to supersede it with v1.2 was premature.

Current technically supported topology:

```text
CURRENT_SHOT Text
        │
        │ actual UI-resolved @mention inside MASTER
        ▼
MASTER Text
        │
        │ Text output
        ▼
Image Generator: Prompt

BASE / outfit-body image source(s) ─┐
MODEL_ID image source(s) ────────────┼──> Image Generator: Reference
LOCATION image source(s) ────────────┘
```

Only one integration correction is made to the prompt contract now: the historical CURRENT_SHOT placeholder is replaced in actual Magnific usage by a **real UI-resolved mention token** to the intended CURRENT_SHOT Text node.

Do **not** remove or reinterpret `@BASE`, `@MODEL_ID`, `@LOCATION` merely because Magnific also uses `@mention` syntax. Their model-facing effectiveness remains an unresolved prompt/reference-role question to test under the physical Reference topology; no evidence currently shows that removing them is better.

## Candidate prompt

```text
MASTER — Continuous On-Location Fashion Photoshoot v1.1

REFERENCES

@BASE — authoritative source for the model’s full-body proportions and body shape, complete outfit identity, garment design and construction, fit characteristics, material character, footwear, accessories and garment styling. @BASE does not control face, head, hair identity, pose, camera position, crop or background framing.

@MODEL_ID — authoritative identity source for the face and head from different viewing angles, including facial structure, individual features, intrinsic skin tone, hairline and hairstyle identity.

@LOCATION — authoritative source for the physical shooting environment: its recognizable architecture, structural elements, materials, base material colors, scale and spatial relationships.

CURRENT_SHOT — variable instructions for one specific photograph.

MASTER PROMPT

Create a new photograph from the same continuous professional on-location fashion photoshoot represented by the references.

@BASE defines the subject’s stable full-body proportions and body shape, complete outfit identity, garment design and construction, fit characteristics, material character, footwear, accessories and garment styling. Preserve these consistently throughout the series. The visible garment silhouette, folds and drape may change naturally with pose, movement, gravity, contact, camera angle and perspective, but the garment itself must remain the same design with the same construction, proportions, fit character and material identity. The specific pose, camera position, crop and background framing visible in @BASE are not locked.

@MODEL_ID defines the exact identity of the person’s face and head. Preserve the same recognizable person from any camera angle: facial structure, proportions, individual features, intrinsic skin tone, hairline and hairstyle identity. When a new angle reveals facial information not clearly visible in @BASE, resolve identity from @MODEL_ID. Extend identity and intrinsic skin-tone consistency naturally to any visible exposed skin without copying lighting or color cast from the identity reference. Do not beautify, idealize or reinterpret the person.

@LOCATION defines the real physical environment in which the photoshoot takes place. The model is naturally and physically present in this same location. Preserve its recognizable architecture, structural elements, materials, base material colors, scale and spatial relationships. Different plausible positions and camera viewpoints within the location are allowed. Do not redesign it or replace it with a generic similar environment. If a new viewpoint reveals areas not directly shown in @LOCATION, extrapolate conservatively from the visible spatial logic and do not invent distinctive unsupported architectural features.

Reference authority is strict: @MODEL_ID controls person identity, face, head, hair identity and intrinsic skin tone; @BASE controls body proportions, body shape, outfit identity, garment construction, fit characteristics, material identity, footwear, accessories and garment styling; @LOCATION controls the physical environment. CURRENT_SHOT controls only the shot-specific variables explicitly allowed below and cannot override the fixed state defined by these references.

Follow CURRENT_SHOT for the pose or action, expression, camera position, viewing angle, framing and crop, focal-length character, exact position within the location, and shot-specific photographic emphasis. Lighting may vary only in ways physically plausible within the same on-location photoshoot: camera/subject relation to existing light, exposure emphasis, and plausible controlled local lighting may change, but do not transform the location into a different time of day, weather state or unrelated lighting environment unless CURRENT_SHOT explicitly defines a new series condition.

These shot-specific variables may change freely only while the fixed person identity, body proportions, outfit identity, garment construction and fit character, material identity, and recognizable location remain consistent. If a CURRENT_SHOT request conflicts with this fixed state, preserve the fixed state and approximate the requested shot rather than solving the conflict through identity drift, wardrobe redesign, body-proportion change or location redesign.

The result must look like an original professional fashion photograph genuinely captured in this location: natural anatomy, physically coherent contact with the environment, correct perspective, realistic interaction between subject, clothing, light and shadows, authentic skin, hair and fabric texture, clean tonal separation, and natural lens-resolved detail without oversharpening, haloing or synthetic microcontrast.

Avoid compositing artifacts: no pasted-background appearance and no physically incoherent contact or shadows.
Avoid synthetic rendering artifacts: no plastic or over-smoothed skin, no waxy fabric, no AI-enhancement texture and no artificial microdetail.
Preserve continuity: no unexplained wardrobe changes, no garment redesign, no body-proportion drift, no identity drift and no unsupported redesign of the location.

CURRENT_SHOT

[ACTUAL UI-RESOLVED MENTION TOKEN TO THE INTENDED CURRENT_SHOT TEXT NODE]
```

## Magnific implementation note

The final bracketed line above is repository notation only. In the actual Magnific MASTER Text node:
1. type `@`;
2. select the intended CURRENT_SHOT Text node from the picker;
3. keep the resulting resolved mention token in that position.

Do not paste the bracketed documentation text into Magnific.

## Key analytical changes from the user's supplied MASTER

1. `overall styling` narrowed so BASE does not compete with MODEL_ID for head/hair identity.
2. Skin authority clarified: MODEL_ID owns intrinsic person/skin identity; reference lighting/color cast is not copied.
3. Fixed `garment silhouette` replaced by stable garment design/construction/fit characteristics while allowing pose-dependent silhouette and folds to change physically.
4. `fabric behavior` clarified as material character plus physically plausible changing drape response.
5. LOCATION colors clarified as base material identity rather than invariant rendered pixel color.
6. Lighting variability bounded by the same-session world premise.
7. `photographic decision` replaced conceptually by broader `shot-specific variables`.
8. Added conservative handling for unseen location geometry.
9. Added explicit conflict rule: fixed state wins over an incompatible CURRENT_SHOT.
10. Rendering target shifted toward natural lens-resolved detail; negative constraints separated by failure class.

## Validation status

No performance promotion. Next technical prerequisite is to capture the exact Nano Banana Pro model feature tags/settings in the user's Magnific Spaces UI, then test visual-reference role binding and matched MASTER outcomes under a frozen topology.