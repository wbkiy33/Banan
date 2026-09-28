# Material appearance under a single production anchor — scoped research synthesis

**Original date:** 2026-09-26  
**Updated:** 2026-09-28  
**Status:** CURRENT SCOPED RESEARCH / supporting rationale  
**Exact production surface:** Magnific Spaces  
**Model:** Nano Banana Pro
**Banan working material label:** `WINDSTOPPER`

## Working-label boundary
`WINDSTOPPER` is the user's project label for the recurring problematic sportswear material class. It is not a verified technical composition, construction, membrane, commercial textile, or claim of official GORE WINDSTOPPER identity.

Current operational handling lives in:
- `05_KNOWLEDGE/WINDSTOPPER_MATERIAL_HANDLING.md`.

## Problem
The user needs highly photographic, varied fashion outputs while preserving exact SKU and the distinctive dense, smooth, moderately reflective material appearance.

Reported recurring failure: Nano Banana Pro tends to reinterpret the material, especially by inventing an overly coarse visible knit/weave/grain even when the overall sheen is approximately plausible.

Evidence:
- `02_EMPIRICAL/OBS-20260926-018_DISTINCTIVE_MATERIAL_FIDELITY_AND_SINGLE_ANCHOR_REQUIREMENT.md`;
- `02_EMPIRICAL/OBS-20260928-019_WINDSTOPPER_LEXICAL_MATERIAL_TESTS.md`.

## External evidence boundary
Official Magnific/Google documentation supports reference-driven image generation/editing and camera/lighting control but does not guarantee exact apparel-material preservation for this case.

Relevant current sources:
- https://www.magnific.com/ai/docs/image-nodes
- https://www.magnific.com/ai/image-generator
- https://ai.google.dev/gemini-api/docs/models/gemini-3-pro-image
- https://blog.google/products-and-platforms/products/gemini/prompting-tips-nano-banana-pro/

Adjacent material-capture research shows that single-image reflectance recovery is intrinsically ambiguous when illumination and surface reflectance must be disentangled, especially for roughness/specular behavior:
- UMat, CVPR 2023;
- Intrinsic Image Diffusion, CVPR 2024.

This adjacent research does not establish Nano Banana Pro internals. It only supports the information-level premise that one ordinary view may underdetermine material behavior under changed pose/view/light.

## Current synthesis
Recognizable WINDSTOPPER appearance depends on several coupled visual cues:
- base color;
- micro/macro texture scale;
- roughness/specular response;
- highlight breadth/softness and roll-off;
- geometry/drape/volume;
- illumination and viewing direction.

The strongest current evidence does **not** support treating the problem as a simple missing-fabric-name issue.

Informal lexical probes using `scuba knit`, `double-knit`, `technical stretch knit`, and several `smooth/high-density/ultra-fine polyester performance fabric` descriptions failed to remove the coarse-texture reinterpretation. Some changed sheen or reduced the failure slightly, but none provided a reliable material lock.

Therefore:
- visual truth remains primary;
- lexical descriptions are auxiliary controls only;
- plausible textile-category names must not be promoted as exact material identity without independent evidence;
- dedicated vocabulary hunting is paused.

## Architecture consequence
Do not create a new semantic `MATERIAL` authority. Material character remains PRODUCT truth under SCHEME-002.

A special physical material-bearing representation may still be justified by information scale/QC when useful, but it is a representation choice, not a new semantic owner.

## Production topology
Preferred production topology remains:

`BEST ACCEPTED PRODUCT/PERSON ANCHOR + CURRENT SHOT -> EACH NEW PHOTO INDEPENDENTLY`

Avoid unnecessary:

`ANCHOR -> SHOT 1 -> SHOT 2 -> SHOT 3 ...`

because repeated sequential regeneration has separate project evidence for accumulated drift risk.

## Candidate controls available during real production
Use only when they have production value:
- a material-observable hero/anchor with useful garment pixel coverage;
- real-source detail crops or material-evidence packaging when source information is insufficient;
- lighting that reveals the surface without clipping or flattening it;
- short targeted correction against the actual observed failure, especially invented coarse textile grain;
- direct comparison against the authoritative source, not category stereotypes.

None is currently promoted as a universal recipe.

## WINDSTOPPER QC emphasis
When this material is active, separately gate:
1. SKU/construction;
2. texture scale — source-smooth material must not become visibly coarse-woven/knitted;
3. sheen magnitude;
4. highlight breadth/softness and roll-off;
5. color stability;
6. response on curved/folded areas;
7. absence of plastic/vinyl/satin/CGI reinterpretation;
8. overall photographic realism.

## Current experimentation posture
No more standalone lexical-search campaign.

Further experiments are embedded in real WINDSTOPPER production. Try justified prompt/reference/lighting variants as needed, compare them against the accepted source truth, and persist only material observations that change production decisions.

`04_EXPERIMENTS/EXP-20260926-011_SINGLE_REFERENCE_MATERIAL_EVIDENCE_PACKAGING.md` remains deferred and may be used opportunistically when a production case naturally supplies a comparable A/B/C setup.
