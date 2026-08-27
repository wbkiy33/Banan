# Banan — Repository clarity audit 2026-08-27

**Status:** AUDIT COMPLETE  
**Scope:** repository authority/routing/current-vs-history clarity after CHARACTER implementation  
**Phase:** does not change phase; `01_ROADMAP/PROGRESS.md` remains the sole phase owner

## Purpose
The repository had accumulated valid research, historical prompt candidates, case corrections and successive architecture decisions faster than their operational authority was being narrowed. The resulting risk was not loss of information but **multiple plausible meanings for “current”**.

This audit therefore did not attempt to delete history or redesign the repository for elegance. It checked whether a new chat/operator could recover one unambiguous current state and continue production without accidentally reviving superseded assumptions.

## Main ambiguity classes found

### 1. Accepted-at-the-time decisions could be mistaken for current decisions
Older decision records still used `accepted` wording for:
- stable MASTER + local shot as current topology;
- trousers MASTER v1.3/v1.4;
- flat five-role SCHEME-002;
- single-triptych persistent CHARACTER.

Those were valid historical decisions but no longer matched later architecture.

**Correction:** decision lineage is now explicit in `00_SYSTEM/DECISIONS/INDEX.md`. Current controlling architecture is:
- `DEC-20260826-010` — hot-layer/single-owner state;
- `DEC-20260827-011` — knowledge/scheme/runtime boundary;
- `DEC-20260827-012` — persistent truth + shot-state SCHEME-002;
- `DEC-20260827-013` — composite CHARACTER interface.

Older workflow realizations are explicitly marked superseded where appropriate.

### 2. Root-level prompt files could look current merely because they existed
`06_PATTERNS/` contained many long candidate/MASTER/TEMP files, some with stale “active” wording. Search or partial loading could therefore revive an old prompt instead of following the active architecture.

**Correction:** `06_PATTERNS/README.md` now states that file presence/version/length does not grant current authority. Current reusable candidates are selected only through `06_PATTERNS/active/UNIVERSAL_SCHEME_WORKING_SET.md` and explicit links from it.

Especially misleading obsolete CHARACTER/product preparation files were reduced to provenance stubs while their full historical content remains recoverable through Git history.

### 3. Case requirements were mixed with empirical model observations
Some `02_EMPIRICAL/OBS-*` records classified user-supplied product requirements/reference-policy choices as `USER_OBSERVATION` about model behavior.

A material contradiction also existed: an old record said an internal drawstring existed while later accepted SKU truth says there is no drawstring/cord/eyelets/grommets/tips.

**Correction:** affected records were reclassified as historical case/workflow intake. The real observed lower-cuff redesign failure remains empirical evidence; current SKU truth is owned only by the case. The old drawstring statement is explicitly superseded.

### 4. Physical representation had leaked into semantic authority
Historical architecture had gradually made specific triptychs/reference counts look like requirements of PRODUCT/CHARACTER themselves.

**Correction:** semantic authority and physical representation are now explicitly separate.

Current CHARACTER is one semantic authority represented by:

`CHARACTER_FACE_ANCHOR + CHARACTER_BODY_ANCHOR + CHARACTER_IDENTITY`

Current PRODUCT is one semantic authority whose **minimum sufficient physical representation is still open** and is the next active design task.

### 5. The hot case pre-decided the next PRODUCT answer
`CASE.md` still described a product-only front/side/rear triptych as the current prepared-product target, even though the new task is to determine the minimum necessary clothing representation.

**Correction:** that triptych is now historical candidate/provenance, not requirement. The current case owns exact SKU truth but intentionally leaves PRODUCT physical representation open.

### 6. Empirical intake could drag production back into an old interview
`02_EMPIRICAL/INBOX.md` still contained a broad P2 questionnaire despite substantial intake already being completed.

**Correction:** it is now a real evidence queue. It records new observations when they occur during useful production and does not ask the user to repeat already captured material.

### 7. Canonical Project Instructions violated their own observed product limit
`runtime/REBUILD_ORCHESTRATOR_INSTRUCTIONS.md` had grown beyond the observed 8000-character ChatGPT Project Instructions limit.

**Correction:** the rebuild instructions were compressed to roughly 6k characters while retaining startup, authority, representation, evidence, persistence and exact-surface rules. Future handoff must still recount actual characters before delivery.

## Current unambiguous authority model

### Current state owners
- phase/gate -> `01_ROADMAP/PROGRESS.md`;
- compact project state -> `runtime/PROJECT_CARD.md`;
- routing -> `runtime/SOURCE_INDEX.md`;
- mutable production truth -> `cases/FASHION_CASE_001/CASE.md`;
- reusable current candidates -> `06_PATTERNS/active/UNIVERSAL_SCHEME_WORKING_SET.md` and its explicit active links.

Everything else is evidence, research, experiment, governance or provenance according to its layer/status.

### Current SCHEME-002 semantic model
Persistent truth:
- PRODUCT;
- CHARACTER;
- ENVIRONMENT;
- SERIES STYLE.

Shot state:
- POSE / ACTION;
- CAMERA / COMPOSITION;
- LIGHTING.

Execution:
- TASK + PRESERVE + ALLOWED CHANGE + SUCCESS CRITERIA.

Semantic dimension does not imply one physical reference/node.

## Current realized project checkpoint

### CHARACTER — implemented for current workflow stage
Current concrete interface:

`CHARACTER_FACE_ANCHOR + CHARACTER_BODY_ANCHOR + CHARACTER_IDENTITY`

- FACE image: face/head/skin/hair truth;
- BODY image: body morphology/proportions/build truth;
- IDENTITY text: one-person binding, conflict policy and packaging isolation.

Current FACE/BODY artifacts were accepted for downstream testing. Rear/back truth remains underconstrained. NEW CHARACTER creation is deferred and must later produce this same interface.

### Prompting evidence gained during CHARACTER work
Current exact-stack preparation supports the candidate:

`ALL INPUTS -> ONE NARROW TASK -> FIXED OUTPUT CONTRACT`

Short result-first prompts produced an accepted usable FACE result and a good BODY result. This does not establish a universal short-prompt rule; downstream/product tasks may require different minimum sufficient detail.

### PRODUCT — next implementation frontier
PRODUCT/SKU fidelity remains gating priority #1.

The exact trousers truth is fixed in the case, but the persistent PRODUCT **physical representation is deliberately not preselected**.

Next task:
**determine the minimum necessary PRODUCT / clothing block that carries sufficient exact SKU truth with minimum irrelevant/conflicting information.**

Do not inherit an old triptych, fixed reference count or historical MASTER unless a new test/evidence justifies it.

## Remaining legitimate unknowns
The audit intentionally did not convert unresolved questions into rules. Current important unknowns include:
- minimum sufficient PRODUCT representation;
- downstream benefit/failure modes of composite CHARACTER;
- exact current Spaces reference budget/settings;
- direct Image Reference vs nested/resolved Text-reference propagation;
- Magnific Group multi-image output semantics;
- useful downstream runtime prompt detail;
- matched performance benefit of SCHEME-002 v0.2;
- rear/back CHARACTER coverage requirements for future production.

These are legitimate unknowns, not repository ambiguity.

## Result of audit
After the corrections above, no known **hot-layer** contradiction remains between project state, current case, active reusable scheme selection and current decision lineage.

Cold research/history may intentionally contain rejected, superseded or competing hypotheses, but current routing now prevents those records from becoming current truth by presence alone.

The project should now expand by implementing/testing the next semantic object or unresolved question rather than by adding parallel definitions of already implemented objects.

**Current forward direction:** CHARACTER implemented -> PRODUCT/clothing next -> downstream integration/validation -> later deferred work such as NEW CHARACTER when explicitly resumed.