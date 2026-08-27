# FASHION CONTROL ARCHITECTURE v0.2

**Scheme:** SCHEME-002  
**Status:** ACTIVE WORKING CANDIDATE; not an `OPERATIONAL_RULE`  
**Scope:** Magnific Spaces + Nano Banana Pro + apparel high-fidelity  
**Updated:** 2026-08-27

## Purpose
Provide one unambiguous semantic model for serial fashion synthesis: preserve stable PRODUCT/CHARACTER/ENVIRONMENT/SERIES STYLE truth while pose, camera/composition and lighting may change per shot.

This file owns semantic authorities and boundaries. Physical preparation is defined by active preparation contracts and accepted decisions.

## Global physical-realization rule
Follow `DEC-20260827-014`: semantic decomposition and physical graph decomposition are separate. Do not create a physical node/text block/reference merely because a semantic subcategory can be named.

Current accepted packaging rule from `DEC-20260827-015`:
- CHARACTER visual artifacts are triptychs;
- PRODUCT visual artifacts are triptychs;
- view-order/directional consistency is preferred where useful but exact views may differ by information need;
- PRODUCT may use one or more triptych artifacts, with additional artifacts requiring split-gate justification.

## Persistent truth authorities

### PRODUCT
Owns:
- exact garment/SKU identity;
- construction and distinctive product details;
- material character;
- stable proportions/cut and silhouette/fit/volume invariants supported by source truth.

Does not own person identity, current pose, camera, environment, shot lighting or series style.

Conflict: PRODUCT overrides incidental garment cues elsewhere.

Current physical interface:

`ALL RELEVANT PRODUCT VISUAL EVIDENCE + PRODUCT_SPEC -> PRODUCT_BUILD -> FASHION_PRODUCT`

- `PRODUCT_SPEC` owns textual SKU truth: what exact PRODUCT this is;
- `PRODUCT_BUILD` owns current standardized output packaging: what to produce now;
- every visual PRODUCT artifact is a triptych;
- same-PRODUCT source images may be used jointly without per-image role mapping unless ambiguity/conflict/QC requires it.

Current trousers use one accepted `FASHION_PRODUCT` triptych: FRONT / 3/4 / SIDE.

### CHARACTER
Owns:
- exact person identity;
- face/head/skin/hair identity;
- stable body morphology and proportions.

Does not own target SKU, current pose, camera, environment, shot lighting or series style.

Conflict: CHARACTER overrides incidental person/body cues elsewhere. Incidental clothing in CHARACTER cannot redefine PRODUCT.

Current physical interface:

`CHARACTER_FACE_ANCHOR + CHARACTER_BODY_ANCHOR + CHARACTER_IDENTITY`

- FACE visual artifact = portrait triptych;
- BODY visual artifact = full-body triptych;
- IDENTITY text binds both as one person and resolves conflicts.

### ENVIRONMENT
Owns physical location identity, architecture/material truth and stable spatial relationships. It does not own current camera viewpoint/framing, person/product identity, current pose or shot-specific lighting unless explicitly promoted.

### SERIES STYLE
Owns stable photographic/visual language and series-level rendering/color/texture treatment explicitly specified as persistent. It cannot override factual PRODUCT/CHARACTER/ENVIRONMENT truth or explicit current shot controls.

## Shot-state controls

### POSE / ACTION
Owns current body configuration, gesture, stance, support and movement/performance state. It must not import incidental identity, product, location, camera or lighting.

### CAMERA / COMPOSITION
Owns current viewpoint, camera position/angle/distance, framing/crop, subject scale/placement, perspective/focal behavior when specified and composition/aspect ratio.

### LIGHTING
Owns current light direction/quality, contrast, shadows and shot-specific illumination state. It changes illumination, not identity, product construction or location geometry.

## Execution contract
Every runtime execution resolves only what is needed from:

**TASK + PRESERVE + ALLOWED CHANGE + SUCCESS CRITERIA**

Do not serialize the full semantic contract into every generator prompt. Compile minimum-sufficient task text under `DEC-20260827-011`.

Output packaging/build instructions belong to runtime/build contracts such as `PRODUCT_BUILD`, not persistent semantic specs such as `PRODUCT_SPEC`.

## Semantic authority ≠ physical input
A semantic authority may be represented by several images/text blocks if the accepted interface requires them, but physical splitting is governed by explicit architecture and information need, not one-role-one-node doctrine.

Several source images may jointly contribute to one authority. Per-image role text is conditional, not automatic.

## Prompt language
Prompt language is not architecture-fixed. No English-by-default rule exists. Use the clearest task/operator language unless exact-stack evidence establishes a material difference.

## Stable truth vs derived consequences
Normally regenerate as consequences of persistent truth + current shot state:
- folds/drape configuration;
- shadows;
- perspective/projection;
- occlusion;
- contact relationships;
- current visible background view.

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
- `DEC-20260827-011` — representation/runtime boundary;
- `DEC-20260827-012` — current persistent + shot-state architecture;
- `DEC-20260827-013` — CHARACTER interface;
- `DEC-20260827-014` — split gate + PRODUCT_SPEC policy;
- `DEC-20260827-015` — triptych packaging + current FASHION_PRODUCT acceptance.

Current preparation contracts:
- `06_PATTERNS/active/PERSISTENT_AUTHORITY_ARTIFACT_PREPARATION.md`;
- `06_PATTERNS/active/FASHION_PRODUCT_TRIPTYCH_PREPARATION.md`.

Current case truth:
- `cases/FASHION_CASE_001/CASE.md`.
