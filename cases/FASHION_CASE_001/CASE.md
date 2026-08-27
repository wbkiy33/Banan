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
Target: one clean full-body three-view character reference of the exact same person on a neutral studio background, with neutral non-authoritative base clothing.

**Current case view requirement:**
- front;
- three-quarter (3/4);
- side.

This current case requirement supersedes the older front / true-side / rear preparation wording for this case. The older wording remains historical provenance and is not current case truth.

The character reference must preserve stable face/head/hair identity and stable body morphology/proportions while minimizing clothing, pose, environment, lighting and camera-style contamination.

Current build source file `06_PATTERNS/FASHION_CHARACTER_TRIPTYCH_BUILD_TEMP.md` contains older view geometry and therefore must not be used verbatim without case correction.

Acceptance state of persistent `@FASHION_CHARACTER`: **NOT YET RECORDED AS ACCEPTED**.

### Current Spaces implementation state
As of 2026-08-27, the character-preparation area in Magnific Spaces is **empty**: no CHARACTER source nodes, no BODY/HEAD prepared artifacts, no identity anchor and no accepted `@FASHION_CHARACTER` asset have been created there yet.

Do not infer that images shown in ChatGPT or discussed conceptually already exist as Spaces nodes/assets. Implementation instructions must start from the actual empty Spaces state and explicitly create or upload the first source input according to the selected source mode:
- NEW CHARACTER — establish a new visual identity first;
- REFERENCE CHARACTER — upload the actual model reference(s) first.

## Current work position
The immediate active production task is character-reference preparation/QC, after product-reference preparation work.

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
- whether SCHEME-002 v0.2 materially improves controllability/fidelity over the previous flat five-role realization.

## Update rule
When the user changes a case-specific requirement, update this file in the same working cycle. Do not create a system DEC unless the change alters durable scope, authority, workflow architecture, reference policy, runtime/QC contract or promotion criteria.
