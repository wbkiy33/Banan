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

Under `DEC-20260827-016`, the converse is also explicit: a composite semantic authority does **not** require all of its physical components to be connected to every downstream task. Select physical inputs by the current artifact's information value and gating QC needs.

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

Case-specific PRODUCT artifact count/view set is owned by the applicable `CASE.md`.

### CHARACTER
Owns:
- exact person identity;
- face/head/skin/hair identity;
- stable body morphology and proportions.

Does not own target SKU, current pose, camera, environment, shot lighting or series style.

Conflict: CHARACTER overrides incidental person/body cues elsewhere. Incidental clothing in CHARACTER cannot redefine PRODUCT.

Current persistent physical interface:

`CHARACTER_FACE_ANCHOR + CHARACTER_BODY_ANCHOR + CHARACTER_IDENTITY`

- FACE visual artifact = portrait triptych;
- BODY visual artifact = full-body triptych;
- IDENTITY text binds both as one person and resolves conflicts.

This complete interface defines CHARACTER truth. It is **not** a requirement to inject all three components into every task. For a BODY/fit preparation artifact, BODY may be the only CHARACTER component whose authority is relevant.

### ENVIRONMENT
Owns physical location identity, architecture/material truth and stable spatial relationships. It does not own current camera viewpoint/framing, person/product identity, current pose or shot-specific lighting unless explicitly promoted.

### SERIES STYLE
Owns stable photographic/visual language and series-level rendering/color/texture treatment explicitly specified as persistent. It cannot override factual PRODUCT/CHARACTER/ENVIRONMENT truth or explicit current shot controls.

## Derived preparation artifacts
A derived preparation artifact combines selected persistent truth for a narrower downstream purpose. It does not become a new persistent authority merely because it is useful as a later reference.

Current accepted derived contour:

`CHARACTER_BODY_ANCHOR + PRIMARY PRODUCT/FASHION_PRODUCT + REQUIRED SUPPORTING OUTFIT REFERENCES -> DRESSED_BODY_FIT`

`DRESSED_BODY_FIT` carries:
- accepted body morphology/proportions;
- exact primary PRODUCT on that body;
- garment placement, fit, volume and drape;
- garment-body and garment-garment contact/overlap relations;
- coherent dressed full-body views.

It does not own new FACE identity, new BODY identity or new PRODUCT identity. Source authorities remain canonical.

Default exclusions for this contour:
- FACE/IDENTITY when exact face identity is not a gating artifact value;
- ENVIRONMENT;
- SERIES STYLE;
- unrelated shot controls.

Canonical contract:
- `06_PATTERNS/active/FASHION_DRESSED_BODY_FIT_PREPARATION.md`.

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

## Task-value authority selection
Before compiling runtime inputs, define the artifact's useful truth and gating QC dimensions.

Then connect only authorities/components that materially contribute to those targets.

Examples:
- FACE preparation -> face identity inputs;
- BODY preparation -> body morphology inputs;
- PRODUCT preparation -> product evidence + PRODUCT_SPEC;
- DRESSED_BODY_FIT -> BODY + required apparel truth;
- final photograph -> the subset of FACE/BODY/FIT/PRODUCT/ENVIRONMENT/STYLE/shot controls required by that shot.

Do not equate semantic completeness with runtime completeness.

## Semantic authority ≠ physical input
A semantic authority may be represented by several images/text blocks if the accepted interface requires them, but physical splitting is governed by explicit architecture and information need, not one-role-one-node doctrine.

Several source images may jointly contribute to one authority. Per-image role text is conditional, not automatic.

Likewise, one semantic authority may be used only partially in a task when only one component supplies the required truth. This does not weaken or redefine the full authority.

## One-pass derived assembly
For `DRESSED_BODY_FIT`, use one-pass assembly of all currently required outfit components whenever practical:

`BODY + PRIMARY PRODUCT + supporting top/footwear/etc. -> one dressed-body generation`

Do not serially regenerate established truth to add clothing items one by one unless a concrete technical/fidelity failure requires staging.

This is a workflow default, not a universal causal claim about Nano Banana Pro. Sequential degradation remains an empirical question.

## Prompt language
Prompt language is not architecture-fixed. No English-by-default rule exists. Use the clearest task/operator language unless exact-stack evidence establishes a material difference.

## Stable truth vs derived consequences
Normally regenerate as consequences of persistent truth + current task/shot state:
- folds/drape configuration;
- shadows;
- perspective/projection;
- occlusion;
- contact relationships;
- current visible background view.

For a derived fit artifact, the resulting garment-body fit/drape/contact is useful derived truth of that preparation result while source PRODUCT/BODY identities remain canonical.

## QC dimensions and gating
Available QC dimensions include:
1. PRODUCT/SKU fidelity;
2. CHARACTER face identity fidelity;
3. CHARACTER body morphology fidelity;
4. garment-on-body fit/volume/drape fidelity;
5. supporting outfit fidelity;
6. POSE/ACTION accuracy;
7. CAMERA/COMPOSITION accuracy;
8. ENVIRONMENT identity/spatial fidelity;
9. LIGHTING accuracy/continuity;
10. SERIES STYLE continuity;
11. photographic coherence/realism.

**Do not activate every dimension for every artifact.** Select the gating subset from the task's value target.

Examples:
- `DRESSED_BODY_FIT`: PRODUCT -> FIT -> BODY -> supporting outfit -> cross-view/realism. FACE is not gating by default.
- final identity-sensitive photograph: FACE may become gating again.

Aesthetic success does not compensate for an active gating factual-authority failure. A non-target dimension must not cause rejection merely because that authority exists elsewhere in the project.

## Decision lineage
- `DEC-20260827-011` — representation/runtime boundary;
- `DEC-20260827-012` — current persistent + shot-state architecture;
- `DEC-20260827-013` — CHARACTER interface;
- `DEC-20260827-014` — split gate + PRODUCT_SPEC policy;
- `DEC-20260827-015` — triptych packaging + current FASHION_PRODUCT acceptance;
- `DEC-20260827-016` — derived dressed-body fit preparation + task-value authority selection.

Current preparation contracts:
- `06_PATTERNS/active/PERSISTENT_AUTHORITY_ARTIFACT_PREPARATION.md`;
- `06_PATTERNS/active/FASHION_PRODUCT_TRIPTYCH_PREPARATION.md`;
- `06_PATTERNS/active/FASHION_DRESSED_BODY_FIT_PREPARATION.md`.

Case truth: use the applicable `cases/<CASE_ID>/CASE.md`.
