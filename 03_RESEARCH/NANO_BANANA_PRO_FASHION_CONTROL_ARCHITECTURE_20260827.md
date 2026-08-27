# Nano Banana Pro fashion control architecture — 2026-08-27

**Status:** evidence-backed synthesis / architecture candidate; NOT an `OPERATIONAL_RULE`  
**Scope:** Magnific Spaces + Nano Banana Pro + apparel high-fidelity  
**Purpose:** improve execution efficiency, output quality and controllability for serial fashion synthesis.

## Question
What semantic control separation gives Banan the clearest control over what must remain stable and what may change per shot, without multiplying references or prompt text unnecessarily?

## External evidence

### Official Google Nano Banana Pro prompting guidance
Source: https://blog.google/products-and-platforms/products/gemini/prompting-tips-nano-banana-pro/

Google separates prompt/control concerns including:
- subject;
- composition;
- action;
- location;
- style;
- editing instructions;
- composition/aspect ratio;
- camera and lighting details;
- explicit roles for uploaded reference images.

The important architectural implication is not the labels themselves but the separation of independently controllable dimensions and explicit reference-role assignment.

### Official Google Gemini image-generation documentation
Existing source record: `03_RESEARCH/SOURCE_REGISTRY.md` → `OG-20260826-001`.

Relevant supported facts:
- Nano Banana Pro / Gemini 3 Pro Image supports multimodal reference-conditioned generation/editing;
- Google distinguishes high-fidelity object inputs, character-consistency inputs and style references;
- an advanced-composition example combines a separate dress image and person image with explicit role wording;
- high-fidelity guidance recommends describing critical protected features and keeping them unchanged.

### Magnific Spaces integration constraint
Existing sources: `OM-20260826-002` through `OM-20260826-005` in `SOURCE_REGISTRY.md`.

Spaces provides prompt text, dynamic mentions and multi-image Reference input, but does not expose Banan's semantic authorities as first-class model controls. Therefore Banan must define semantic roles itself while avoiding unverified assumptions about physical reference ordering/binding.

## Diagnosis of SCHEME-002 v0.1
The five-role candidate was useful but combined controls that need independent shot-level variation:
- `ENVIRONMENT` also owned lighting;
- `STYLE` also owned camera specification;
- `POSE` was treated alongside persistent truth even though pose is normally a per-shot variable.

This reduces controllability because changing camera, lighting or pose can implicitly compete with persistent references that also carry those properties.

## Candidate control model: 4 + 3 + 1

### Four persistent truth authorities
1. **PRODUCT** — exact garment/SKU identity, construction, material character and fit invariants.
2. **CHARACTER** — exact person identity and stable body morphology/proportions.
3. **ENVIRONMENT** — physical location identity, architecture/materials and spatial truth.
4. **SERIES STYLE** — stable photographic rendering/capture language and series-level aesthetic continuity.

### Three shot-state controls
1. **POSE / ACTION** — current body configuration, gesture, support and movement state.
2. **CAMERA / COMPOSITION** — current viewpoint, distance, angle, framing/crop, perspective/focal behavior and aspect ratio.
3. **LIGHTING** — current direction, quality, contrast, exposure relationship and shot-specific lighting delta.

### One execution contract
**TASK + PRESERVATION / ALLOWED CHANGE** — what to generate now, which authorities must remain invariant, what may change, and the acceptance criteria.

## Critical implementation rule
**Semantic control dimensions are not a requirement for eight separate physical references or nodes.**

A control dimension may be represented by:
- an authoritative image reference;
- text;
- a resolved Magnific mention;
- a task-specific reference;
- or information already sufficiently carried by another trusted input.

Choose the minimum sufficient representation for the task. Do not add a reference merely because a semantic dimension exists.

One visual input may legitimately carry several useful properties, but its incidental information must not silently become authority for unrelated layers.

## Authority/conflict implications
- PRODUCT overrides incidental clothing/product information in CHARACTER, POSE, STYLE or ENVIRONMENT references.
- CHARACTER overrides incidental face/body identity in pose/style/environment references.
- ENVIRONMENT overrides incidental background/location information in character/pose/style references.
- SERIES STYLE governs stable photographic language but does not own the current camera placement/composition or shot-specific lighting.
- POSE/ACTION does not own clothing design, identity, background or camera.
- CAMERA/COMPOSITION does not redesign the subject/product/location.
- LIGHTING changes illumination, not identity, geometry or SKU construction.
- TASK/PRESERVATION defines the currently permitted deltas and resolves intentional task-level changes.

## Stable truth vs derived consequences
Do not independently lock consequences that should be regenerated from the current state. Folds, shadows, perspective, occlusion, contact relationships and visible background projection should normally emerge from persistent truth + current pose/camera/lighting.

## Expected operational benefit — status: HYPOTHESIS
The 4+3+1 separation is expected to improve:
- **efficiency** — persistent truth is not redescribed for each shot and no reference is added without need;
- **quality** — critical SKU/person/location truth has explicit protection from incidental reference content;
- **controllability** — pose, camera/composition and lighting can change independently without redefining the persistent subject stack;
- **diagnosability** — failures can be attributed to a specific control dimension more cleanly.

These benefits are reasoned hypotheses supported by official control guidance, not yet a measured Nano Banana Pro Spaces result.

## Validation requirement
Before promotion to `OPERATIONAL_RULE`, run matched exact-stack tests comparing the prior five-role realization with the 4+3+1 control split while keeping source truth and target shot constant. Evaluate product fidelity first, then character identity, pose, camera/composition, environment, lighting, style continuity and photographic realism.

Related plan:
- `04_EXPERIMENTS/EXP-20260827-008_FASHION_CONTROL_DIMENSION_SPLIT_PLAN.md`

## Relationship to prior architecture
This synthesis evolves SCHEME-002 rather than discarding its useful authorities. PRODUCT, CHARACTER, ENVIRONMENT and STYLE remain; POSE becomes explicit shot state, while CAMERA/COMPOSITION and LIGHTING are separated from STYLE and ENVIRONMENT.
