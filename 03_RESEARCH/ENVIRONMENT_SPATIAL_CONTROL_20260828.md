# ENVIRONMENT SPATIAL CONTROL — 2026-08-28

**Status:** fresh research / experiment design; NOT an `OPERATIONAL_RULE`  
**Scope:** Banan ENVIRONMENT contour; Magnific Spaces + Nano Banana Pro primary stack, with adjacent Magnific spatial tools evaluated as candidate control scaffolds

## Purpose
Determine the **minimum effort / minimum representation** that gives maximum useful control over a physical environment supplied in arbitrary image form.

This contour is intentionally treated differently from CHARACTER and PRODUCT. Do not copy their triptych/preparation topology into ENVIRONMENT without evidence.

Current user goal is broader than a background reference: learn to operate inside one environment approximately like a virtual camera in a navigable space, then later place the accepted dressed character into that space so the result is physically integrated rather than visually pasted.

## Current requirement
Input may be:
- one ordinary photograph of a place;
- several photographs of the same place;
- an image containing people/temporary objects that can first be cleaned;
- another visual representation of a physical space.

Desired control includes, when technically achievable:
- remove temporary people/objects;
- extend the visible scene left/right/up/down;
- reframe/crop;
- move closer/farther;
- change viewing angle;
- move the camera through space;
- reveal plausible/accurate previously unseen parts;
- preserve identity, architecture, materials and spatial relationships of the same place;
- later integrate CHARACTER/PRODUCT with correct scale, perspective, contact, occlusion, lighting and shadows.

The project requirement is **control of the same environment**, not merely generation of visually similar backgrounds.

## Fundamental semantic boundary
Keep separate:

1. **source evidence** — original images of the real/desired place;
2. **ENVIRONMENT truth** — persistent location identity, architecture, material identity and stable spatial relationships;
3. **derived environment view** — one camera-dependent projection/reconstruction of that environment;
4. **final photograph** — environment + subject + current camera/pose/lighting/style.

A generated novel view is not automatically promoted to ENVIRONMENT truth. Original evidence remains authoritative for what it actually shows.

Cleaning, outpainting, camera transformation and 3D reconstruction may all hallucinate previously hidden content. They are preparation/control operations, not evidence that the hallucinated geometry is factual.

## Why generic words are insufficient
Several common operator terms collapse physically different operations.

### “Zoom out / отдалиться” may mean
- **canvas expansion / outpainting** — same intended camera, larger visible canvas;
- **dolly backward / camera translation** — camera physically moves away; perspective relationships change;
- **wider field of view / lens change** — camera stays in place but viewing cone changes;
- **crop/rescale** — no new scene geometry at all.

### “Move left / сдвинуться влево” may mean
- reframe/pan inside the same projection;
- translate the camera left (truck), creating parallax and revealing occluded geometry;
- rotate the camera left (yaw), which is different again.

Therefore tests must target explicit spatial primitives rather than vague “change the view” prompts.

## Minimum spatial primitive taxonomy
This is an experiment vocabulary, not a node architecture.

1. **CLEAN** — remove people/transient objects while preserving visible scene structure.
2. **CROP / REFRAME** — change the frame without claiming a new camera position.
3. **EXPAND / OUTPAINT** — extend the image beyond current borders.
4. **FOV / OPTICAL FRAMING** — change viewing angle/lens-like framing while camera position is fixed.
5. **CAMERA ROTATION** — yaw / pitch / roll.
6. **CAMERA TRANSLATION** — truck left/right, dolly forward/back, pedestal up/down.
7. **NOVEL-VIEW REVEAL** — synthesize geometry/appearance that was occluded or outside all supplied views.
8. **SCENE-STATE EDIT** — alter temporary/flexible environment state without redefining location identity.
9. **SUBJECT INTEGRATION** — place a person/product into the scene with correct perspective, scale, grounding, occlusion and illumination.

Do not create physical controls for every primitive unless the chosen tool/workflow requires them.

---

# Current external evidence

## Magnific Spaces — Expand Image
Official Spaces image-node documentation provides `Expand Image`: extend the canvas in any direction, optionally guided by a prompt; if prompt is empty the tool infers continuation from the source image.

**Status:** EXTERNAL_FACT, exact Magnific Spaces surface.  
**Source:** https://www.magnific.com/ai/docs/image-nodes

This is a direct primitive for outpainting/canvas expansion, not proof of geometrically correct camera translation.

## Magnific Spaces — Change Camera Angle
Official Spaces docs expose AI camera transformation:
- horizontal rotation: `-90..+90°` with one reference;
- horizontal rotation: `-180..+180°` with multiple references;
- vertical rotation: `-90..+90°`;
- close-up/zoom control with one reference;
- multiple images of the same subject are recommended for better results at extreme angles.

Magnific explicitly states that the AI fills unseen parts of the scene.

**Status:** EXTERNAL_FACT / vendor guidance, exact Magnific Spaces tool.  
**Source:** https://www.magnific.com/ai/docs/image-nodes

Boundary: this is a Magnific spatial editing capability. It is not evidence about the internal behavior of Nano Banana Pro or about exact geometry preservation.

## Magnific Change Camera — broader product/API surface
Magnific documents Change Camera as applicable to architectural visualization and scenes, with horizontal rotation, vertical tilt and zoom. The public/API surface gives more explicit numeric controls, but these values must not be transferred to Spaces where they differ.

**Status:** EXTERNAL_FACT, adjacent Magnific surface.  
**Sources:**
- https://www.magnific.com/ai/change-camera
- https://docs.magnific.com/api-reference/image-change-camera/overview

## Magnific 3D Scenes — navigable environment
Official Magnific documentation provides a separate `3D Scenes` tool that can:
- use a user image as a scene base and reconstruct a navigable 3D environment;
- use a real-world Google Street View location as the environment base, automatically removing people from Street View panoramas;
- navigate freely through the generated space;
- move the camera position;
- pan/rotate/zoom;
- control field of view and aspect ratio;
- capture many different views without rebuilding the scene;
- persist the same environment/objects between captures;
- accept additional references when a single-image reconstruction is low-detail.

**Status:** EXTERNAL_FACT, Magnific adjacent tool; not current Nano Banana Pro Spaces Image Generator behavior.  
**Source:** https://www.magnific.com/ai/docs/3d-scenes

This tool closely matches the desired “Google Maps-like” control model and should be evaluated as a **spatial-control scaffold / comparison branch**, not assumed to be the final Banan renderer.

## Google / Gemini Image
Official Google guidance supports:
- editing an existing image;
- changing composition/camera angle;
- generating new images from different angles while retaining the same subject and setting;
- synthesizing details newly visible from the changed perspective;
- separating setting/location from composition, camera and lighting;
- multi-image composition and natural integration of edits into original lighting/perspective.

**Status:** EXTERNAL_FACT / vendor capability guidance; Google surface, not Magnific Spaces guarantee.  
**Sources:**
- https://deepmind.google/models/gemini-image/prompt-guide/
- https://blog.google/products-and-platforms/products/gemini/prompting-tips-nano-banana-pro/
- https://ai.google.dev/gemini-api/docs/image-generation

## Research boundary — single-image novel-view synthesis
Peer-reviewed work consistently treats novel-view synthesis from one image as an underconstrained / ill-posed problem because unseen areas admit multiple plausible explanations. Large camera movements increase difficulty and consistency failures. Research methods often add depth/geometry priors, multi-frame joint generation or explicit 3D representations.

Relevant sources:
- MultiDiff, CVPR 2024: https://openaccess.thecvf.com/content/CVPR2024/html/Muller_MultiDiff_Consistent_Novel_View_Synthesis_from_a_Single_Image_CVPR_2024_paper.html
- Look Outside the Room, CVPR 2022: https://openaccess.thecvf.com/content/CVPR2022/html/Ren_Look_Outside_the_Room_Synthesizing_a_Consistent_Long-Term_3D_Scene_CVPR_2022_paper.html
- Wonderland, CVPR 2025: https://openaccess.thecvf.com/content/CVPR2025/html/Liang_Wonderland_Navigating_3D_Scenes_from_a_Single_Image_CVPR_2025_paper.html
- SAP3D, CVPR 2024: https://openaccess.thecvf.com/content/CVPR2024/html/Han_The_More_You_See_in_2D_the_More_You_Perceive_CVPR_2024_paper.html

Important implication: plausible completion from one view is not equivalent to exact location reconstruction. More independent views can add genuine nonredundant spatial information.

---

# Candidate solution branches

## A. Reference-native 2D / Nano Banana branch
Use original/cleaned environment images directly as visual evidence; request explicit camera/composition changes or final subject synthesis with minimal text.

Advantages:
- minimum setup;
- closest to original evidence;
- no mandatory intermediate canonical environment generation.

Risks:
- large viewpoint changes can hallucinate geometry;
- no explicit world coordinates;
- hard to distinguish camera translation from plausible redraw;
- multi-shot spatial consistency is unknown.

## B. Magnific spatial-edit branch
Use `Expand Image` and `Change Camera Angle` directly from source images, always branching from the authoritative source rather than chaining transformations unless chain behavior itself is under test.

Advantages:
- explicit UI controls for important primitives;
- very low operator complexity;
- multi-reference support for extreme angles.

Risks:
- Change Camera primarily exposes rotation/zoom, not full free camera translation;
- unseen areas remain AI synthesis;
- exact scene fidelity is not guaranteed.

## C. 3D scene-first branch
Reconstruct the location in Magnific 3D Scenes, navigate to the desired camera, then capture a view.

Advantages:
- explicit camera position and FoV;
- free movement through the scene;
- persistent geometry/state across many views;
- matches the desired navigation control metaphor.

Risks:
- reconstruction itself is generated and may be geometrically/visually wrong;
- adjacent Magnific tool, not Nano Banana Pro Spaces Image Generator;
- higher setup/credit cost;
- final apparel/face fidelity is not established.

## D. Hybrid spatial-scaffold branch — high-value hypothesis
Use original environment images as truth, but use 3D Scenes or Change Camera only to derive a **target camera/view scaffold**. Then perform final high-fidelity synthesis in Nano Banana Pro with the required CHARACTER/PRODUCT/environment authorities.

Concept:

`RAW ENVIRONMENT EVIDENCE -> spatial scaffold / target camera view`

then

`TARGET ENV VIEW + ENVIRONMENT EVIDENCE + DRESSED_BODY_FIT + FACE (+ required PRODUCT reinforcement) -> FINAL PHOTO`

Expected advantage: separate the problem of **where the camera is / how space projects** from **how the final person/product is rendered**.

**Status:** HYPOTHESIS. Must be tested; do not promote yet.

---

# Experiment strategy: measure minimum effort, not maximum capability

## Benchmark design — critical
Use a real location for which **several overlapping photographs from different camera positions are available**.

Do not feed all views at once. Hold some views back as ground truth.

Example:
- `A` = input front/primary view;
- `B` = second input view for multi-reference conditions;
- `C` = real held-out target view;
- optionally `D/E` = additional held-out views.

This allows comparison of generated novel views against a real view of the same place instead of judging only plausibility/aesthetics.

Prefer a location with:
- clear depth;
- asymmetrical identifiable landmarks;
- strong material/architectural cues;
- foreground/midground/background structure;
- some occlusion/reveal opportunity;
- enough resolution.

## Stage 0 — entry / clean plate
Test the existing simple removal workflow on people/transient objects.

Keep original source images as factual evidence. A cleaned image is a derived working asset, not proof of hidden geometry.

## Stage 1 — single-source spatial primitives
Always branch from the same source `A`.

Test independently:
1. expand left/right/up/down;
2. wider canvas / “zoom out” via Expand;
3. horizontal camera rotation: modest, medium, extreme;
4. vertical tilt;
5. close/far framing;
6. explicit Nano Banana prompt-only camera changes;
7. explicit camera-translation requests such as “move camera left/back while keeping same place”.

Do not chain outputs during the baseline comparison.

## Stage 2 — marginal value of additional location evidence
Repeat the same target operations with:
- 1 source image;
- 2 overlapping source images;
- 3 if the second produces material improvement and a third contains nonredundant geometry.

Stop adding references when marginal fidelity/control no longer justifies the added complexity.

No fixed optimal reference count is assumed.

## Stage 3 — representation comparison
Compare for the same target held-out view:
- direct Nano Banana/reference-native generation;
- Magnific Change Camera;
- Magnific 3D Scenes standard capture;
- hybrid: spatial scaffold then Nano Banana final reconstruction.

## Stage 4 — navigation consistency
For approaches that claim scene persistence, request a small set of camera positions around the same location and evaluate whether architectural topology, landmark relationships and materials remain coherent.

When ground-truth photos exist, compare against them.

## Stage 5 — subject integration only after spatial control baseline
Once one or more approaches can produce reliable target environment views, compare:

### S1 — direct one-pass synthesis
`ENVIRONMENT evidence + DRESSED_BODY_FIT + FACE -> final photo`

### S2 — environment-view-first edit
Create/select the target empty environment view, then use it as the base image and insert the accepted subject via Nano Banana editing/composition.

### S3 — spatial-scaffold hybrid
Use a 3D/Change-Camera scaffold to specify exact camera/environment projection, then use Nano Banana to render the accepted person/product into that scene.

The objective is not “paste character over background”; success requires the model to solve scale, floor contact, perspective, occlusion, lighting, shadows and atmospheric/color integration coherently.

---

# QC dimensions

## Environment fidelity
1. location identity;
2. persistent architecture/structural landmarks;
3. topology and relative spatial relationships;
4. material identity;
5. fixed scene elements when required;
6. plausible scale.

## Camera/control fidelity
1. intended operation is the correct physical operation;
2. target yaw/pitch/translation/FoV direction;
3. expected parallax/occlusion change;
4. framing accuracy;
5. no unnecessary scene redesign.

## Cross-view consistency
- the same architectural element remains the same object;
- geometry does not migrate or mutate arbitrarily;
- views are mutually compatible where observable;
- held-out real views are matched when available.

## Subject integration QC
1. PRODUCT/SKU fidelity;
2. body/fit fidelity;
3. face identity where required;
4. correct scale relative to scene;
5. grounding/contact with floor/surface;
6. perspective compatibility;
7. foreground/background occlusion correctness;
8. lighting/contact shadows;
9. depth-of-field/atmospheric/color integration;
10. no “Photoshop cutout” appearance.

## Efficiency / operator cost
Record:
- number of source images;
- number of generated intermediate images;
- number of sequential regeneration passes;
- operator actions/nodes;
- prompt complexity;
- need for manual correction;
- credit/time cost where material.

The preferred workflow is the **simplest one that passes fidelity/control gates**, not the one with the most sophisticated representation.

---

# Current conclusions

1. ENVIRONMENT must be treated as a unique spatial-control contour; CHARACTER/PRODUCT packaging is not a template for it.
2. Do not require an ENVIRONMENT triptych or one generated canonical image before evidence shows a need.
3. Preserve raw location evidence as the highest-fidelity factual source.
4. Treat cleaning, outpainting, novel-view synthesis and 3D reconstruction as derived operations.
5. Separate canvas expansion, FoV, camera rotation and camera translation; they are not interchangeable.
6. Single-image large-viewpoint reconstruction is inherently underconstrained; additional overlapping views can carry genuine spatial information.
7. Magnific Spaces already exposes useful primitives (`Expand Image`, `Change Camera Angle`).
8. Magnific `3D Scenes` is the closest currently documented tool to the desired Google-Maps-like navigation model and deserves comparison as a control scaffold, but it is an adjacent surface and not automatically part of the Nano Banana Pro runtime.
9. A hybrid “3D/spatial scaffold for camera control + Nano Banana for final high-fidelity synthesis” is a strong hypothesis, not yet a rule.
10. The next useful work is a held-out-view benchmark, not further abstract architecture design.
