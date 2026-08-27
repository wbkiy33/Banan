# FASHION_CASE_001 — CURRENT CASE STATE

**Status:** ACTIVE  
**Updated:** 2026-08-27  
**Role:** sole owner of mutable case-specific production truth for the current fashion task.

## Objective
Build a repeatable Magnific Spaces + Nano Banana Pro fashion workflow that can synthesize professional fashion photographs while preserving exact product/SKU truth, character identity/body truth, physical environment truth and series-level photographic continuity, with independently controllable pose/action, camera/composition and lighting per shot.

Current priority: apparel/SKU fidelity. Other qualities do not compensate for product redesign.

## Current architecture candidate
Use **SCHEME-002 v0.2** for production reasoning.

Persistent truth authorities:
- `@FASHION_PRODUCT` — product/SKU authority;
- `@FASHION_CHARACTER` — person identity/body authority;
- `@FASHION_ENVIRONMENT` — physical location/spatial authority;
- `@FASHION_STYLE` — stable series-level photographic language.

Per-shot controls:
- POSE / ACTION;
- CAMERA / COMPOSITION;
- LIGHTING.

Execution contract:
- TASK + PRESERVATION / ALLOWED CHANGE + SUCCESS CRITERIA.

Important: these are semantic control dimensions, not a requirement for separate physical references/nodes. Use only the references/mentions/text actually needed for the current task.

Active scheme material:
- `06_PATTERNS/active/FASHION_CONTROL_ARCHITECTURE_V0_2.md`
- `06_PATTERNS/active/UNIVERSAL_SCHEME_WORKING_SET.md`
- `06_PATTERNS/active/PERSISTENT_AUTHORITY_ARTIFACT_PREPARATION.md`

SCHEME-002 v0.2 is a WORKING CANDIDATE, not an `OPERATIONAL_RULE`.

## Current product
Product: the supplied black very-wide sports trousers.

Critical case truth:
- extreme very-wide leg volume; do not collapse to ordinary joggers;
- elastic multi-channel waistband;
- exactly two side-entry/slightly angled pockets;
- no back pockets;
- no drawstring/cord, eyelets, grommets or tips;
- separate plain lower cuff/band;
- main leg is much wider than the cuff and normally hangs/blouses over it;
- do not reinterpret the bottom as a stereotypical gathered elastic jogger casing;
- small side tag is lower-priority detail.

Current prepared-product target:
- one product-only horizontal triptych;
- front / true 90-degree side / rear;
- white neutral background;
- realistic 3D garment volume on an invisible form;
- no visible person, mannequin, shoes, other clothing or environment;
- identical SKU across all views.

Active build provenance:
- `04_EXPERIMENTS/FASHION_PRODUCT_TROUSERS_CASE_001_TEMP_BUILD.md`
- `02_EMPIRICAL/OBS-20260826-011_TROUSERS_CONSTRUCTION_CORRECTION.md`

Acceptance state of persistent `@FASHION_PRODUCT`: **UNKNOWN unless explicitly recorded after QC**.

### Immediate PRODUCT task
The next active work item is to define the **minimum necessary PRODUCT / clothing block** for downstream synthesis, using the same minimum-sufficient / result-first discipline where applicable.

Do not expand PRODUCT architecture before this task is resolved.

## Current character

### Current CHARACTER package — ACCEPTED for downstream workflow testing
For the current workflow stage, **CHARACTER is one semantic entity represented by exactly three blocks**:

1. `CHARACTER_FACE_ANCHOR` — Image
   - portrait triptych: FRONT / 3/4 / PROFILE;
   - authoritative for exact face, head, skin, hair and hairline identity.

2. `CHARACTER_BODY_ANCHOR` — Image
   - full-body triptych: FRONT / 3/4 / SIDE;
   - authoritative for exact body morphology, relative proportions and stable physical build;
   - any face information visible here is subordinate to `CHARACTER_FACE_ANCHOR` if a conflict appears.

3. `CHARACTER_IDENTITY` — Text
   - semantic binding / authority contract for the two visual artifacts;
   - states that both artifacts depict one and the same person;
   - resolves face-vs-body authority;
   - declares preparation packaging non-authoritative for downstream scene generation.

Canonical abstraction:

`CHARACTER = CHARACTER_FACE_ANCHOR + CHARACTER_BODY_ANCHOR + CHARACTER_IDENTITY`

These are three complementary information channels of **one CHARACTER authority**, not three separate persistent authorities.

The previous case name `CHARACTER_IDENTITY_ANCHOR` for the body-scale artifact is superseded by `CHARACTER_BODY_ANCHOR`.

### Accepted CHARACTER_IDENTITY text
```text
@CHARACTER_FACE_ANCHOR defines the exact face, head, skin and hair identity.
@CHARACTER_BODY_ANCHOR defines the exact body morphology, proportions and physical build.

They are the same person. Use both together and preserve this exact person in the requested result.

If they conflict, follow @CHARACTER_FACE_ANCHOR for face, head, skin and hair, and @CHARACTER_BODY_ANCHOR for body morphology, proportions and build.

Their triptych layout, white studio background, neutral preparation pose and preparation clothing are reference packaging only and must not be reproduced unless explicitly requested.
```

This text is not a third visual description of the person. Its job is semantic binding/disambiguation. Visual identity truth remains in the two image artifacts.

### Runtime use
When the full character is needed, treat the three blocks as one CHARACTER package. The two image artifacts should remain first-class image/reference inputs when fidelity matters; `CHARACTER_IDENTITY` supplies semantic context. Do not assume that merely placing nodes inside a Magnific Group fuses them into one model input.

Current technical boundary:
- Magnific Group is useful as a semantic/container organization layer;
- Group membership does not itself create data dependencies between child nodes;
- exact behavior of one Group Image output when multiple independent image children exist remains `UNKNOWN` until exact-stack verification;
- therefore direct availability of both canonical image artifacts remains the safe fidelity-critical path.

Research:
- `03_RESEARCH/COMPOSITE_CHARACTER_IDENTITY_PACKAGE_20260827.md`
- `03_RESEARCH/MAGNIFIC_SPACES_GROUP_SEMANTICS_20260827.md`
- `03_RESEARCH/NANO_BANANA_PRO_MULTIMODAL_REFERENCE_MECHANICS_20260827.md`

### Current runtime-prompting hypothesis
For narrow artifact-preparation tasks, current test direction is **result-first prompting**:

`ALL INPUT IMAGES -> ONE NARROW TASK -> FIXED OUTPUT CONTRACT`

The generator prompt should not name or explain individual references when the task can be expressed unambiguously over the complete set of input images. It should primarily define the required final artifact, fixed output geometry/order/background/framing and only the minimum preservation constraints needed to obtain it.

This is supported by the current user-run CHARACTER preparation results but remains a working exact-stack hypothesis, not a promoted universal rule.

Evidence:
- `02_EMPIRICAL/OBS-20260827-014_RESULT_FIRST_CHARACTER_PREPARATION.md`

### Current artifact acceptance
- `CHARACTER_FACE_ANCHOR` — accepted as usable/current; result was good enough to proceed but may be revisited if downstream identity QC exposes a material problem.
- `CHARACTER_BODY_ANCHOR` — accepted as a good current result.
- `CHARACTER_IDENTITY` — accepted current semantic binding block.

Acceptance state of persistent `@FASHION_CHARACTER`: **ACCEPTED for downstream workflow testing as the three-block CHARACTER package**.

### Deferred CHARACTER backlog — not active now
Implement the **NEW CHARACTER** entry path later.

Required future outcome:
- start from a new-character specification/brief;
- establish one exact visual person;
- converge into the same canonical three-block package:
  `CHARACTER_FACE_ANCHOR + CHARACTER_BODY_ANCHOR + CHARACTER_IDENTITY`;
- preserve the current accepted downstream CHARACTER interface rather than creating a second production definition.

Do not work on this backlog item during the current PRODUCT task.

### Known CHARACTER limitations / experiment-required items
- rear/back identity and morphology are underconstrained by the current FRONT / 3/4 / SIDE-PROFILE coverage;
- whether all three CHARACTER blocks should be physically supplied in every downstream task is task-dependent and experiment-required;
- whether Group-level Image output preserves both internal image artifacts as multiple references is `UNKNOWN`;
- whether this three-block package materially improves difficult downstream character continuity remains to be validated across representative shots.

## Current work position
**CHARACTER preparation is closed for the current stage.**

Current active task: design the **minimum necessary PRODUCT / clothing block**.

Do not reopen CHARACTER unless downstream QC reveals a concrete failure or the deferred NEW CHARACTER backlog is explicitly resumed.

## Case precedence
For case-specific mutable facts, this file is authoritative over historical decisions, historical prompts, deprecated runtime snapshots and superseded preparation drafts.

## Unknowns that matter now
- minimum sufficient PRODUCT representation and authority text for current apparel synthesis;
- exact current Spaces reference budget/settings;
- nested/resolved Text references vs direct Image Generator mentions;
- whether prepared persistent authorities preserve fidelity adequately in matched exact-stack tests;
- whether SCHEME-002 v0.2 materially improves controllability/fidelity over the previous realization.

## Update rule
When the user changes a case-specific requirement, update this file in the same working cycle. Do not create a system DEC unless the change alters durable project scope, authority/evidence model, reusable workflow architecture, reference policy, runtime/QC contract or promotion criteria.
