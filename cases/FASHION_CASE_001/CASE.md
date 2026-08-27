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

Current immediate target: obtain one accepted **photorealistic full-body studio triptych** of one exact person matching the accepted semantic brief.

Immediate required coverage:
- FRONT;
- THREE-QUARTER (3/4);
- SIDE.

This immediate artifact is the current working body-scale CHARACTER candidate. The longer-horizon next-stage candidate is to represent CHARACTER through **two complementary artifacts**: a portrait/face triptych plus a full-body triptych.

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

The brief defines acceptable stable semantics but not yet an accepted persistent visual `@FASHION_CHARACTER` asset.

### Observed direct text-only multi-view difficulty
Current exact-stack attempts previously showed material instability:
- drift toward 3D/CGI or character-sheet presentation instead of a photographed real human;
- requested views not governed consistently as one rotation system;
- left/right laterality not reliably fixed;
- view distinction or ordering may drift;
- labels/captions were not consistently controlled.

Evidence: `02_EMPIRICAL/OBS-20260827-012_DIRECT_TEXT_MULTIVIEW_CHARACTER_FAILURE.md`.

However, for this case the anchor-first workaround is **not the current chosen production path** because it adds an extra iteration cost. Current case direction is to continue with a direct studio full-body triptych workflow and strengthen identity control through better CHARACTER artifact design rather than through a separate mandatory single-front pre-stage.

### Current prompt baseline decision
A later assistant-authored strengthened prompt variant for the direct triptych was reported by the user to give a worse result than the previous baseline. Therefore:
- the assistant-authored strengthened replacement is **rejected/discarded** for this case;
- the previous user baseline direct-triptych prompt remains the current text baseline;
- this is a **case-level operational decision**, not a promoted general rule about prompt verbosity or geometry wording.

Evidence: `02_EMPIRICAL/OBS-20260827-013_DIRECT_TRIPTYCH_PROMPT_REGRESSION.md`.

### Current CHARACTER workflow
1. Use the accepted `@CHARACTER_BRIEF` to generate one photorealistic full-body studio triptych candidate of the same person.
2. QC identity coherence, realistic human rendering, correct view separation, and subject-relative laterality consistency.
3. Accept one triptych only if all three views depict the same exact person with stable body morphology.
4. After acceptance, treat that accepted artifact as current body-scale CHARACTER truth.
5. Next-stage candidate: add a separate portrait/face triptych so CHARACTER is carried by two complementary artifacts rather than one body-scale artifact alone.

The chosen canonical turn direction for any accepted triptych must stay consistent within that artifact and in later derivations.

Acceptance state of persistent `@FASHION_CHARACTER`: **NOT YET ACCEPTED**.

### Next-stage candidate CHARACTER representation
Current case horizon after the immediate body-triptych step:

`PORTRAIT/FACE TRIPTYCH + FULL-BODY TRIPTYCH -> one semantic CHARACTER authority`

Proposed authority split in this case:
- **Image 1 — portrait/face triptych**: authoritative for face/head identity only;
- **Image 2 — full-body triptych**: authoritative for body morphology, proportions and posture only;
- **Image 3 — previous approved generation**: optional additional continuity anchor from the second generation onward.

Important interpretation for this case:
- Image 1 and Image 2 are complementary, not competing style references;
- visible face information inside the full-body artifact is lower authority than the portrait/face artifact when they differ;
- visible body/proportion information inside the portrait/face artifact is lower authority than the full-body artifact when they differ;
- Image 3, when used, is subordinate to accepted CHARACTER truth and exists mainly to reinforce continuity.

This next-stage representation expands the current case horizon but is still a **working case candidate**, not a promoted reusable rule.

### Next-stage CHARACTER authority contract

#### Reference map
**Image 1 — PORTRAIT/FACE TRIPTYCH**
- three views of the same accepted person: FRONT / 3/4 / PROFILE;
- sole authority for face/head identity, facial geometry, skin identity, hair identity and hairline;
- panel boundaries are technical layout only and are non-authoritative;
- all three views jointly describe one person; no single panel is the default master view.

**Image 2 — FULL-BODY TRIPTYCH**
- three complementary views of the same accepted person at body scale;
- sole authority for body morphology, relative proportions, shoulder/waist/hip relationship, limb-to-torso proportions and neutral posture;
- panel boundaries are technical layout only and are non-authoritative.

**Image 3 — PREVIOUS APPROVED RESULT**
- optional from later series generations onward;
- continuity support only;
- subordinate to Image 1 for face/head truth and Image 2 for body truth;
- must not overwrite accepted CHARACTER truth merely because it is the most recent image.

#### Conflict policy
When visual evidence conflicts:
- FACE / HEAD / HAIR conflict -> **Image 1 wins**;
- BODY MORPHOLOGY / PROPORTIONS / POSTURE conflict -> **Image 2 wins**;
- Image 3 never overrides Image 1 or Image 2 on their owned dimensions;
- scene, pose, camera, crop, lighting and clothing visible in CHARACTER artifacts are incidental unless separately owned by another authority.

The generator should synthesize one coherent unchanged person from complementary multi-view evidence. Do **not** treat triptych panels as separate people, do not choose one panel as the whole identity, and do not blur distinctive identity features into a generic average.

#### TRAIT-LOCK
A stable textual TRAIT-LOCK may supplement the accepted visual artifacts for repeated series generation.

Freeze TRAIT-LOCK only **after** the corresponding visual artifacts pass QC. Every locked token must be supported by the accepted CHARACTER truth; do not invent or over-specify traits merely to fill the template.

Face fields may include when useful:
- eye shape/color;
- nose geometry;
- lip geometry;
- eyebrow geometry/density;
- stable distinctive marks with exact location;
- base skin tone;
- hair color/cut/texture/parting;
- apparent age range.

Body fields may include when useful:
- relative apparent height class only if operationally useful;
- build;
- shoulder/hip relationship;
- neutral posture;
- limb length relative to torso.

Once accepted for the series, keep the wording stable unless new evidence shows the lock is wrong. Stable wording is a case-level control tactic, not yet a universal model rule.

#### Output-format isolation
When the CHARACTER inputs are triptychs, their grid/panel layout is **input packaging only**.

For ordinary series generation:
- output is one unified photograph;
- no grid, collage, panel borders, captions or triptych structure unless explicitly requested;
- output pose, view, crop and camera come only from the current shot contract;
- do not inherit the input triptych's view arrangement as scene composition.

#### Shot-state separation
For each series image, vary only the required shot-state controls:
- LOCATION / SCENE;
- POSE / ACTION;
- CAMERA / COMPOSITION;
- LIGHTING / COLOR treatment when required by the series contract.

These shot-state controls must not redefine the accepted CHARACTER identity or body morphology.

### Current Spaces implementation state
As of 2026-08-27 current repository truth is:
- `CHARACTER_BRIEF` Text node exists and contains the accepted brief above;
- `CHARACTER_ANCHOR_BUILD` Text node exists and is the current prompt-build location for CHARACTER generation;
- no accepted persistent `@FASHION_CHARACTER` asset exists yet;
- the current body-scale target is one photorealistic full-body studio triptych of the same person;
- the next-stage two-artifact representation (portrait triptych + full-body triptych) is a current working direction, but is not yet recorded as an accepted final authority set in Spaces.

Do not infer that images shown in ChatGPT or discussed conceptually already exist as accepted Spaces nodes/assets unless explicitly reported.

### Next CHARACTER action
Keep the previous user baseline direct-triptych prompt as the current baseline and do **not** use the later assistant-authored strengthened replacement.

The practical next step after the immediate body-triptych cycle is to design the portrait/face triptych as the complementary second CHARACTER artifact, so the accepted CHARACTER can later be controlled by two artifacts:
- portrait/face triptych;
- full-body triptych.

## Current work position
The immediate active production task is NEW CHARACTER full-body studio triptych generation and QC.

Near-next work horizon: evolve CHARACTER from a single body-scale triptych candidate into a two-artifact representation combining face-scale and body-scale truth.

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
- whether direct full-body triptych generation from the brief can be stabilized sufficiently without a separate anchor-first stage in the exact stack;
- whether the future two-artifact CHARACTER representation materially improves continuity and identity control in the exact stack;
- exact current Spaces reference budget/settings;
- nested resolved Text references vs direct Image Generator mentions;
- whether prepared persistent authorities preserve fidelity adequately in matched exact-stack tests;
- whether SCHEME-002 v0.2 materially improves controllability/fidelity over the previous flat five-role realization.

## Update rule
When the user changes a case-specific requirement, update this file in the same working cycle. Do not create a system DEC unless the change alters durable scope, authority, workflow architecture, reference policy, runtime/QC contract or promotion criteria.
