# MASTER v1.2 MAGNIFIC-SAFE CANDIDATE — Continuous On-Location Fashion Photoshoot

**Status:** CANDIDATE / not validated  
**Created:** 2026-08-26  
**Derived from:** user MASTER → v1.1 analytical correction → Magnific Spaces binding research  
**Exact surface:** Magnific Spaces + Nano Banana Pro  
**Evidence class:** prompt/workflow candidate; performance effectiveness remains HYPOTHESIS

## Why v1.2 exists

v1.1 used textual aliases such as `@BASE`, `@MODEL_ID`, `@LOCATION` while Magnific Spaces uses `@mention` as a real dynamic node-binding mechanism. Current evidence does not establish that an image-node `@mention` is equivalent to supplying that image through Image Generator's physical `Reference` input, nor that arbitrary textual aliases bind connected reference images to semantic roles.

Therefore v1.2 separates:
- **workflow-facing node labels** — human organization inside Magnific Space;
- **visual reference inputs** — images physically connected to Image Generator `Reference`;
- **model-facing role descriptions** — semantic descriptions inside the MASTER;
- **dynamic CURRENT_SHOT binding** — actual UI-resolved Text-node `@mention`, the mechanism already confirmed at UI-binding level.

This revision does not claim that the model deterministically distinguishes connected visual references by role. That remains a dedicated research/experiment question.

## Recommended Magnific topology

```text
Text node: CURRENT_SHOT
        │
        │ actual resolved @mention selected in Magnific UI
        ▼
Text node: MASTER
        │
        │ Text output
        ▼
Image Generator: Prompt

full-body/outfit image source(s) ─┐
identity image source(s) ─────────┼──> Image Generator: Reference
location image source(s) ─────────┘
```

### Workflow labels

The visual source nodes may be named for human clarity, e.g.:
- `BASE`
- `MODEL_ID`
- `LOCATION`

These names are **workflow labels**, not currently validated model aliases.

## Candidate MASTER text

```text
MASTER — Continuous On-Location Fashion Photoshoot v1.2

REFERENCE ROLES

The connected full-body outfit reference is the authoritative source for the subject’s full-body proportions and body shape, complete outfit identity, garment design and construction, fit characteristics, material character, footwear, accessories and garment styling. It does not control face or head identity, pose, camera position, crop or background framing.

The connected identity reference image or images are the authoritative source for the person’s face and head identity from the available viewing angles, including facial structure, individual features, intrinsic skin tone, hairline and hairstyle identity.

The connected location reference image or images are the authoritative source for the physical shooting environment: its recognizable architecture, structural elements, materials, base material colors, scale and spatial relationships.

Create a new photograph from the same continuous professional on-location fashion photoshoot represented by these references.

Use the full-body outfit reference to preserve the subject’s stable full-body proportions and body shape, complete outfit identity, garment design and construction, fit characteristics, material character, footwear, accessories and garment styling throughout the series. The visible garment silhouette, folds and drape may change naturally with pose, movement, gravity, contact, camera angle and perspective, but the garment itself must remain the same design with the same construction, proportions, fit character and material identity. Do not lock the pose, camera position, crop or background framing visible in that reference.

Use the identity reference image or images to preserve the exact identity of the person’s face and head from any camera angle: facial structure, proportions, individual features, intrinsic skin tone, hairline and hairstyle identity. When a new angle reveals facial information not clearly visible in the full-body outfit reference, resolve identity from the identity reference material. Extend identity and intrinsic skin-tone consistency naturally to visible exposed skin without copying lighting or color cast from the identity reference. Do not beautify, idealize or reinterpret the person.

Use the location reference image or images to preserve the real physical environment in which the photoshoot takes place. The model must appear naturally and physically present in this same location. Preserve its recognizable architecture, structural elements, materials, base material colors, scale and spatial relationships. Different plausible positions and camera viewpoints within the location are allowed. Do not redesign it or replace it with a generic similar environment. If a new viewpoint reveals areas not directly shown in the location reference material, extrapolate conservatively from the visible spatial logic and do not invent distinctive unsupported architectural features.

Reference authority is strict by semantic role: identity reference material controls person identity, face, head, hair identity and intrinsic skin tone; the full-body outfit reference controls body proportions, body shape, outfit identity, garment construction, fit characteristics, material identity, footwear, accessories and garment styling; location reference material controls the physical environment. The shot-specific instructions below control only the variables explicitly allowed there and cannot override this fixed state.

Follow the shot-specific instructions for pose or action, expression, camera position, viewing angle, framing and crop, focal-length character, exact position within the location, and shot-specific photographic emphasis. Lighting may vary only in ways physically plausible within the same on-location photoshoot: camera/subject relation to existing light, exposure emphasis and plausible controlled local lighting may change, but do not transform the location into a different time of day, weather state or unrelated lighting environment unless the shot-specific instructions explicitly establish a new series condition.

These shot-specific variables may change freely only while the fixed person identity, body proportions, outfit identity, garment construction and fit character, material identity, and recognizable location remain consistent. If a shot-specific request conflicts with this fixed state, preserve the fixed state and approximate the requested shot rather than solving the conflict through identity drift, wardrobe redesign, body-proportion change or location redesign.

The result must look like an original professional fashion photograph genuinely captured in this location: natural anatomy, physically coherent contact with the environment, correct perspective, realistic interaction between subject, clothing, light and shadows, authentic skin, hair and fabric texture, clean tonal separation, and natural lens-resolved detail without oversharpening, haloing or synthetic microcontrast.

Avoid compositing artifacts: no pasted-background appearance and no physically incoherent contact or shadows.
Avoid synthetic rendering artifacts: no plastic or over-smoothed skin, no waxy fabric, no AI-enhancement texture and no artificial microdetail.
Preserve continuity: no unexplained wardrobe changes, no garment redesign, no body-proportion drift, no identity drift and no unsupported redesign of the location.

SHOT-SPECIFIC INSTRUCTIONS

[INSERT THE ACTUAL UI-RESOLVED @MENTION TO THE CURRENT_SHOT TEXT NODE HERE]
```

## Important integration rule

The final placeholder above is documentation notation only. In the actual Magnific MASTER Text node, replace it with the **resolved UI mention token** created by typing `@` and selecting the intended CURRENT_SHOT Text node from Magnific's picker. Do not rely on a pasted literal string `@CURRENT_SHOT` as equivalent unless Magnific resolves it to a real mention token.

## What changed from v1.1

1. Removed `@BASE`, `@MODEL_ID`, `@LOCATION` as model-facing pseudo-aliases.
2. Kept `BASE / MODEL_ID / LOCATION` only as optional workflow labels for human organization.
3. Visual references are explicitly treated as physical Image Generator `Reference` inputs.
4. Model-facing reference roles are described semantically by reference content rather than assumed alias binding.
5. CURRENT_SHOT remains separate and is inserted through a real resolved Text-node `@mention`.
6. Preserved the v1.1 corrections around garment invariants vs pose-dependent silhouette/drape, skin authority, location extrapolation, lighting continuity and fixed-state priority.

## Known unresolved issue

The largest remaining integration uncertainty is **visual-reference role binding**: when multiple images are connected to the Image Generator Reference input, current evidence does not yet establish how reliably Nano Banana Pro / Magnific Spaces associates each connected image with a semantic role described in prompt text, nor whether connection order, image-node mention, or another mechanism improves role assignment.

This must be researched/tested before promoting this MASTER as a production rule.
