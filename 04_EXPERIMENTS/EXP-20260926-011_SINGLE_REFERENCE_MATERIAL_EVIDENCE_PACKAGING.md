# EXP-20260926-011 — Single-reference material evidence packaging

**Date planned:** 2026-09-26  
**Updated:** 2026-09-28  
**Status:** DEFERRED / PRODUCTION-EMBEDDED; NOT RUN AS A STANDALONE CONTROLLED EXPERIMENT  
**Surface:** Magnific Spaces  
**Model:** Nano Banana Pro

## Current decision
Dedicated standalone material testing is paused by user decision.

Do not interrupt production solely to execute this plan. If a real WINDSTOPPER production case naturally provides the required comparable inputs, the A/B/C comparison may be run opportunistically and the result recorded.

Current active handling is owned by:
- `05_KNOWLEDGE/WINDSTOPPER_MATERIAL_HANDLING.md`.

Current lexical-test evidence:
- `02_EMPIRICAL/OBS-20260928-019_WINDSTOPPER_LEXICAL_MATERIAL_TESTS.md`.

## Question
Can a single physical reference file that combines one accepted dressed anchor with real material-detail crops preserve a distinctive moderately glossy sportswear material better than the dressed anchor alone, while approaching the fidelity of the same evidence supplied as separate references?

## Hypothesis
A single-file multi-scale evidence plate may improve material fidelity over one ordinary dressed anchor because it exposes additional scale/angular material information without requiring multiple downstream reference slots.

This hypothesis is not yet evidence-backed.

## Production constraint
Desired deployment uses exactly one downstream production reference and branches every shot independently from it. Sequential output-to-output editing is excluded.

## Fixed inputs
Use one exact suit/SKU and one accepted person/body.

Underlying visual evidence for compared arms must be the same as far as practical:
- one accepted dressed full/three-quarter anchor image;
- two real-source material crops from the exact same suit selected for nonredundant material information.

The material crops should preferably show:
1. broad/relatively flat cloth with base texture + sheen;
2. curved/folded cloth showing highlight roll-off.

No generated material crop if equivalent real source pixels exist.

## Independent variable
**Physical packaging of the same material evidence at downstream generation.**

### Arm A — one ordinary reference
Only the dressed anchor image.

### Arm B — one composite reference file
One file containing the exact same dressed anchor as the dominant element plus the exact two material crops used in Arm C. Crops are visually subordinate and separated from the hero image.

Prompt states that detail crops are evidence for the suit's material only and are not target layout/composition.

### Arm C — diagnostic ceiling, separate references
Dressed anchor + the same two material crops as separate Image References.

Arm C is **not** the intended production topology. It exists to distinguish "one-file packing failed" from "extra material evidence itself had no value".

## Controlled variables
Keep fixed across A/B/C:
- target shot prompt;
- target pose/action;
- camera/composition;
- location/background;
- lighting instruction;
- aspect ratio;
- output resolution;
- Nano Banana Pro settings exposed by the current account;
- character/person source state;
- textual SKU/material preservation wording except the minimal role sentence required for Arm B/C;
- output count per arm;
- seed if the exact current Spaces surface exposes a usable fixed Seed for Nano Banana Pro; otherwise record Seed as UNKNOWN/uncontrolled.

Do not use one arm's output as another arm's input.

## First target shot
If the experiment becomes naturally available during production, use one moderately difficult shot rather than an easy neutral standing pose:
- visible torso, sleeve and trousers;
- enough body articulation to create new folds;
- 3/4 camera view;
- directional but plausible fashion lighting that reveals surface response;
- garment occupies enough pixels for material QC.

The exact shot must be frozen before the comparison.

## Output count
Preferred: 4 outputs per arm if production cost permits. Minimum useful exploratory run: 2 outputs per arm.

Do not judge from only the single best output; record all rejects.

## Predefined QC
Score comparatively, not with fake precision.

### Gating dimensions
1. **Material identity** — does the cloth read as the same distinctive material?
2. **Texture scale** — no invented coarse weave/knit where source reads smooth/fine-scaled.
3. **Sheen magnitude** — neither flattened to matte nor exaggerated to satin/plastic/vinyl.
4. **Highlight behavior** — breadth, softness and roll-off resemble source evidence.
5. **Texture integrity** — no smeared/invented microtexture.
6. **Curved/folded response** — material remains correct where geometry changes.
7. **SKU fidelity** — construction, silhouette, details and color remain correct.
8. **Photographic realism** — no waxy/painterly/artificial surface treatment.
9. **Person/body fidelity** — remains acceptable.
10. **Layout leakage** — Arm B must not reproduce contact-sheet panels/insets in the final photograph.

Aesthetic preference alone cannot compensate for a material or SKU gating failure.

## Failure categories
- COARSE_TEXTURE_REINTERPRETATION
- MATTE_COLLAPSE
- EXCESS_SPECULAR_SATIN
- PLASTIC_OR_VINYL_REINTERPRETATION
- MICROTEXTURE_SMEAR
- WRONG_HIGHLIGHT_ROLLOFF
- COLOR_SHIFT
- SKU_DRIFT
- BODY_OR_IDENTITY_DRIFT
- COMPOSITE_LAYOUT_LEAKAGE
- GENERIC_AI_SURFACE

## Interpretation
- **B > A and B ≈ C:** single-file evidence packaging is promising for the user's one-reference constraint.
- **C > B > A:** extra material evidence helps, but composite packing loses some control; refine plate composition/role wording before accepting one-reference deployment.
- **C >> B ≈ A:** one-file packing likely fails to expose material evidence effectively on this stack; the one-reference constraint may impose a real fidelity ceiling.
- **A ≈ B ≈ C with shared material failure:** added evidence as configured is not solving the problem; investigate anchor construction/lighting or model limitation rather than prompt verbosity.
- **A already strong:** do not add complexity without measurable gain.

## Phase 2 validation
Only if Arm B is retained from a production-embedded comparison, validate the exact same accepted single reference across at least three different shot contours when those contours are needed anyway:
1. static/full or 3/4 fashion shot;
2. dynamic movement with substantial new folds;
3. closer material-salient crop and/or materially different lighting.

Every shot branches directly from the same reference. No sequential chain.

## Result
PENDING.

## Decision
DEFER standalone execution. Continue WINDSTOPPER learning through real production. Promote no packaging recipe from this plan until actual results exist.
