# SINGLE PRODUCTION ANCHOR

**Status:** ACTIVE WORKING CANDIDATE  
**Scope:** Magnific Spaces + Nano Banana Pro apparel production where one accepted image already contains the target person wearing the target outfit  
**Updated:** 2026-09-28

## Purpose
Provide a physically minimal operational contour for fast production when the operator already has **one good accepted image** that contains both:
- the exact recognizable person;
- the exact target outfit/product on that person.

The goal is not to decompose the setup into full reusable CHARACTER / PRODUCT preparation artifacts first, but to branch directly from this one accepted anchor into many new independent photographs while preserving person identity, outfit identity, fit and material appearance.

This contour is intended for **operational throughput**. It does not replace the fuller reusable architecture in `SCHEME-002`.

## Core topology
Preferred production topology:

`ONE ACCEPTED PRODUCTION_ANCHOR + CURRENT SHOT -> ONE NEW PHOTOGRAPH`

For a series:

`PRODUCTION_ANCHOR -> SHOT 1`  
`PRODUCTION_ANCHOR -> SHOT 2`  
`PRODUCTION_ANCHOR -> SHOT 3`

Do **not** default to output chaining:

`PRODUCTION_ANCHOR -> SHOT 1 -> SHOT 2 -> SHOT 3`

Branch every new shot directly from the accepted anchor unless a task-specific reason justifies another topology.

## What `PRODUCTION_ANCHOR` is
`PRODUCTION_ANCHOR` is one accepted image used as the **sole primary visual authority** for the current operational task.

It can carry, in one compact package:
- recognizable face/head identity as visible in the anchor;
- visible body build/proportions;
- exact outfit/SKU identity as visible in the anchor;
- garment-on-body fit and silhouette;
- material appearance;
- visible construction/details/color;
- the overall already-accepted person+outfit state.

This is an **operational bundling**, not a new persistent semantic owner.

`PRODUCTION_ANCHOR` does **not** replace:
- `@FASHION_CHARACTER` as the canonical owner of full person identity/body truth;
- `@FASHION_PRODUCT` as the canonical owner of full SKU truth.

If those must be controlled independently, use `SCHEME-002` instead of forcing this shortcut.

## What may change per shot
Each new shot may change only the current shot state requested by the task, for example:
- POSE / ACTION;
- CAMERA / COMPOSITION;
- ENVIRONMENT;
- LIGHTING;
- the derived folds, shadows, perspective, occlusion and visible background consequences that physically follow from those changes.

## What must stay fixed
Unless explicitly changed by the task, preserve:
- the same recognizable person;
- the same outfit / product / SKU;
- the same body-to-garment fit character;
- the same material identity/appearance;
- the same visible distinctive construction/details;
- the same color identity.

Do not redesign the person or the clothing.

## Best-fit use cases
Use this contour when most of the following are true:
1. one accepted image already shows the right person in the right clothing;
2. the operator mainly needs new fashion/advertising shots rather than independent person/product preparation artifacts;
3. direct operational speed matters more than maximum decomposition/reusability;
4. the anchor already carries enough visible truth for the requested shot family;
5. repeated output-to-output regeneration is undesirable;
6. the task does not require a strong independent back/side/rear truth package before production.

## Escalation gate — when not to use this shortcut
Escalate to fuller preparation (`SCHEME-002`) when any of the following become gating:
- independent control of person and product is required;
- the garment or person must be reused separately across many contexts;
- hidden or weakly observed garment truth must be established more reliably;
- exact side/back views or isolated product preparation are important;
- the single anchor underdetermines crucial truth;
- QC repeatedly fails because the bundled shortcut is too weak.

## Runtime prompt posture
Runtime text should be short, result-first and explicit about the bundle.

Typical posture:
1. treat `@PRODUCTION_ANCHOR` as the sole visual authority for both person and outfit;
2. preserve exact person + exact outfit + exact material appearance;
3. state only the requested shot changes;
4. forbid redesign/drift;
5. if needed, add one targeted correction for an observed failure.

Do not serialize the full SCHEME-002 ontology into these operational prompts.

### Baseline runtime skeleton

```text
Use @PRODUCTION_ANCHOR as the sole visual authority for both the person and the outfit.

Preserve the exact same recognizable person and the exact same outfit from the anchor: same face identity, same visible body character, same garment design, same construction details, same proportions, same fit, same color and the same material appearance.

Change only the requested shot state: pose/action, camera/composition, environment and lighting, plus the physically corresponding folds, shadows, highlights, perspective and occlusion.

Create one new coherent photorealistic photograph directly from @PRODUCTION_ANCHOR.
Do not redesign the person or the outfit.
```

This is a starting runtime, not an immutable full prompt.

## WINDSTOPPER compatibility
This contour is especially relevant when the garment material is treated as `WINDSTOPPER` and the accepted anchor already shows the best available material truth.

When `WINDSTOPPER` is active:
- preserve the exact visual material appearance from the anchor/reference;
- keep the surface visually smooth and fine-scaled at normal photographic distance;
- preserve restrained sheen and broad soft highlight behavior;
- do not reinterpret the material as coarse knit/weave, plastic, vinyl, satin or CGI.

Use `05_KNOWLEDGE/WINDSTOPPER_MATERIAL_HANDLING.md` for the material-specific operational rule.

## QC priorities
Evaluate in this order:
1. same outfit / SKU identity;
2. same recognizable person;
3. material identity/appearance continuity;
4. continuity of fit/silhouette/drape character on the same person;
5. requested shot-state change accuracy;
6. overall photographic coherence/realism.

An attractive image that changes the SKU, the person, or the material identity fails.

## Evidence / validation boundary
This is an active working candidate motivated by current production needs and by repository observations about:
- the need for branch-from-anchor topology in these tasks;
- the special sensitivity of `WINDSTOPPER`-type material fidelity;
- the operational inefficiency/risk of unnecessary regeneration chains.

It is **not** yet promoted as a universally validated rule for all apparel tasks.
