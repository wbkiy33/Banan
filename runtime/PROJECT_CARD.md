# PROJECT_CARD — CURRENT STATE

**Updated:** 2026-08-29  
**Status:** rebuild runtime; compact current-state owner

## Scope
- Magnific Spaces;
- Nano Banana Pro through Spaces Image Generator;
- apparel high-fidelity;
- priorities: garment/SKU truth, person identity/body truth, photographic continuity.

Git is durable source of truth; chat is working surface.

## Foundational execution doctrine
Keep four levels separate:
1. Project Instructions — behavior/routing/authority/persistence.
2. Repository ontology/evidence — durable detailed knowledge.
3. Reusable scheme contract — authorities/invariants/boundaries/conflicts.
4. Runtime prompt — task-specific minimum sufficient specification.

More text is not automatically more control; shorter is not automatically better. Visual References are first-class information channels. Preserve stable truth; regenerate derived folds/shadows/perspective/occlusion/background projection unless specifically fixed by the task.

Basis: `DEC-20260827-011`.

## Semantic authority vs physical representation
A semantic authority does not automatically imply one node/reference/text block.

Use the split gate from `DEC-20260827-014`: split only for a real authority/conflict, information-scale/medium, lifecycle/reuse/optionality, platform or measured-control reason. Same owner + authority + lifecycle + consumer -> merge by default.

A composite authority also does **not** imply that every downstream task must consume every physical component. Under `DEC-20260827-016`, select authority components by the actual value/QC target of the current artifact.

## Current architecture
SCHEME-002 v0.2 remains the active working semantic model:
- persistent truth: PRODUCT / CHARACTER / ENVIRONMENT / SERIES STYLE;
- shot state: POSE-ACTION / CAMERA-COMPOSITION / LIGHTING;
- execution: TASK + PRESERVATION/ALLOWED CHANGE + SUCCESS CRITERIA.

Current controlling decisions:
- `DEC-20260827-012` — semantic control architecture;
- `DEC-20260827-013` — CHARACTER = FACE + BODY + IDENTITY;
- `DEC-20260827-014` — minimum-sufficient physical splitting, one `PRODUCT_SPEC`, conditional role maps, language neutrality;
- `DEC-20260827-015` — CHARACTER/PRODUCT triptych packaging and accepted current `FASHION_PRODUCT`;
- `DEC-20260827-016` — derived `DRESSED_BODY_FIT`, task-value authority selection and one-pass outfit assembly default.

Active contracts:
- `06_PATTERNS/active/FASHION_CONTROL_ARCHITECTURE_V0_2.md`;
- `06_PATTERNS/active/PERSISTENT_AUTHORITY_ARTIFACT_PREPARATION.md`;
- `06_PATTERNS/active/FASHION_PRODUCT_TRIPTYCH_PREPARATION.md`;
- `06_PATTERNS/active/FASHION_DRESSED_BODY_FIT_PREPARATION.md`.

Current subject/environment integration research:
- `03_RESEARCH/SUBJECT_ENVIRONMENT_INTEGRATION_20260829.md`.

## Current artifact packaging rule
For current Banan fashion preparation:
- CHARACTER visual artifacts are triptychs;
- PRODUCT visual artifacts are triptychs;
- prefer consistent view order/directional logic across triptychs when useful;
- exact views may differ when information coverage requires it;
- PRODUCT may use one or more triptych artifacts, but additional artifacts require split-gate justification.

Triptych packaging is an accepted project requirement, not a universal claim about Nano Banana Pro optimality.

No ENVIRONMENT triptych is required. Subject-to-environment integration must not inherit CHARACTER/PRODUCT packaging merely by analogy.

## CHARACTER — accepted
One semantic CHARACTER authority:

`CHARACTER_FACE_ANCHOR + CHARACTER_BODY_ANCHOR + CHARACTER_IDENTITY`

Visual artifacts:
1. FACE portrait triptych — FRONT / 3/4 / PROFILE;
2. BODY full-body triptych — FRONT / 3/4 / SIDE.

`CHARACTER_IDENTITY` binds both as the same person and resolves authority conflicts. Rear/back truth remains underconstrained. Group membership is organizational; no semantic fusion is assumed.

`@FASHION_CHARACTER`: **ACCEPTED for downstream work**.

Important runtime boundary: CHARACTER completeness does not force FACE + BODY + IDENTITY into every task. BODY-only preparation tasks use BODY authority when face identity is not a gating value.

NEW CHARACTER creation remains deferred backlog and must converge to the same interface.

## PRODUCT — accepted for current trousers
Current compiler:

`ALL RELEVANT PRODUCT VISUAL EVIDENCE + PRODUCT_SPEC -> PRODUCT_BUILD -> FASHION_PRODUCT`

### PRODUCT_SPEC
One PRODUCT text source answering **what exact SKU this is**. It may include product identity/category plus verified construction, proportions/silhouette/fit, material, absence facts and targeted disambiguation.

It does not own output packaging. Do not default to separate `PRODUCT_TARGET + PRODUCT_CLARIFICATIONS`.

### PRODUCT_BUILD
Execution text answering **what standardized PRODUCT artifact to produce now**. It owns triptych layout/views, white studio packaging, framing/scale consistency and packaging exclusions; it must not redefine SKU truth.

Canonical reusable contract:
- `06_PATTERNS/active/FASHION_PRODUCT_TRIPTYCH_PREPARATION.md`.

### Current FASHION_PRODUCT
Current trousers use exactly one accepted triptych:

`FASHION_PRODUCT = FRONT + 3/4 + SIDE`

This `FASHION_PRODUCT` is **ACCEPTED for downstream work**.

One semantic PRODUCT authority may be physically represented by a variable number of relevant references/artifacts when information coverage requires it. Physical multiplicity does not create `PRODUCT_1`, `PRODUCT_2`, etc. semantic authorities by default.

For same-PRODUCT source images, joint unlabeled visual evidence remains the default-simple path; add per-image roles only for real ambiguity/conflict or measured benefit.

`EXP-20260827-010` is optional/deferred evidence work, not a prerequisite for current acceptance.

## DRESSED BODY / FIT — accepted current production contour
Canonical reusable contract:
- `06_PATTERNS/active/FASHION_DRESSED_BODY_FIT_PREPARATION.md`.

`DRESSED_BODY_FIT` is a **derived preparation artifact**, not a new persistent authority and not final CHARACTER identity.

Current compiler:

`CHARACTER_BODY_ANCHOR + FASHION_PRODUCT + REQUIRED SUPPORTING OUTFIT REFERENCES -> ONE DRESSED_BODY_FIT GENERATION`

Current value/QC target:
- exact current trousers/SKU;
- correct trousers fit/volume/drape on the accepted body;
- accepted body morphology/proportions;
- correct supporting top/footwear;
- coherent FRONT / 3/4 / SIDE full-body preparation result.

Default exclusions:
- no `CHARACTER_FACE_ANCHOR`;
- no `CHARACTER_IDENTITY`;
- no ENVIRONMENT;
- no SERIES STYLE;
- no final-shot complexity.

Face resemblance is not a gating QC dimension here. Face truth already has its own accepted authority and is reintroduced when a later final photograph requires it.

### One-pass assembly
Assemble the required outfit components in the same generation whenever practical instead of sequentially regenerating the body to add items one by one.

This is an accepted current workflow requirement to minimize repeated reconstruction and operator actions. Sequential degradation has been observed in production (`OBS-20260827-016`) but is not promoted as a universal model law without sufficient evidence.

Supporting garments/footwear may enter as direct references. Do not create full preparation pipelines for them until concrete fidelity/reuse/control needs justify the extra representation.

### Current runtime status
The first minimum-sufficient runtime baseline for `BODY + FASHION_PRODUCT + TOP_REF + FOOTWEAR_REF -> DRESSED_BODY_FIT` is **ACCEPTED FOR CURRENT PRODUCTION TESTING** and stored in `cases/FASHION_CASE_001/CASE.md`.

This is acceptance of the contour/runtime baseline, not acceptance of a generated `DRESSED_BODY_FIT` artifact and not evidence that the prompt is optimal.

## ENVIRONMENT / SPACE CONTROL — accepted current baseline
Current case treats ENVIRONMENT/SPACE CONTROL as the accepted working production baseline upstream of subject integration.

Model:
- one continuous generative world;
- accepted/source view is visual truth for already established visible space;
- operator describes the desired new view in natural language;
- stable space control interprets the request as virtual-camera work inside the same world;
- established world is preserved;
- previously unseen space may be plausibly completed only as required by the requested view;
- output target is a photographically and spatially coherent photorealistic view, not factual reconstruction of unknown real-world geometry.

Current subject integration starts from an already selected environment `TARGET_VIEW`. Do not reopen ENVIRONMENT control without a concrete integration failure.

## SUBJECT / CHARACTER INTEGRATION INTO ENVIRONMENT — active research frontier
Current objective: place the prepared dressed subject into the selected `TARGET_VIEW` as a physically present person with correct scale, depth, perspective, contact, occlusion, lighting and shadows while preserving CHARACTER + PRODUCT truth.

Current domain model for a fixed `TARGET_VIEW` identifies three independent subject information groups:
1. physical subject scale/stature;
2. pose/action/orientation;
3. world placement/support location.

The selected `TARGET_VIEW` supplies the camera/projection and scene context. Therefore projected image size, perspective, contact, occlusion and scene-consistent relighting/shadows are expected derived consequences rather than default independent manual controls.

A full-body triptych establishes morphology/proportions but does not metrically prove absolute height. Exact stature, if required, is missing semantic information unless separately verified; it can be attached to existing CHARACTER/body truth without a new visual layer.

Current downstream hypothesis:
- preserve persistent CHARACTER unchanged;
- use accepted `DRESSED_BODY_FIT` as the candidate primary full-body embodiment reference for final scene insertion;
- add `CHARACTER_FACE_ANCHOR` when exact face identity is gating;
- add `FASHION_PRODUCT`/selected PRODUCT evidence only when separate SKU reinforcement is needed;
- do not automatically duplicate `CHARACTER_BODY_ANCHOR` into final synthesis when accepted `DRESSED_BODY_FIT` already carries the required body truth.

Candidate minimum physical contour:

`TARGET_VIEW + DRESSED_BODY_FIT + CHARACTER_FACE_ANCHOR (+ PRODUCT evidence only when needed) + one narrow placement/pose instruction -> FINAL_PHOTO`

This is an `INFERENCE/HYPOTHESIS`, not yet an accepted reusable integration contract.

`REPLACE EXISTING PERSON` remains a separate hypothesis. It may provide a useful geometry scaffold but may also import conflicting morphology, silhouette, clothing and pose cues. Test it only if direct placement reveals a concrete geometry/grounding problem or a suitable source person already closely matches the intended footprint.

Current research owner:
- `03_RESEARCH/SUBJECT_ENVIRONMENT_INTEGRATION_20260829.md`.

Do not yet instantiate permanent `SUBJECT_CONTRACT` / `SUBJECT_CONTROL` or SCALE/CONTACT/OCCLUSION nodes. The contract/control split has a legitimate lifecycle rationale, but it should be instantiated only after the direct-placement contour is tested/accepted.

## Prompt language
No English-by-default rule exists. Use the language that communicates the task most precisely. Keep language fixed when it is not the experimental variable. Accepted historical prompts may remain in their tested language without creating a language rule.

## Current checkpoint
Accepted preparation/system inputs:
- CHARACTER FACE truth;
- CHARACTER BODY truth;
- current trousers PRODUCT truth;
- `DRESSED_BODY_FIT` contour architecture and first-run runtime baseline;
- ENVIRONMENT / SPACE CONTROL working baseline.

Not yet accepted:
- actual generated `DRESSED_BODY_FIT` artifact;
- final subject-to-environment integration contract;
- direct placement as validated production method;
- replace-existing-person as production method.

**Current active work:** SUBJECT / CHARACTER integration into an already selected environment view. Start with the minimum physical subject model and direct placement; add controls only after observed failure.

## Highest-priority remaining unknowns
- actual direct-placement fidelity for physical stature/scale, depth, support/contact and occlusion in the exact Spaces + Nano Banana Pro stack;
- whether an accepted `DRESSED_BODY_FIT + FACE` is sufficient for final body/identity/product fidelity or direct PRODUCT reinforcement is materially beneficial;
- whether explicit verified character height improves world-scale consistency enough to justify including it;
- when replacement of an existing person outperforms direct placement without importing harmful morphology/garment cues;
- exact current Spaces Nano Banana Pro reference budget/settings and model-specific Seed availability;
- direct Image Reference vs image `@mention` propagation;
- stable ordering/serialization of multiple Spaces references;
- actual fidelity of one-pass BODY + FASHION_PRODUCT transfer;
- whether direct supporting top/footwear references are sufficient in the current case;
- SERIES STYLE preparation contract;
- useful final-shot runtime prompt detail;
- matched validation of SCHEME-002;
- conditions/repeatability of sequential degradation.

Unknowns are not blanket blockers unless the current task depends on them.

## Current authority routing
- phase/gate -> `01_ROADMAP/PROGRESS.md`;
- compact state -> this file;
- routing -> `runtime/SOURCE_INDEX.md`;
- mutable case truth -> `cases/FASHION_CASE_001/CASE.md`;
- reusable current candidates -> `06_PATTERNS/active/UNIVERSAL_SCHEME_WORKING_SET.md`.

Historical prompts/TEMP files do not override these owners.

## Project Instructions constraint
Observed ChatGPT Project Instructions limit: **8000 characters**.

Current canonical `runtime/REBUILD_ORCHESTRATOR_INSTRUCTIONS.md` is **6472 UTF-8 bytes** as reported by the GitHub contents API after final compression on 2026-08-27. Therefore its character count is necessarily <=6472 and safely below the observed 8000-character limit with substantial reserve.

Git changes do not automatically update the external ChatGPT Project Instructions field; external synchronization remains a separate user action until P7 final instructions replace the rebuild set.

## Startup
Read only:
1. `01_ROADMAP/PROGRESS.md`
2. `runtime/PROJECT_CARD.md`
3. `runtime/SOURCE_INDEX.md`

Then route only what the task needs.
