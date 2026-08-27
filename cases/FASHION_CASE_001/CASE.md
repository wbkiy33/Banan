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

### Canonical CHARACTER physical representation — current case candidate
Use exactly two complementary visual artifacts when both are available:

1. `CHARACTER_FACE_ANCHOR`
   - portrait/head triptych: FRONT / 3/4 / PROFILE;
   - authoritative for exact face/head identity, skin identity, hair identity and hairline.

2. `CHARACTER_IDENTITY_ANCHOR`
   - full-body studio triptych: FRONT / 3/4 / SIDE;
   - authoritative for body morphology, relative proportions and neutral posture;
   - its visible face is subordinate to `CHARACTER_FACE_ANCHOR` once the face artifact is accepted.

Together these two artifacts form the current visual basis of semantic `@FASHION_CHARACTER`.

These names are actual case artifact names. Do not introduce a separate entity named `FULL-BODY TRIPTYCH`; that phrase may only describe the content of `CHARACTER_IDENTITY_ANCHOR`.

### Two entry routes

#### ROUTE A — current/backfill route: existing body-scale identity artifact
Use when a usable `CHARACTER_IDENTITY_ANCHOR` already exists.

`CHARACTER_IDENTITY_ANCHOR -> CHARACTER_FACE_BUILD -> CHARACTER_FACE_ANCHOR`

Purpose: extract/normalize a high-resolution face/head authority from the exact person already established in the existing body-scale artifact.

Do **not** regenerate `CHARACTER_IDENTITY_ANCHOR` merely because `CHARACTER_FACE_ANCHOR` was added. Rebuild the body artifact only if QC shows a concrete face/identity/body failure that the added face authority is intended to correct.

#### ROUTE B — NEW CHARACTER from semantic brief
Preferred candidate order for a new person when no accepted visual identity exists:

`@CHARACTER_BRIEF -> CHARACTER_FACE_BUILD -> CHARACTER_FACE_ANCHOR -> CHARACTER_ANCHOR_BUILD -> CHARACTER_IDENTITY_ANCHOR`

Rationale at case level: establish high-resolution face/head identity before asking for the same person at full-body scale, where facial evidence is smaller and easier to drift.

This ordering is a working case candidate, not yet a promoted universal rule.

### Authority/conflict policy
When both artifacts exist:
- FACE / HEAD / SKIN / HAIR conflict -> `CHARACTER_FACE_ANCHOR` wins;
- BODY MORPHOLOGY / PROPORTIONS / NEUTRAL POSTURE conflict -> `CHARACTER_IDENTITY_ANCHOR` wins;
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
- `CHARACTER_ANCHOR_BUILD` — build text for `CHARACTER_IDENTITY_ANCHOR`;
- `CHARACTER_IDENTITY_ANCHOR` — body-scale/full-body-triptych artifact path already being developed.

Next added pair for the unified system:
- `CHARACTER_FACE_BUILD` — Text build node;
- `CHARACTER_FACE_ANCHOR` — portrait/head triptych image artifact.

Do not infer acceptance merely from node existence.

### Immediate next action
For the current already-developed person, use ROUTE A:

`current CHARACTER_IDENTITY_ANCHOR -> CHARACTER_FACE_BUILD -> CHARACTER_FACE_ANCHOR`

Run one portrait-triptych generation, QC it against the exact person in `CHARACTER_IDENTITY_ANCHOR`, and change only one prompt factor if a concrete failure is observed.

Acceptance state of persistent `@FASHION_CHARACTER`: **NOT YET ACCEPTED** until the required visual artifacts pass QC.

## Current work position
Immediate active task: create and QC `CHARACTER_FACE_ANCHOR` from the current `CHARACTER_IDENTITY_ANCHOR`, then use the accepted two-artifact CHARACTER representation for downstream work.

## Case precedence
For case-specific mutable facts, this file is authoritative over historical decisions, historical prompts, deprecated runtime snapshots and superseded preparation drafts.

## Unknowns that matter now
- whether ROUTE B portrait-first materially improves full-body identity consistency in the exact stack;
- whether the two-artifact CHARACTER representation materially improves downstream identity/body continuity;
- ideal CHARACTER view counts generally;
- exact current Spaces reference budget/settings;
- nested resolved Text references vs direct Image Generator mentions;
- whether prepared persistent authorities preserve fidelity adequately in matched exact-stack tests;
- whether SCHEME-002 v0.2 materially improves controllability/fidelity over the previous realization.

## Update rule
When the user changes a case-specific requirement, update this file in the same working cycle. Do not create a system DEC unless the change alters durable project scope, authority/evidence model, reusable workflow architecture, reference policy, runtime/QC contract or promotion criteria.