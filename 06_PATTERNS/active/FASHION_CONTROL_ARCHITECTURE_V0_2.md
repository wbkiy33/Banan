# FASHION CONTROL ARCHITECTURE v0.2

**Scheme:** SCHEME-002  
**Status:** ACTIVE WORKING CANDIDATE; not an `OPERATIONAL_RULE`  
**Scope:** Magnific Spaces + Nano Banana Pro + apparel high-fidelity  
**Updated:** 2026-08-27

## Purpose
Provide one unambiguous semantic model for serial fashion synthesis: preserve stable product/person/location/series truth while pose, camera/composition and lighting may change per shot.

This file owns **semantic authorities and boundaries only**. It does not prescribe one physical node/reference per authority and does not own current case assets.

Current physical/preparation candidates:
- `06_PATTERNS/active/PERSISTENT_AUTHORITY_ARTIFACT_PREPARATION.md`

Current case truth:
- `cases/FASHION_CASE_001/CASE.md`

## Global physical-realization rule
Follow `DEC-20260827-014`.

Semantic decomposition and physical graph decomposition are separate decisions. Do not create a physical node/text block/reference merely because a semantic subcategory can be named.

Split one authority physically only for a concrete authority, information-scale, lifecycle, optionality, platform or measured-control reason. If candidate controls have the same owner, authority, lifecycle and consumer, merge them by default.

## Persistent truth authorities

### PRODUCT
Owns:
- exact garment/SKU identity;
- construction and distinctive product details;
- material character;
- stable proportions/cut and silhouette/fit invariants supported by source truth.

Does not own person identity, current pose, camera, environment, shot lighting or series style.

Conflict: PRODUCT overrides incidental garment cues in CHARACTER, pose/style/environment references or other inputs.

Physical representation remains task/evidence dependent. Current text-side preparation candidate is one `PRODUCT_SPEC`; conceptual construction/fit/material/detail categories do not automatically require separate nodes.

### CHARACTER
Owns:
- exact person identity;
- face/head/skin/hair identity;
- stable body morphology and proportions.

Does not own target SKU, current pose, camera, environment, shot lighting or series style.

Conflict: CHARACTER overrides incidental person/body cues elsewhere. Incidental clothing in CHARACTER cannot redefine PRODUCT.

Current working physical interface is defined separately by `DEC-20260827-013` as one CHARACTER authority represented by `CHARACTER_FACE_ANCHOR + CHARACTER_BODY_ANCHOR + CHARACTER_IDENTITY`.

### ENVIRONMENT
Owns:
- physical location identity;
- architecture, structural elements and material truth;
- stable spatial relationships required for recognizable continuity.

Does not own current camera viewpoint/framing, person/product identity, current pose, or shot-specific lighting unless a particular lighting state is explicitly promoted as persistent environment truth.

Conflict: ENVIRONMENT overrides incidental background/location content elsewhere.

### SERIES STYLE
Owns:
- stable photographic/visual language of the series;
- rendering character, realism target and series-level color/texture treatment explicitly specified as persistent.

Does not own factual product/person/location truth, exact current camera placement/composition, current pose or shot-specific lighting.

Conflict: STYLE influences how the scene is photographed/rendered but cannot override factual authorities or explicit current shot-state controls.

## Shot-state controls

### POSE / ACTION
Owns current body configuration, gesture, stance, support and movement/performance state.

It must not import incidental identity, clothing design, location, camera or lighting from a pose reference. A physical pose reference is optional.

### CAMERA / COMPOSITION
Owns current viewpoint, camera position/angle/distance, framing/crop, subject scale/placement, perspective/focal behavior when specified, and composition/aspect-ratio target.

It must not redesign PRODUCT, CHARACTER or ENVIRONMENT. It may be supplied by text/reference/other minimum-sufficient control.

### LIGHTING
Owns current light direction/quality, contrast, shadows and shot-specific illumination state.

It changes illumination, not identity, product construction or location geometry.

## Execution contract
Every runtime execution resolves only what is needed from:

**TASK + PRESERVE + ALLOWED CHANGE + SUCCESS CRITERIA**

- TASK — required result now.
- PRESERVE — persistent truths/continuity that must remain invariant.
- ALLOWED CHANGE — intended shot-state deltas.
- SUCCESS CRITERIA — visible acceptance conditions; PRODUCT/SKU fidelity is gating when the current case says so.

Do not serialize this full contract into every generator prompt. Compile the minimum sufficient current-task specification under `DEC-20260827-011`.

Output packaging/build instructions belong here in runtime execution, not inside persistent authority specifications such as `PRODUCT_SPEC`.

## Semantic authority ≠ physical input
A semantic authority may be represented by one image, several images, text, resolved mentions or combinations. One image may contain information about several dimensions, but only explicitly assigned authority is binding.

Physical realization is chosen by preparation/task evidence and the split gate, not by a one-role-one-node doctrine.

Several images may all contribute jointly to one semantic authority. Per-image role text is conditional: use it when authority/ambiguity/conflict requires it, not merely because multiple images are present.

## Prompt language
Prompt language is not part of the semantic architecture. No English-by-default rule exists. Use the clearest task/operator language unless controlled exact-stack evidence establishes a material difference. Keep language fixed within matched comparisons when language is not the tested variable.

## Stable truth vs derived consequences
Normally regenerate as consequences of persistent truth + current shot state:
- folds/drape configuration;
- shadows;
- perspective/projection;
- occlusion;
- contact relationships;
- current visible background view.

Do not lock these as independent persistent truth unless the task specifically requires it.

## QC dimensions
Evaluate separately:
1. PRODUCT/SKU fidelity;
2. CHARACTER identity/body fidelity;
3. POSE/ACTION accuracy;
4. CAMERA/COMPOSITION accuracy;
5. ENVIRONMENT identity/spatial fidelity;
6. LIGHTING accuracy/continuity;
7. SERIES STYLE continuity;
8. photographic coherence/realism.

Aesthetic success does not compensate for a gating factual-authority failure.

## Decision lineage
- representation/runtime boundary: `DEC-20260827-011`;
- current 4-persistent + 3-shot + execution architecture: `DEC-20260827-012`;
- current composite CHARACTER interface: `DEC-20260827-013`;
- minimum-sufficient physical split + PRODUCT_SPEC policy: `DEC-20260827-014`.

The prior five-role realization (`DEC-20260826-007`) is superseded and retained only as historical comparison.

## Evidence status
This is an evidence-informed architecture candidate. Its exact-stack benefit remains unproven until matched testing (`EXP-20260827-008`). PRODUCT physical representation remains under active P2 testing.
