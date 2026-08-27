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

The former `MASTER_FASHION_SYNTHESIS_FIVE_ROLE_V0_1_CANDIDATE.md` is historical/full-contract baseline material, not current semantic authority.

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

Acceptance state of the persistent `@FASHION_PRODUCT` asset: **UNKNOWN in repository unless explicitly recorded after QC**.

## Current character
Source mode: **NEW CHARACTER**.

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

Status: **ACCEPTED as current semantic specification**.

### Observed failure relevant to direct multi-view generation
Previous exact-stack attempts showed material instability:
- drift toward 3D/CGI or character-sheet presentation instead of a photographed real human;
- requested views not governed consistently as one rotation system;
- left/right laterality not reliably fixed;
- view distinction or ordering may drift;
- labels/captions were not consistently controlled.

Evidence: `02_EMPIRICAL/OBS-20260827-012_DIRECT_TEXT_MULTIVIEW_CHARACTER_FAILURE.md`.

This evidence remains valid as model-behavior evidence, but it no longer determines the production path for the current case.

### Current CHARACTER production decision — direct canonical triptych
Efficiency is now the current case priority. The separate FRONT-anchor generation/acceptance iteration is removed from the active production workflow.

The immediate target is one canonical photorealistic CHARACTER triptych generated in a single execution:
- exactly three complete full-body views;
- arranged horizontally left-to-right;
- FRONT;
- SUBJECT'S LEFT THREE-QUARTER (~45°);
- SUBJECT'S LEFT TRUE PROFILE (~90°);
- all three depict the exact same unchanged person;
- one consistent subject-relative rotation direction across the sequence;
- plain seamless white/light-neutral studio environment with no meaningful scene content;
- identical neutral preparation clothing;
- realistic photographic human rendering, not CGI/3D/illustration/character-sheet aesthetics;
- no labels, captions, arrows, borders, panel titles or other graphic annotations.

If `@CHARACTER_IDENTITY_ANCHOR` is used as an Image Reference in Spaces, it is authoritative for exact person identity and stable body morphology. The generated triptych must preserve that identity across all three views.

If no accepted visual `@CHARACTER_IDENTITY_ANCHOR` exists for a specific run, the generator must instantiate one person from the accepted `@CHARACTER_BRIEF` and keep that same person internally consistent across all three views; the output itself is then the candidate canonical CHARACTER artifact subject to QC.

The triptych is accepted only if:
1. exactly three figures are present;
2. all three are clearly the same person;
3. views are materially distinct and ordered FRONT -> subject-left 3/4 -> subject-left profile;
4. head, shoulders, torso, pelvis and legs rotate together consistently;
5. body morphology and face identity do not drift between views;
6. photographic realism is maintained;
7. preparation clothing, scale, camera geometry and lighting remain consistent;
8. background is visually empty/seamless and non-authoritative;
9. no text or graphic panelization is introduced.

Acceptance state of persistent `@FASHION_CHARACTER`: **NOT YET ACCEPTED**.

### Current Spaces implementation state
As of 2026-08-27:
- `CHARACTER_BRIEF` Text node exists and contains the accepted brief above;
- `CHARACTER_ANCHOR_BUILD` Text node exists;
- the active case requirement is for `CHARACTER_ANCHOR_BUILD` to request the direct canonical triptych in one generation;
- `CHARACTER_IDENTITY_ANCHOR` may be used as authoritative visual identity input when such an accepted Image Reference is actually present in Spaces;
- otherwise `@CHARACTER_BRIEF` remains the semantic source for person creation;
- the target output is the three-view canonical CHARACTER candidate, not an intermediate single-front asset.

Do not infer that an Image Reference exists unless the user explicitly confirms it or it is visible in current Spaces evidence.

### Next CHARACTER action
Run one direct triptych generation with the strengthened current `CHARACTER_ANCHOR_BUILD` contract. Evaluate only observed failures from that output before changing the prompt again.

## Current work position
The immediate active production task is direct NEW CHARACTER canonical triptych generation and QC.

When later synthesizing series shots, preserve the accepted PRODUCT/CHARACTER/ENVIRONMENT/STYLE authorities and vary only the shot-state dimensions required by the current shot contract.

## Case precedence
For case-specific mutable facts, this file is authoritative over:
- old case wording embedded in system decisions;
- historical prompt candidates;
- old runtime snapshots;
- superseded preparation drafts.

System-level architecture/evidence rules still come from their own canonical owners; this file does not promote general model behavior.

## Unknowns that matter now
- whether the chosen PRODUCT triptych format is superior to alternatives generally;
- ideal CHARACTER reference format/view set generally;
- exact current Spaces reference budget/settings;
- nested resolved Text references vs direct Image Generator mentions;
- whether prepared persistent authorities preserve fidelity adequately in matched exact-stack tests;
- whether SCHEME-002 v0.2 materially improves controllability/fidelity over the previous flat five-role realization;
- whether the strengthened direct-triptych contract can reliably control identity, laterality and photographic realism in the exact current stack.

## Update rule
When the user changes a case-specific requirement, update this file in the same working cycle. Do not create a system DEC unless the change alters durable scope, authority, workflow architecture, reference policy, runtime/QC contract or promotion criteria.
