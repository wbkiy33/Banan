# FASHION_CASE_001 — CURRENT CASE STATE

**Status:** ACTIVE  
**Updated:** 2026-08-27  
**Role:** sole owner of mutable case-specific production truth.

## Objective
Build a repeatable Magnific Spaces + Nano Banana Pro fashion workflow that produces professional fashion photographs while preserving exact product/SKU truth, exact person identity/body truth, environment truth and photographic continuity.

**Current priority #1:** apparel/SKU fidelity. A visually attractive result does not compensate for product redesign.

## Current scheme
Use SCHEME-002 v0.2 for reasoning:
- persistent truth: PRODUCT / CHARACTER / ENVIRONMENT / SERIES STYLE;
- shot state: POSE/ACTION / CAMERA/COMPOSITION / LIGHTING;
- execution: TASK + PRESERVATION/ALLOWED CHANGE + SUCCESS CRITERIA.

Active contracts:
- `06_PATTERNS/active/FASHION_CONTROL_ARCHITECTURE_V0_2.md`
- `06_PATTERNS/active/PERSISTENT_AUTHORITY_ARTIFACT_PREPARATION.md`

This architecture is a working candidate, not an `OPERATIONAL_RULE`.

---

# PRODUCT — CURRENT TRUTH

Product: supplied black very-wide sports trousers.

Stable case truth:
- extreme very-wide leg volume; do not collapse to ordinary joggers;
- elastic multi-channel waistband;
- exactly two side-entry/slightly angled pockets;
- no back pockets;
- no drawstring/cord, eyelets, grommets or tips;
- separate plain lower cuff/band;
- main leg is much wider than the cuff and normally hangs/blouses over it;
- do not reinterpret the bottom as a stereotypical gathered elastic jogger casing;
- small side tag is lower-priority detail.

Product fidelity remains gating priority.

## PRODUCT representation state
Persistent semantic PRODUCT authority is required, but its **minimum sufficient physical representation is currently OPEN**.

Do not treat an older ghost-mannequin/product triptych, fixed view count, fixed reference count or historical trousers MASTER as a current requirement merely because it exists in the repository. Those are provenance/candidates.

The next task is to determine the **minimum necessary PRODUCT / clothing block** that carries enough exact SKU truth for downstream synthesis with the least unnecessary/conflicting information.

Acceptance state of persistent `@FASHION_PRODUCT`: **NOT YET ACCEPTED**.

Historical product preparation/evidence remains available through repository routing when materially needed; it does not own current representation.

### Current first PRODUCT preparation test
Test the simplest collective-evidence approach before introducing per-reference roles or a richer PRODUCT architecture.

Input condition:
- connect the available product images together as unlabeled visual evidence;
- do not explain which source shows the waistband, pocket, cuff, silhouette or other detail;
- use one minimal text block only to identify the target object as the trousers;
- use one short result-first generator prompt that references that text block and asks the model to infer the same exact trousers from all connected images together.

Requested artifact for this first test:
- one standardized horizontal product triptych on pure white;
- exactly three views: front / 45-degree three-quarter / true side;
- the garment itself only, with no person, mannequin, hanger, props or scene;
- preserve not only design details but the real worn-like overall shape/volume/fit behavior evidenced across the inputs, especially the extreme width and lower-leg/cuff relationship;
- do not serialize known SKU details into the prompt yet unless required by a later corrective test.

Purpose: measure how much exact SKU truth Nano Banana Pro can reconstruct from heterogeneous unlabeled visual evidence under `ALL INPUTS -> ONE NARROW TASK -> FIXED OUTPUT CONTRACT` before adding explicit reference roles or detail descriptions.

This is a **test candidate**, not an accepted PRODUCT representation or universal triptych requirement.

---

# CHARACTER — CURRENT ACCEPTED PACKAGE

CHARACTER preparation is closed for the current stage.

One semantic CHARACTER authority is represented by exactly three blocks:

`CHARACTER = CHARACTER_FACE_ANCHOR + CHARACTER_BODY_ANCHOR + CHARACTER_IDENTITY`

### `CHARACTER_FACE_ANCHOR` — Image
- accepted portrait triptych: FRONT / 3/4 / PROFILE;
- owns exact face/head/skin/hair identity.

### `CHARACTER_BODY_ANCHOR` — Image
- accepted full-body triptych: FRONT / 3/4 / SIDE;
- owns body morphology, proportions and physical build.

### `CHARACTER_IDENTITY` — Text
Canonical block:

```text
@CHARACTER_FACE_ANCHOR defines the exact face, head, skin and hair identity.
@CHARACTER_BODY_ANCHOR defines the exact body morphology, proportions and physical build.

They are the same person. Use both together and preserve this exact person in the requested result.

If they conflict, follow @CHARACTER_FACE_ANCHOR for face, head, skin and hair, and @CHARACTER_BODY_ANCHOR for body morphology, proportions and build.

Their triptych layout, white studio background, neutral preparation pose and preparation clothing are reference packaging only and must not be reproduced unless explicitly requested.
```

The three blocks are one CHARACTER authority, not three independent authorities.

Current limitation: rear/back identity and morphology are underconstrained. Do not claim exact rear truth that is not represented.

Magnific Group membership is organizational; do not assume Group itself fuses the three blocks or that one Group Image output automatically represents both images. Exact behavior remains UNKNOWN.

Authority decision:
- `00_SYSTEM/DECISIONS/DEC-20260827-013.md`

## CHARACTER status
`@FASHION_CHARACTER`: **ACCEPTED for downstream workflow testing**.

Do not reopen CHARACTER during current PRODUCT work unless downstream QC exposes a concrete person-identity/body failure.

Deferred backlog: implement NEW CHARACTER creation later, converging into the same `FACE + BODY + IDENTITY` interface. No parallel CHARACTER definition.

---

# Runtime prompting evidence
Current preparation runs support the working candidate:

`ALL INPUTS -> ONE NARROW TASK -> FIXED OUTPUT CONTRACT`

Short result-first prompts produced an accepted usable FACE artifact and a good BODY artifact. This is current exact-stack evidence, not a universal rule that short prompts are always superior.

Evidence:
- `02_EMPIRICAL/OBS-20260827-014_RESULT_FIRST_CHARACTER_PREPARATION.md`

---

# Current work frontier
**Now:** run and evaluate the first minimal unlabeled-input PRODUCT triptych test recorded above.

Do not work ahead on ENVIRONMENT, SERIES STYLE, NEW CHARACTER, Group internals or broad governance unless the PRODUCT task exposes a dependency.

## Material unknowns
- minimum sufficient PRODUCT representation for this SKU and reusable apparel work;
- whether current composite CHARACTER materially improves downstream identity/body fidelity;
- exact current Spaces reference budget/settings;
- direct Image Reference vs nested/resolved Text-reference propagation;
- Group multi-image output semantics;
- useful runtime prompt detail for downstream fashion synthesis;
- whether SCHEME-002 v0.2 outperforms prior realizations under matched tests.

## Case precedence
For current mutable case facts, this file overrides historical decisions, old MASTERs, TEMP builds, previous prompt candidates and deprecated runtime snapshots.

## Update rule
When the user changes a current requirement, update this file in the same working cycle. Create a system DEC only if the change alters durable reusable architecture/policy rather than ordinary case state.