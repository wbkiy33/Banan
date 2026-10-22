# EXP-20261022-001 — Architectural window-light patterns

**Status:** RETROSPECTIVE USER-SUPPLIED RESULTS / NOT VALIDATED RULE
**Date:** 2026-10-22
**Surface/model:** user reports Magnific Spaces Image Generator with Nano Banana Pro; exact backend/config unverified
**Source:** three user-supplied screenshots in the Banan conversation, showing 3 + 3 + 2 outputs (nodes `Image Generator #3 (1..3)`, `Image Generator #4 (1..3)`, and `Image Generator #5 (1..2)`). Original output files, seeds, raw image-reference connections, exact cost, settings and reproducible asset IDs are unavailable here.
**Contour:** background lighting / studio backdrop, no apparel or human subject. Separate from existing apparel SKU truth.

## Question
Can an empty realistic fashion-studio background show convincing, deliberately shaped sunlight on a wall? Can verbal descriptions steer the morphology away from rectangular window projections toward diagonal light bands?

## Run A — window projection
Three presented images from first prompt (see chat standalone A1 prompt). Important prompt excerpts (not complete exact prompt): `diagonal late-morning sunlight`, `large unseen window outside the frame`, `several broad elongated patches of sunlight and soft window-frame shadows`, `light warm-gray matte plaster wall`, `no visible windows`.

**Observations:** three images showed large segmented sunlight/windowframe patterns, crossing from the wall toward the floor. One showed part of a visible window contrary to request. They differed compositionally but remained close in light-pattern category. Natural-looking wall/floor projection was achieved at screenshot scale. No objective material/light measurements were performed.

## Run B — abstract diagonal bands
Three presented images from replacement B1 prompt:

```text
Photorealistic high-end fashion editorial photography of an empty minimalist studio.

A spacious pale cool-gray matte plaster wall, a subtle floor-wall junction, and a clean neutral studio floor.

The main visual feature is a beautiful sculptural composition of three elongated diagonal bands of natural sunlight falling across the upper-right area of the wall.

The luminous bands are narrow, tall and elegantly angled, with soft feathered edges, subtle differences in brightness and gentle natural light falloff.

They originate from an unseen architectural aperture outside the camera frame. The light pattern is abstract and elegant, not a recognizable rectangular window projection.

The surrounding wall remains softly illuminated with cool ambient fill light, creating rich photographic tonal depth and luminous contrast.

The light reveals the subtle texture of the matte plaster surface naturally. Smooth transitions, realistic penumbra, controlled highlights, physical depth, no artificial glow.

The lower central area remains relatively calm and evenly illuminated, providing clean negative space for a future fashion product.

Sophisticated luxury fashion campaign aesthetic. Architectural minimalism, restrained cinematic lighting, realistic camera exposure, impeccable material realism.

No people, no clothing, no props, no furniture, no text, no visible windows, no rectangular windowpane grid, no hard-edged geometric blocks, no theatrical spotlights.
```

**Observations from supplied screenshot:**
- B1-01: two dominant diagonal bands near/outside the right frame, not three;
- B1-02: three bands on wall but nearly vertical, not clearly diagonal;
- B1-03: multiple diagonal bands in the upper-right area, closest of these three to requested placement/orientation, but partially cropped and tightly grouped;
- all B results preserve an empty wall/floor motif; overall ambient wall illumination remains relatively bright, so the dramatic luminous contrast of user's original editorial reference is not matched;
- no rectangular window grid appears in the B screenshot.

## Interpretation / limits
There is a conspicuous morphology change between A and B screenshots, consistent with changes in prompt descriptions. **Causal attribution to one phrase is NOT justified**: the prompts changed numerous properties together (wall hue, explicit bands/count/location, absence of window grid, light appearance). Generator variability and undocumented settings are uncontrolled. Three outputs per prompt are not proof of stable exact placement, counting, or geometry control. Perceived photorealism and aesthetics remain subjective screening, not validated photometric accuracy.

## Operational candidate / next test
Keep the best original B1-03 output as a candidate visual anchor, *not a validated reusable scheme*. Next one-factor editing probe: preserve B1-03 framing, light-band count/placement and wall/floor geometry; alter only ambient exposure/tonal separation to achieve deeper shadows without losing plaster texture or changing beam geometry. Compare to unchanged B1-03 and record geometry drift and fidelity. Alternative matched from-scratch runs should use fixed references/settings and prompts differing only by one variable if practical.

Do not claim Nano Banana Pro is economically better or worse than Photoshop yet. Photoshop layered lighting mask versus generative output is a later workflow comparison with cost/reusability QC.

## Run C — reference-guided tonal adjustment (Image Generator #5)
**Input:** User reports proceeding from selected `Image Generator #4 (3)` result, using the previously supplied edit prompt that requests preservation of wall/floor geometry, camera, existing diagonal light pattern; change ambient illumination/tonal separation only. Two screenshots outputs: `Image Generator #5 (1)` and `#5 (2)`. The full exact prompt is reproduced below. Underlying graph/reference wiring, seed and engine settings are not independently confirmed.

```text
Use the connected image as the visual reference for this exact studio composition.

Preserve the camera viewpoint, wall and floor geometry, surface texture, and the existing diagonal sunlight pattern.

Change only the photographic lighting balance.

Reduce the ambient illumination on the surrounding wall, creating deeper, richer cool-gray midtones and shadows. Keep the existing sunlight bands comparatively bright, naturally luminous and softly feathered.

Create stronger separation between direct sunlight and ambient shadow, with subtle reflected illumination remaining in the dark areas.

Preserve realistic plaster texture and tonal detail throughout. The light must appear to illuminate a real physical surface, not resemble white graphic shapes or a digital glow effect.

Sophisticated, atmospheric luxury fashion photography with controlled exposure and rich tonal depth.

Do not introduce new light bands, windows, objects or architectural features. Do not change the camera, composition or shape of the existing light pattern.
```

**Observed outcome from screenshot:** both outputs have substantially deeper, cooler midtones/shadows than `#4 (3)`, with luminous warm diagonal sunlight. Main wall/floor setup and overall beam direction/position remain visually comparable. No obvious new windows/objects. Plaster texture continues to read at screenshot scale. Between C1 and C2, C2 appears slightly deeper/cooler with restrained warm light; subjective preferred candidate C2. Pixel-identical registration, exact beam edge preservation and colorimetry are NOT verified, because screenshots instead of independent full-resolution files were supplied.

**Interpretation:** successful bounded example of reference-guided tonal/light-balance edit without major visible scene redesign. Does not establish deterministic relighting, cross-case repeatability, physical accuracy, exact geometry lock, or economic superiority over Photoshop.

**Next decision:** retain `Image Generator #5 (2)` as a promising accepted-for-review candidate; avoid further aimless tonal generations. Compare a non-generative editable Photoshop lighting/Curves implementation against the same base image, recording quality and effort. Separately test final apparel insertion under coherent lighting when a concrete SKU/target photo is supplied. Do not promote to validated cross-case rule absent replicated evidence.
