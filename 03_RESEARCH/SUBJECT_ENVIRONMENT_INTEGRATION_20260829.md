# SUBJECT / CHARACTER INTEGRATION INTO ENVIRONMENT — 2026-08-29

**Status:** active research synthesis / candidate production contour; NOT an `OPERATIONAL_RULE`  
**Scope:** Magnific Spaces + Nano Banana Pro final subject placement into an already selected environment view.

## Current requirement
The target is a photorealistic final photograph in which the prepared dressed person physically occupies the selected environment rather than appearing pasted, collaged or approximately transferred.

Primary control problem: correct physical stature/scale, world position/depth, perspective projection, support/contact, occlusion and scene-consistent illumination while preserving CHARACTER and PRODUCT truth.

The current accepted ENVIRONMENT/SPACE baseline is treated as upstream. This contour starts from an already selected `TARGET_VIEW` of the environment and does not reopen environment navigation unless a concrete integration failure proves that necessary.

## Evidence status

### EXTERNAL_FACT — Google / Gemini
Official Google/DeepMind guidance for Gemini Image / Nano Banana Pro supports:
- editing a scene by swapping or adding characters while retaining the same setting/composition;
- multi-reference composition and subject consistency;
- reference images as identity/detail sources;
- natural-language control over subject, action, setting, composition, camera and lighting.

Sources checked 2026-08-29:
- https://deepmind.google/models/gemini-image/prompt-guide/
- https://deepmind.google/models/gemini-image/pro/
- https://blog.google/products-and-platforms/products/gemini/updated-image-editing-model/
- https://ai.google.dev/gemini-api/docs/image-generation

Boundary: Google model/API capability does not establish exact behavior, reference budget, serialization or fidelity inside Magnific Spaces.

### EXTERNAL_FACT — Magnific Spaces
Official current Spaces docs establish:
- Image Generator accepts a text Prompt and optional multiple image References;
- the Reference limit is model-dependent;
- prompt fields support `@mentions` to other nodes;
- references are visual guidance rather than strict template locks.

Sources checked 2026-08-29:
- https://www.magnific.com/ai/docs/image-nodes
- https://www.magnific.com/ai/docs/image-models-and-modes
- https://www.magnific.com/ai/docs/text-nodes

Boundary: exact Nano Banana Pro reference count/ordering and equivalence or non-equivalence of an image `@mention` versus a physical Reference connection remain `UNKNOWN` for the exact Spaces surface.

### UNKNOWN
No official source found establishes a deterministic metric human-placement API in Nano Banana Pro / Magnific Spaces that guarantees exact centimetres, world coordinates, camera calibration or projected pixel height from an arbitrary scene image.

Therefore metric placement accuracy must not be claimed as a vendor capability before exact-stack evidence.

---

# Subject-to-space domain model

## 1. Subject truth is not placement
Stable identity/body/product truth answers **who/what the subject is**. It does not answer where the subject exists in the current world or how the current camera projects that subject.

Relevant authorities:
- `CHARACTER_FACE_ANCHOR` — face/head identity;
- `CHARACTER_BODY_ANCHOR` — stable body morphology/proportions;
- `CHARACTER_IDENTITY` — existing character binder/conflict policy;
- PRODUCT / `FASHION_PRODUCT` — exact SKU truth;
- `DRESSED_BODY_FIT` — derived body + garment-on-body fit/volume/drape truth.

`DRESSED_BODY_FIT` remains derived and does not replace persistent CHARACTER or PRODUCT authority.

## 2. Fixed target-view condition
For the minimal integration contour, first select the exact environment `TARGET_VIEW` that will receive the person.

Treat that image as authoritative for:
- environment identity/geometry visible in the view;
- current camera viewpoint/projection/composition;
- current visible scene scale cues;
- current visible lighting context.

During subject insertion, do not independently change the camera unless the task explicitly changes from insertion to recomposition.

Reason: if camera pose/projection is allowed to change while subject world position is also being solved, projected subject size becomes underdetermined by two control paths.

## 3. Independent subject degrees of control
For a fixed `TARGET_VIEW`, the minimum semantic controls are:

### A. Physical subject scale / stature
Defines the subject's real-world physical size, not pixel occupancy in the frame.

For a persistent person, stature should normally be stable across shots rather than a per-shot creative knob.

Important limitation: a neutral full-body triptych establishes morphology and proportions visually but does not by itself metrically prove absolute height. If exact stature matters, a verified scalar such as physical height is missing information and may be added semantically without creating a new visual artifact/layer.

### B. Pose / action / orientation
Defines body articulation and stance, including the direction the body faces and which body parts support/contact the environment.

Pose is independent from world placement: the same person can stand at the same location in different poses.

### C. World placement / support anchor
Defines where the posed body occupies the physical scene.

For a standing person, the highest-value representation is the intended support/contact region for the feet on the scene surface plus the intended near/mid/far depth relationship where textual disambiguation is needed.

Do not reduce this concept prematurely to arbitrary X/Y/Z fields. The required semantic fact is **which physical place in the depicted world supports the person**.

World placement and the fixed scene camera jointly determine camera-to-subject distance and perspective relationship.

## 4. Derived consequences, not default independent controls
Given fixed `TARGET_VIEW` + physical stature + pose/orientation + world placement, the following should normally be solved by the generator as physical consequences:

- projected image size of the person;
- perspective foreshortening;
- foot position after projection;
- subject/background and foreground/subject occlusion ordering implied by scene geometry;
- contact with the ground/support surface;
- cast/contact shadows required by the scene lighting;
- relighting of the person to match the environment;
- garment folds caused by the current pose;
- local garment/body/environment occlusion.

These become separate manual controls only after a concrete failure demonstrates that the derived solution is unreliable or ambiguous.

## 5. Camera-to-subject relationship
For insertion into a fixed selected environment view, camera-to-subject relationship is **derived**, not an additional independent subject control.

Conceptual reason: projected size under perspective depends on physical size, depth and the fixed camera projection. If world depth and physical stature are fixed while camera projection is fixed by `TARGET_VIEW`, an additional image-space size command can conflict with the physical solution.

Therefore do not simultaneously make both of the following equal-priority requirements by default:
- "stand at this physical place/depth";
- "occupy this exact percentage/pixel height in the frame".

If composition/image occupancy is the actual priority, change the shot/camera or world placement explicitly; do not silently rescale the same person physically.

## 6. Contact and occlusion
Contact/occlusion are required success criteria but not default semantic authorities.

They derive from:
- scene geometry;
- world placement;
- pose/support state;
- physical subject/body/garment geometry.

Add explicit occlusion instructions only for ambiguous scene geometry or after an observed failure.

## 7. Lighting integration
For a natural insertion into an already selected photographic environment view, scene lighting is the default source of truth for subject illumination.

The subject must be relit to belong to the scene; incidental studio lighting in preparation triptychs must not be copied as final-shot truth.

Independent LIGHTING control is needed only when the shot intentionally changes or adds lighting beyond the existing environment-view illumination.

---

# Downstream CHARACTER / PRODUCT representation

## Persistent truth remains unchanged
Current persistent CHARACTER architecture remains:

`CHARACTER_FACE_ANCHOR + CHARACTER_BODY_ANCHOR + CHARACTER_IDENTITY`

No evidence currently justifies deleting or replacing that architecture.

## Candidate task-optimized final subject representation
For final environment integration, `DRESSED_BODY_FIT` is a strong candidate primary full-body reference because it already packages:
- accepted body morphology/proportions;
- actual dressed silhouette;
- garment-on-body fit/volume/drape;
- useful multi-view embodiment.

This is an `INFERENCE/HYPOTHESIS`, not an accepted replacement of CHARACTER.

### Candidate minimum final inputs
When face identity is visibly important:

`TARGET_VIEW + DRESSED_BODY_FIT + CHARACTER_FACE_ANCHOR + SUBJECT PLACEMENT/POSE CONTROL`

`FASHION_PRODUCT` is added only when direct SKU reinforcement materially improves garment fidelity or when the accepted `DRESSED_BODY_FIT` does not carry enough product truth.

`CHARACTER_BODY_ANCHOR` is not a default additional final reference if an accepted `DRESSED_BODY_FIT` already carries the same body morphology and garment-on-body embodiment; adding both requires a demonstrated information/QC benefit.

`CHARACTER_IDENTITY` is not automatically serialized if explicit reference roles in the runtime instruction already resolve the needed authority relation.

## PRODUCT physical multiplicity
PRODUCT remains one semantic authority even when physically represented by one or several references/artifacts.

Candidate rule:
- all selected PRODUCT references jointly describe the same exact SKU;
- their physical count is variable;
- do not create permanent extra semantic PRODUCT layers merely because another visual artifact is required;
- split only for actual authority/conflict, information-scale, lifecycle, optionality, platform or measured-control reasons under the existing split gate.

---

# Direct placement vs replace-existing-person

## HYPOTHESIS A — direct placement
Insert the prepared subject into the fixed `TARGET_VIEW` using subject truth plus physical placement/pose control.

Potential advantage: no competing source-person morphology, clothing or silhouette.

Potential risk: the generator must solve scale, grounding, pose projection and occlusion from the environment plus semantic placement instruction.

## HYPOTHESIS B — replace existing person
Use a target scene that already contains a person whose projected size, support, depth, pose and occlusion relationships act as a geometric scaffold, then replace that person with the prepared subject.

Potential advantage: the source person supplies a strong 2D/scene placement scaffold.

Potential risk: source-person morphology, garment silhouette, pose details and clothing can compete with CHARACTER/PRODUCT truth. The risk is especially relevant for SKU-critical apparel whose silhouette differs strongly from the source person's clothing/body.

Current conclusion: replacement is **not accepted as the default**. Test it only against direct placement when direct placement shows a concrete scale/contact/pose failure, or when a suitable source person already matches the intended pose and physical footprint closely enough to provide useful geometry without strong authority conflict.

---

# Minimal practical contour candidate

Precondition:
- one already selected final environment `TARGET_VIEW`;
- no camera change during insertion.

Semantic runtime needs:
1. subject truth selected by task value;
2. physical stature invariant if known/required;
3. pose/action/orientation;
4. world placement/support location;
5. preservation/integration success criteria.

Expected derived consequences:
- image-space scale;
- perspective;
- contact;
- occlusion;
- scene-consistent lighting/shadows.

Candidate physical input set for identity-sensitive fashion photography:

`TARGET_VIEW + DRESSED_BODY_FIT + CHARACTER_FACE_ANCHOR (+ PRODUCT evidence only when needed) + one narrow placement/pose instruction -> FINAL_PHOTO`

This is intentionally smaller than connecting the full persistent ontology.

---

# Candidate interface split — not yet instantiated

A future split into `SUBJECT_CONTRACT` and `SUBJECT_CONTROL` is justified only if production testing confirms the contour.

The split has a legitimate lifecycle reason:
- stable contract: authority precedence, fixed-camera rule, physical-integration invariant, derived contact/occlusion/lighting behavior;
- per-shot control: placement + pose/action/orientation, plus any genuinely variable shot requirement.

Do not create separate permanent nodes for SCALE, CONTACT, OCCLUSION, LIGHTING or camera-to-subject geometry unless evidence shows that independent physical controls materially improve results.

---

# Highest-value next experiment

Test direct placement first on one fixed `TARGET_VIEW`.

Hold constant:
- environment view;
- subject references;
- prompt language;
- model/settings;
- requested pose.

Vary only the placement description across a small set of distinct world positions/depths.

Evaluate separately:
1. physical scale/perspective consistency;
2. correct support/contact;
3. occlusion ordering;
4. body/face fidelity;
5. PRODUCT/SKU fidelity;
6. lighting/shadow integration;
7. photographic realism.

Only if direct placement fails specifically on geometry/grounding should the next matched test compare an otherwise equivalent replace-existing-person scaffold.

Experiment plan is not an experiment result.
