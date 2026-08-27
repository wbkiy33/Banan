# EXP-20260827-008 — Fashion control-dimension split

**Status:** PLAN; no result yet  
**Exact surface/model:** Magnific Spaces / Nano Banana Pro via Spaces Image Generator

## Question
Does separating persistent truth from shot-state controls improve controllability and fidelity versus the prior flat five-role realization, without increasing physical reference count unnecessarily?

## Hypothesis
SCHEME-002 v0.2 (4 persistent + 3 shot + execution contract) will reduce semantic interference and make pose/camera/lighting changes more controllable while preserving PRODUCT/CHARACTER/ENVIRONMENT truth at least as well as the prior five-role realization.

## Fixed inputs
Use the same accepted source truth for both variants:
- same PRODUCT authority;
- same CHARACTER authority;
- same ENVIRONMENT authority;
- same STYLE authority;
- same target shot intent;
- same model/surface/settings;
- same physical inputs wherever possible.

**CHARACTER realization for any future run must use the then-current canonical CHARACTER package, not reconstruct the obsolete single-triptych design from old decisions. As of 2026-08-27 this is `CHARACTER_FACE_ANCHOR + CHARACTER_BODY_ANCHOR + CHARACTER_IDENTITY` under `DEC-20260827-013`.**

PRODUCT realization must likewise use the current accepted PRODUCT representation at run time; it is presently unresolved and must not be assumed from historical triptych candidates.

## Independent variable
Semantic/runtime control contract:

### Variant A — prior flat five-role realization
- PRODUCT
- CHARACTER
- ENVIRONMENT including lighting
- STYLE including camera
- POSE

Variant A is a historical comparison contract only; do not revive its old physical preparation assumptions.

### Variant B — SCHEME-002 v0.2 split
Persistent:
- PRODUCT
- CHARACTER
- ENVIRONMENT
- SERIES STYLE

Shot state:
- POSE/ACTION
- CAMERA/COMPOSITION
- LIGHTING

Execution:
- TASK + PRESERVATION / ALLOWED CHANGE.

Do not add references to Variant B merely to mirror semantic dimensions. Physical input count is controlled unless a separate follow-up experiment tests reference realization.

## Controlled variables
- source truth/accepted authorities;
- current task/shot;
- model and exposed settings;
- output dimensions/aspect ratio;
- prompt language where not required by the architecture difference;
- generation count;
- reference order unless independently tested elsewhere.

## Output count / seed
Prefer at least 3 outputs per variant if cost allows. Use the same seed when Spaces exposes a usable seed control; otherwise record seed unavailability and treat stochasticity as a confounder.

## Predefined QC criteria
Score/record failures separately for:
1. PRODUCT/SKU fidelity — gating priority;
2. CHARACTER identity/body fidelity;
3. requested POSE/ACTION;
4. requested CAMERA/COMPOSITION;
5. ENVIRONMENT identity/spatial fidelity;
6. LIGHTING accuracy/continuity;
7. SERIES STYLE continuity;
8. photographic coherence/realism.

Also record whether changing one requested shot dimension caused unintended drift in another layer.

## Failure categories
- product redesign/detail loss;
- body/face identity drift;
- pose miss;
- camera/framing miss;
- environment substitution/distortion;
- lighting contamination;
- style drift;
- cross-layer leakage from incidental reference content;
- general synthetic/plastic degradation.

## Confounders
- model stochasticity;
- unresolved Spaces reference-order/binding semantics;
- unequal reference quality;
- different prompt verbosity rather than architecture;
- physical reference count differences;
- settings changes between runs.

## Results
NOT RUN.

## Interpretation
Do not infer superiority before results. A single attractive winner is insufficient.

## Decision
Pending matched test. Retain SCHEME-002 v0.2 as active working architecture candidate until evidence supports promotion, revision or rejection.