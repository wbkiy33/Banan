# FASHION DRESSED-BODY FIT PREPARATION

**Status:** ACTIVE CURRENT CONTRACT  
**Updated:** 2026-08-27  
**Scope:** SCHEME-002 / derived apparel fit preparation  
**Decision:** `00_SYSTEM/DECISIONS/DEC-20260827-016.md`

## Purpose
Create a high-value full-body preparation artifact that preserves an accepted body while transferring the required outfit onto it with maximum garment/SKU fidelity, realistic fit and minimum unnecessary generation/reconstruction.

This contract defines a **derived preparation artifact**, not a new persistent semantic authority.

Canonical semantic label:

`DRESSED_BODY_FIT`

## Core principle
Select inputs by **the value of the artifact being built**, not by the maximum completeness of upstream semantic packages.

A composite authority does not imply that every component must be physically connected to every downstream task.

For this contour:

**target value = BODY truth + garment-on-body FIT truth**.

Therefore the default compiler is:

`CHARACTER_BODY_ANCHOR + PRIMARY PRODUCT/FASHION_PRODUCT + REQUIRED SUPPORTING OUTFIT REFERENCES -> ONE DRESSED_BODY_FIT GENERATION`

Do not automatically add FACE, IDENTITY, ENVIRONMENT or SERIES STYLE.

## Semantic status
`DRESSED_BODY_FIT`:
- is derived from existing authorities;
- does not replace `CHARACTER_BODY_ANCHOR`;
- does not replace `CHARACTER_FACE_ANCHOR`;
- does not replace PRODUCT/FASHION_PRODUCT truth;
- is not final CHARACTER identity;
- is not a final fashion photograph;
- exists to carry useful garment-on-body integration forward to later synthesis.

The original persistent authorities remain canonical for their own truth.

## Inputs and authority

### `CHARACTER_BODY_ANCHOR` — required body authority
Owns:
- stable body morphology;
- full-body proportions;
- build;
- body geometry across the preparation views.

Its neutral preparation clothing, white background and other packaging details are incidental. Requested clothing replaces preparation clothing.

Do not regenerate a different body merely to accommodate the garments. Garments must be fitted to the accepted body.

### Primary PRODUCT / `FASHION_PRODUCT` — required when it is the target SKU
Owns:
- exact SKU/product identity;
- construction and distinctive product details;
- stable proportions/silhouette/volume;
- material character supported by the artifact;
- characteristic fit behavior.

When dressed onto the body, preserve the exact PRODUCT rather than converting it toward a category stereotype.

The current primary PRODUCT has highest clothing fidelity priority.

### Supporting outfit references — optional, same-pass
Examples:
- top / T-shirt / tank / jacket reference;
- footwear reference;
- another required outfit component.

Each supporting reference owns only the visible truth of that requested item.

A supporting item does **not** automatically require a separate PRODUCT preparation pipeline. Use the minimum physical representation that adequately carries its current required fidelity.

Strengthen its preparation only when a concrete ambiguity, repeated fidelity failure, independent reuse/lifecycle need or measured control benefit justifies doing so.

## Deliberate exclusions
By default do **not** connect:
- `CHARACTER_FACE_ANCHOR`;
- `CHARACTER_IDENTITY`;
- `FASHION_ENVIRONMENT`;
- `FASHION_STYLE`;
- unrelated shot-state controls.

Reason: they do not contribute to the gating value of this artifact.

Exact face resemblance in a distant full-body fit triptych is incidental. FACE truth remains independently preserved and is reintroduced later when final-shot synthesis actually requires it.

Do not spend reference budget, prompt complexity or generator attention on non-gating truth.

## One-pass assembly invariant
When the current outfit components can reasonably be assembled together, create the complete required dressed-body artifact in **one generation from the accepted authorities/references**.

Preferred topology:

`BODY + PRIMARY PRODUCT + TOP + FOOTWEAR (+ other required outfit refs) -> ONE GENERATION`

Do not default to:

`BODY -> trousers -> regenerated body -> top -> regenerated body -> footwear`.

Sequential staging is allowed only when a concrete technical or fidelity failure shows that one-pass assembly is inadequate for the current case.

Rationale status:
- one-pass assembly is an accepted workflow policy for minimizing repeated reconstruction and operator actions;
- sequential degradation has been observed in production, but its exact general causal mechanism is not treated as a universal Nano Banana Pro rule before sufficient evidence.

## Transfer objective
The generator is not asked to invent a new dressed person from scratch.

It should:
1. keep the accepted full-body morphology/proportions from `CHARACTER_BODY_ANCHOR`;
2. remove/replace incidental preparation clothing as required;
3. transfer the exact primary PRODUCT onto that body;
4. add required supporting outfit items in the same pass;
5. solve physically coherent garment-body and garment-garment interactions;
6. preserve the useful three-view preparation geometry.

## Derived truth carried by the artifact
The artifact is valuable for:
- waistband/garment placement relative to the body;
- silhouette on the accepted morphology;
- fit;
- volume;
- drape;
- natural folds that arise from this body/garment combination;
- overlap/contact between garments;
- footwear/hem interaction;
- coherent dressed-body appearance from multiple views.

These are derived fit/integration consequences, not new independent persistent identities.

## Output contract
Default current output:
- one full-body triptych;
- FRONT / 3/4 / SIDE;
- same accepted body in all panels;
- same complete requested outfit in all panels;
- consistent scale/framing/vertical placement;
- neutral preparation presentation suitable for later reference use;
- photorealistic physical integration;
- no labels/text/borders/extra objects.

Triptych packaging follows the current Banan preparation architecture; this contract does not claim universal model optimality.

## QC hierarchy
Evaluate in this order:
1. **primary PRODUCT/SKU fidelity**;
2. **correct fit, volume, drape and placement of the primary PRODUCT on the accepted body**;
3. **accepted BODY morphology/proportions/build**;
4. supporting outfit item fidelity;
5. garment-to-garment and garment-to-body physical coherence;
6. FRONT / 3/4 / SIDE coherence;
7. photorealism.

A beautiful result that changes the primary SKU or body morphology fails.

Face resemblance is not a gating QC dimension for this artifact.

## Runtime compilation rule
Runtime text must be narrow and result-first.

Include only:
- what body must remain fixed;
- which clothing references must replace the preparation clothing;
- authority precedence necessary to prevent body/SKU drift;
- the required triptych output;
- visible success criteria;
- targeted corrective detail only when a real failure requires it.

Do not serialize the full CHARACTER contract, full PRODUCT ontology or repository rationale into the generator prompt.

## Conflict policy
If sources compete:
1. primary PRODUCT wins for its own garment/SKU truth;
2. `CHARACTER_BODY_ANCHOR` wins for body morphology/proportions;
3. each supporting outfit reference wins only for its own item;
4. incidental preparation clothing/background from BODY does not override requested outfit;
5. incidental person/body cues inside garment references do not override BODY;
6. incidental garment cues in BODY do not override PRODUCT/outfit references.

## Expansion gate
Do not add a new node, artifact, text block or staged generation merely because another outfit concept can be named.

Add complexity only when it prevents a concrete ambiguity/failure or provides independent reusable value.

Examples that can justify expansion:
- a supporting garment repeatedly loses SKU-critical construction;
- one-pass assembly demonstrably cannot preserve a required item;
- a garment needs independent reuse across many looks;
- platform/dataflow requires a separate representation;
- measured QC shows a stronger preparation artifact materially improves output.

Absent such evidence, keep the contour physically minimal.

## Final-shot boundary
Later final photographic synthesis may combine, as needed:
- `CHARACTER_FACE_ANCHOR` / face identity truth;
- `DRESSED_BODY_FIT` / body + garment fit truth;
- PRODUCT authority where SKU reinforcement is needed;
- ENVIRONMENT;
- SERIES STYLE;
- current POSE / CAMERA / LIGHTING.

That later synthesis does not change ownership: FACE remains FACE truth, BODY remains BODY truth, PRODUCT remains SKU truth, and `DRESSED_BODY_FIT` remains a derived integration/reference artifact.
