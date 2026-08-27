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

## Current character

### Accepted `@CHARACTER_BRIEF`
```text
SEX / AGE
Male, apparent age 20–25.

BODY
Athletic, moderately muscular build with shoulders broader than the waist and hips. Developed arms.

FACE / HEAD
Angular oval face with a medium-height forehead. Thick, dark, mostly straight eyebrows. Medium-sized, slightly deep-set almond-shaped brown eyes. Straight, medium-width nose with a defined bridge. Medium-full lips, with a fuller lower lip. Defined jawline and a compact, squared chin. Ears lie close to the head.

SKIN
Light-to-medium warm beige skin tone.

HAIR
Dark brown hair, short at the sides and back with a longer side-swept top. Dense, straight texture and an even hairline.

FACIAL HAIR
None.

DISTINCTIVE IDENTITY FEATURES
Strong straight eyebrows and a sharply defined jaw with a compact squared chin.
```

Status: **ACCEPTED semantic specification**.

### Canonical CHARACTER physical representation — ACCEPTED current pair
The person is represented by exactly two complementary canonical visual artifacts:

1. `CHARACTER_FACE_ANCHOR`
   - portrait/head triptych: FRONT / 3/4 / PROFILE;
   - authoritative for exact face/head identity, skin identity, hair identity and hairline.

2. `CHARACTER_BODY_ANCHOR`
   - full-body studio triptych: FRONT / 3/4 / SIDE;
   - authoritative for exact body morphology, relative proportions and stable physical build;
   - its visible face is subordinate to `CHARACTER_FACE_ANCHOR` if any conflict appears.

Together these two artifacts form the visual basis of semantic `@FASHION_CHARACTER` and describe one and the same exact person.

The previous case name `CHARACTER_IDENTITY_ANCHOR` for the body-scale artifact is superseded by `CHARACTER_BODY_ANCHOR` because identity is carried by the canonical pair, not by the body artifact alone.

### Current runtime-prompting hypothesis
For narrow artifact-preparation tasks, current test direction is **result-first prompting**:

`ALL INPUT IMAGES -> ONE NARROW TASK -> FIXED OUTPUT CONTRACT`

The generator prompt should not name or explain individual references when the task can be expressed unambiguously over the complete set of input images. The runtime prompt should primarily define the required final artifact, fixed geometry/order/background/framing and only the minimum preservation constraints needed to obtain it.

This is a current exact-stack working hypothesis based on user-observed improvement with short, precise tasks. It is **not yet a promoted universal rule**. Control by output QC and change one factor at a time when a concrete failure appears.

### Canonical downstream CHARACTER authority block
Use this compact block whenever the current task must use this person:

```text
@CHARACTER_FACE_ANCHOR defines the exact face, head, skin and hair identity.
@CHARACTER_BODY_ANCHOR defines the exact body morphology, proportions and physical build.

They are the same person. Use both together and preserve this exact person in the requested result.

If they conflict, follow @CHARACTER_FACE_ANCHOR for face/head/skin/hair and @CHARACTER_BODY_ANCHOR for body morphology/proportions/build.

Their triptych layout, white studio background, neutral preparation pose and preparation clothing are reference packaging only and must not be reproduced unless the current task explicitly requests them.
```

This block supplies only persistent CHARACTER truth. The current task remains authoritative for pose/action, clothing, environment, camera/composition and lighting unless another explicit authority controls one of those dimensions.

### Authority/conflict policy
When both artifacts exist:
- FACE / HEAD / SKIN / HAIR conflict -> `CHARACTER_FACE_ANCHOR` wins;
- BODY MORPHOLOGY / PROPORTIONS / PHYSICAL BUILD conflict -> `CHARACTER_BODY_ANCHOR` wins;
- clothing, triptych layout, studio background, camera and lighting visible in either preparation artifact are incidental and non-authoritative for downstream scene generation;
- all triptych panels jointly describe one unchanged person; do not treat panels as separate identities and do not choose one panel as the whole identity.

### Output-format isolation for downstream series
Triptych/grid layout is only preparation packaging. Normal series output is one unified photograph unless the current shot explicitly requests otherwise. Do not inherit triptych borders, panel structure, captions, view order or neutral studio scene into final fashion photographs.

### TRAIT-LOCK
Textual TRAIT-LOCK is optional support, not the primary identity source.

Freeze any trait wording only after the corresponding visual artifact passes QC. Do not invent fields merely to complete a template. Stable wording is a case-level tactic until exact-stack evidence shows broader benefit.

### Prompt baseline evidence
Observed exact-stack failures of direct text-only full-body multi-view creation remain recorded in:
- `02_EMPIRICAL/OBS-20260827-012_DIRECT_TEXT_MULTIVIEW_CHARACTER_FAILURE.md`.

A later assistant-authored strengthened direct-triptych prompt performed worse than the previous user baseline and is discarded:
- `02_EMPIRICAL/OBS-20260827-013_DIRECT_TRIPTYCH_PROMPT_REGRESSION.md`.

Therefore prompt changes must be driven by one observed failure at a time. More wording is not automatically more control.

### Current Spaces implementation state
Known current nodes/artifacts:
- `CHARACTER_BRIEF` — accepted semantic brief;
- `CHARACTER_FACE_BUILD` — build text for `CHARACTER_FACE_ANCHOR`;
- `CHARACTER_FACE_ANCHOR` — accepted portrait/head triptych artifact;
- `CHARACTER_BODY_BUILD` — build text for `CHARACTER_BODY_ANCHOR`;
- `CHARACTER_BODY_ANCHOR` — accepted full-body triptych artifact.

Both canonical CHARACTER artifacts are accepted as good current results. They may be revisited later if downstream QC exposes a material identity/body problem.

Acceptance state of persistent `@FASHION_CHARACTER`: **ACCEPTED for downstream workflow testing** as the pair `CHARACTER_FACE_ANCHOR + CHARACTER_BODY_ANCHOR`.

## Current work position
CHARACTER preparation is complete for the current workflow stage. Subsequent tasks requiring this person should use the canonical downstream CHARACTER authority block plus the current task-specific instructions.

## Case precedence
For case-specific mutable facts, this file is authoritative over historical decisions, historical prompts, deprecated runtime snapshots and superseded preparation drafts.

## Unknowns that matter now
- whether the two-artifact CHARACTER representation materially improves downstream identity/body continuity;
- ideal CHARACTER view counts generally;
- exact current Spaces reference budget/settings;
- nested resolved Text references vs direct Image Generator mentions;
- whether prepared persistent authorities preserve fidelity adequately in matched exact-stack tests;
- whether SCHEME-002 v0.2 materially improves controllability/fidelity over the previous realization.

## Update rule
When the user changes a case-specific requirement, update this file in the same working cycle. Do not create a system DEC unless the change alters durable project scope, authority/evidence model, reusable workflow architecture, reference policy, runtime/QC contract or promotion criteria.
