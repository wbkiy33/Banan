# Material appearance under a single production anchor — scoped research synthesis

**Date:** 2026-09-26  
**Status:** CURRENT SCOPED RESEARCH / CANDIDATE STRATEGY; not an operational rule  
**Exact production surface:** Magnific Spaces  
**Model:** Nano Banana Pro

## Question
How should Banan preserve a distinctive dense, moderately glossy sportswear material while generating many highly photographic poses/camera compositions from one downstream reference, without sequential output-to-output regeneration?

## Current production observation
See `02_EMPIRICAL/OBS-20260926-018_DISTINCTIVE_MATERIAL_FIDELITY_AND_SINGLE_ANCHOR_REQUIREMENT.md`.

The user reports material reinterpretation/degradation and requires independent branching from one accepted production anchor.

## External evidence

### Official Magnific / Google
Current Magnific Spaces documentation exposes Image Generator reference-image inputs; reference capacity/settings are model-dependent. Current Magnific public Nano Banana Pro documentation positions the model for reference-driven generation/editing and professional high-fidelity work, but does not guarantee exact material preservation for this apparel case.

Google's Nano Banana Pro guidance supports explicit reference roles, camera/lighting control and reference-driven image generation/editing. This supports treating visual evidence as the primary carrier of appearance truth, but does not establish a material-fidelity guarantee on Magnific Spaces.

Relevant current sources:
- https://www.magnific.com/ai/docs/image-nodes
- https://www.magnific.com/ai/image-generator
- https://www.magnific.com/blog/nano-banana-pro-use-cases/
- https://ai.google.dev/gemini-api/docs/models/gemini-3-pro-image
- https://blog.google/products-and-platforms/products/gemini/prompting-tips-nano-banana-pro/

### Adjacent peer-reviewed material-capture evidence
Single-image material recovery is intrinsically ambiguous when surface reflectance and illumination must be disentangled. This is especially relevant to specular/roughness behavior.

Useful sources:
- UMat: Uncertainty-Aware Single Image High Resolution Material Capture, CVPR 2023: https://openaccess.thecvf.com/content/CVPR2023/html/Rodriguez-Pardo_UMat_Uncertainty-Aware_Single_Image_High_Resolution_Material_Capture_CVPR_2023_paper.html
- Intrinsic Image Diffusion for Indoor Single-view Material Estimation, CVPR 2024: https://openaccess.thecvf.com/content/CVPR2024/html/Kocsis_Intrinsic_Image_Diffusion_for_Indoor_Single-view_Material_Estimation_CVPR_2024_paper.html

These papers are not evidence about Nano Banana Pro internals. They support only the information-level premise: one ordinary view can underdetermine material reflectance, so additional angular/lighting evidence can be valuable.

## Strongest current inference
The problem should not be treated primarily as a missing fabric-name/prompt-vocabulary problem.

For a dense fabric with characteristic moderate sheen, recognizable appearance depends on at least:
- base color/albedo;
- micro/macro texture;
- roughness/specular response;
- how highlights broaden/narrow over curved or folded cloth;
- geometry/drape/volume;
- illumination/view direction.

A single ordinary hero photograph may expose only a narrow subset of these cues. Under a new pose, view or light, the model must infer unseen material behavior and may fall back to a more common category prior.

This is an inference, not a demonstrated Nano Banana Pro mechanism.

## Architecture consequence
Do **not** create a new semantic `MATERIAL` authority. Material character remains PRODUCT truth under SCHEME-002.

However, this case provides a legitimate physical split/representation reason: material information exists at a different information scale and depends on viewing/lighting behavior. Therefore a material-bearing physical representation may be justified inside PRODUCT or inside a derived production anchor.

## Candidate production topology

### Preparation
Use authoritative raw evidence to create one accepted production anchor in a single synthesis step where practical:

`CHARACTER/BODY truth + exact PRODUCT/SKU evidence + high-value MATERIAL APPEARANCE evidence -> ONE PRODUCTION ANCHOR`

### Production
Every target photograph branches independently from the same accepted anchor:

`PRODUCTION ANCHOR + CURRENT SHOT -> NEW PHOTO`

Do not use:

`ANCHOR -> SHOT 1 -> SHOT 2 -> SHOT 3 ...`

This preserves the existing anti-sequential-regeneration policy.

## Candidate anchor representations
These are experiment candidates, not validated rules.

### A. Material-observable hero photograph
A single normal photographic image, deliberately designed to expose material behavior while remaining a strong campaign image.

Preferred properties:
- garment occupies a large useful pixel area;
- 3/4 or similar body orientation creates several fabric surface normals at once;
- substantial continuous cloth areas remain visible (torso, sleeve, thigh/leg);
- soft directional key light rather than flat frontal lighting;
- enough grazing/side illumination to reveal the characteristic sheen gradient without clipping it;
- no crushed blacks or blown highlights on the garment;
- neutral/controlled white balance and restrained grading;
- pose should reveal, not maximally crumple, the material.

This is the cleanest production reference but may remain information-limited.

### B. Single-file material evidence plate
One physical image file containing:
- one dominant full/three-quarter dressed model view carrying identity, silhouette, fit and overall material appearance;
- 2–3 smaller **real-source** detail crops that expose material response at useful scales/angles.

Useful crop classes:
1. relatively broad/flat area showing base texture and soft sheen;
2. curved sleeve/leg area showing highlight roll-off;
3. fold/tension area showing how the surface responds under geometry change.

The detail crops are evidence only, not target composition.

Avoid generated macro texture when real source pixels exist: a generated detail crop can simply freeze the model's wrong material interpretation into the authority input.

### C. Separate full-body + material references
This violates the user's desired one-reference production constraint, but is valuable as a diagnostic ceiling. If separate references materially outperform the equivalent single-file plate, the bottleneck is likely representation/packing rather than lack of source information.

## If new photographs of the real suit can be captured
Highest-value material capture is not a generic flat swatch alone. Prefer a few truthful worn/curved surface observations:
- soft broad light for base color/texture;
- oblique/grazing light for sheen/roughness behavior;
- curved/folded garment area for highlight roll-off and deformation response.

Keep exposure and white balance controlled. Avoid HDR-like local contrast, sharpening halos, beauty filters and clipped specular highlights.

## Prompt consequence
Runtime text should identify the reference role and preservation target, but should not attempt to serialize the material into many subjective adjectives.

Candidate wording concept:
- reference is the exact same person and exact same sports suit;
- preserve exact SKU, cut, construction, color and distinctive material appearance;
- the material is dense and only moderately reflective; preserve the reference's actual highlight width, softness and surface response rather than replacing it with satin, plastic, vinyl or matte fleece-like behavior;
- folds/shadows may change physically with the new pose/light, but material identity must remain the same.

This anti-stereotype text should be added only if observed failures justify those specific confusions.

## QC for this problem
Material fidelity should be judged separately from generic photorealism.

Gating checks:
1. SKU silhouette/construction remains correct;
2. base color remains stable under comparable lighting;
3. sheen is neither flattened to matte nor exaggerated to satin/plastic/vinyl;
4. highlight breadth/softness on the cloth resembles the source material;
5. material still reads correctly on curved/folded areas;
6. microtexture does not become smeared or invented;
7. folds and shadows respond to the new pose/light without changing material identity;
8. overall image remains genuinely photographic;
9. person identity/body remains acceptable for the target shot.

CTR is a downstream business metric, not a direct generation-QC variable. Use photographic salience/aesthetic strength as a production criterion, then validate CTR with real ad performance if needed.

## Highest-value experiment
Run `EXP-20260926-011_SINGLE_REFERENCE_MATERIAL_EVIDENCE_PACKAGING.md` before promoting any single-file material plate or hero-lighting recipe.

## Current recommendation status
**Retain as candidate strategy.**

The strongest current direction is:
1. maximize truthful visual material evidence rather than verbal description;
2. create one accepted material-bearing production anchor;
3. branch every shot independently from that anchor;
4. test whether one-file multi-scale packaging materially improves preservation before adopting it as a reusable rule.
