# FASHION CONTROL ARCHITECTURE v0.2

**Scheme:** SCHEME-002  
**Status:** ACTIVE WORKING CANDIDATE; not an `OPERATIONAL_RULE`  
**Scope:** Magnific Spaces + Nano Banana Pro + apparel high-fidelity  
**Decision:** `DEC-20260827-012`

## Objective
Provide a controllable semantic contract for serial fashion synthesis: preserve stable product/person/location/series truth while allowing pose, camera/composition and lighting to change per shot without unintended redesign.

## Architecture

### Persistent truth authorities

#### PRODUCT
Owns:
- exact garment/SKU identity;
- construction and distinctive design details;
- material character;
- stable silhouette/fit invariants supported by source truth.

Does not own:
- person identity;
- current pose/action;
- camera/composition;
- environment;
- lighting;
- photographic style.

Conflict rule: PRODUCT overrides incidental clothing/product cues in CHARACTER, POSE, STYLE, ENVIRONMENT or other shot references.

#### CHARACTER
Owns:
- exact person identity;
- face/head/hair identity;
- stable body morphology and proportions.

Does not own:
- target SKU/product design unless explicitly merged by the case contract;
- current pose;
- camera/composition;
- environment;
- lighting;
- series style.

Conflict rule: CHARACTER overrides incidental identity/body cues in pose/style/environment references. Incidental clothing in CHARACTER must not redesign PRODUCT.

#### ENVIRONMENT
Owns:
- physical location identity;
- architecture, structural elements and material truth;
- stable spatial relationships needed to keep the location recognizable.

Does not own:
- current camera viewpoint/framing;
- current subject pose;
- shot-specific lighting state unless the case explicitly makes a lighting condition part of persistent environment truth;
- product/person identity.

Conflict rule: ENVIRONMENT overrides incidental background/location content in character/pose/style references.

#### SERIES STYLE
Owns:
- stable photographic/visual language of the series;
- rendering character, realism target, color/texture treatment and other series-level aesthetic continuity explicitly supported by the style authority.

Does not own:
- exact current camera placement, framing or composition;
- current pose/action;
- shot-specific lighting;
- product/person/location identity.

Conflict rule: STYLE may influence how the scene is photographed/rendered but cannot override factual authorities or current shot-state controls.

## Persistent-authority artifact objective
Each persistent authority should, when useful, be prepared as the most accurate canonical artifact for its own truth layer: maximize owned information, coverage and fidelity while minimizing unrelated/conflicting visual evidence.

This is an **authority-artifact preparation goal**, not a requirement for one physical node per semantic layer. A canonical authority may use one image, a multi-view sheet, several complementary images, text metadata, or a combination, provided the representation is minimum-sufficient and passes source-QC.

Detailed active preparation contract:
- `06_PATTERNS/active/PERSISTENT_AUTHORITY_ARTIFACT_PREPARATION.md`

Specific preparation geometries remain candidates until validated in the exact stack; do not promote a view count or format merely because it is visually comprehensive.

## Shot-state controls

### POSE / ACTION
Owns the current body configuration, gesture, support, stance and movement/performance state.

It must not import incidental clothing design, person identity, location, camera or lighting from a pose reference.

A physical pose reference is optional; pose may be supplied textually when sufficient.

### CAMERA / COMPOSITION
Owns current:
- viewpoint and camera position;
- angle and distance;
- framing/crop;
- subject scale/placement;
- perspective/focal behavior when specified;
- aspect ratio / composition target.

It must not redesign PRODUCT, CHARACTER or ENVIRONMENT.

Camera/composition can be supplied by text, a reference, or other minimum-sufficient control; it is not automatically a persistent visual authority.

### LIGHTING
Owns current:
- direction and quality of light;
- contrast and shadow behavior;
- exposure relationship;
- shot-specific lighting delta from the series/location baseline.

It changes illumination, not identity, product construction or physical location truth.

## Execution contract

Every runtime execution should resolve only what is needed from:

**TASK + PRESERVE + ALLOWED CHANGE + SUCCESS CRITERIA**

- TASK — what image/result is required now.
- PRESERVE — which persistent truths and continuity properties must remain invariant.
- ALLOWED CHANGE — which shot-state dimensions may change.
- SUCCESS CRITERIA — what must be visibly correct for acceptance, with PRODUCT/SKU fidelity first when the case says so.

Do not serialize this full semantic contract into every generator prompt. Compile the minimum sufficient current-task specification under `DEC-20260827-011`.

## Semantic dimension ≠ physical reference
Do not create one node/reference per control dimension by default.

Choose the minimum sufficient representation:
- authoritative image reference;
- Text/reference mention;
- prompt text;
- task-specific image;
- information already adequately carried by another trusted input.

One image may legitimately provide useful information for more than one dimension, but only explicitly assigned authority is binding. Incidental content is non-authoritative for unrelated layers.

## Stable truth vs derived consequences
Normally regenerate these as consequences of persistent truth + current shot state:
- folds/drape configuration;
- shadows;
- perspective/projection;
- occlusion;
- contact relationships;
- current visible background view.

Do not lock derived consequences as independent truth unless the task explicitly requires them.

## QC dimensions
Evaluate separately:
1. PRODUCT/SKU fidelity;
2. CHARACTER identity/body fidelity;
3. POSE/ACTION accuracy;
4. CAMERA/COMPOSITION accuracy;
5. ENVIRONMENT identity/spatial fidelity;
6. LIGHTING accuracy/continuity;
7. SERIES STYLE continuity;
8. overall photographic coherence/realism.

A visually attractive result does not compensate for a gating failure in a higher-priority authority.

## Evidence status
The control separation is evidence-informed architecture and remains a hypothesis about superior exact-stack performance.

Research basis:
- `03_RESEARCH/NANO_BANANA_PRO_FASHION_CONTROL_ARCHITECTURE_20260827.md`
- `03_RESEARCH/NANO_BANANA_PRO_MULTIMODAL_REFERENCE_MECHANICS_20260827.md`

Validation plan:
- `04_EXPERIMENTS/EXP-20260827-008_FASHION_CONTROL_DIMENSION_SPLIT_PLAN.md`
