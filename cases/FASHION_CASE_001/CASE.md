# FASHION_CASE_001 — CURRENT CASE STATE

**Status:** ACTIVE  
**Updated:** 2026-08-29  
**Role:** sole owner of mutable case-specific production truth.

## Objective and priority
Build a repeatable Magnific Spaces + Nano Banana Pro fashion workflow preserving exact PRODUCT/SKU truth, exact CHARACTER identity/body truth, environment truth and photographic continuity.

Priority order:
1. PRODUCT/SKU fidelity;
2. CHARACTER/body fidelity where active;
3. task-specific control;
4. photographic coherence/continuity.

Aesthetic success does not compensate for a gating factual-authority failure.

## Current architecture pointers
Semantic architecture:
- `06_PATTERNS/active/FASHION_CONTROL_ARCHITECTURE_V0_2.md`.

Current preparation contracts:
- `06_PATTERNS/active/PERSISTENT_AUTHORITY_ARTIFACT_PREPARATION.md`;
- `06_PATTERNS/active/FASHION_PRODUCT_TRIPTYCH_PREPARATION.md`;
- `06_PATTERNS/active/FASHION_DRESSED_BODY_FIT_PREPARATION.md`.

Current subject/environment integration research:
- `03_RESEARCH/SUBJECT_ENVIRONMENT_INTEGRATION_20260829.md`.

Controlling decisions:
- `DEC-20260827-013` — CHARACTER package;
- `DEC-20260827-014` — semantic authority vs physical split + one `PRODUCT_SPEC`;
- `DEC-20260827-015` — CHARACTER/PRODUCT triptych packaging + current trousers PRODUCT acceptance;
- `DEC-20260827-016` — derived `DRESSED_BODY_FIT`, task-value input selection and one-pass outfit assembly.

Do not reconstruct current truth from historical MASTERs/TEMP/legacy files.

---

# PRODUCT — ACCEPTED CURRENT PACKAGE

Product: supplied black very-wide sports trousers.

Stable case-specific PRODUCT truth:
- extreme very-wide leg volume; do not collapse to ordinary joggers;
- elastic multi-channel waistband;
- exactly two side-entry/slightly angled pockets;
- no back pockets;
- no drawstring/cord, eyelets, grommets or tips;
- separate plain lower cuff/band;
- main leg is much wider than the cuff and normally hangs/blouses over it;
- do not reinterpret the bottom as a stereotypical gathered elastic jogger casing;
- small side tag is lower-priority detail.

Current `PRODUCT_SPEC`:

```text
Предмет: брюки.

Чёрные очень широкие спортивные брюки с экстремально большим объёмом штанин.

Эластичный многоканальный пояс.

Ровно два боковых входных слегка наклонных кармана. Задних карманов нет.

Шнурка нет. Нет отверстий, люверсов, наконечников и другой фурнитуры для шнурка.

Низ каждой штанины заканчивается отдельной простой нижней манжетой/лентой. Это не типичная собранная манжета джоггеров.

Основная штанина значительно шире нижней манжеты и обычно своим объёмом нависает над ней и частично её скрывает.

Нужно сохранить именно этот объём, посадку и характер формы, а не упрощать предмет до типовых чёрных спортивных штанов.

Небольшая боковая бирка — второстепенная деталь.
```

Accepted interface:

`ALL RELEVANT PRODUCT VISUAL EVIDENCE + PRODUCT_SPEC -> PRODUCT_BUILD -> FASHION_PRODUCT`

`PRODUCT_BUILD` is reusable and owned by `06_PATTERNS/active/FASHION_PRODUCT_TRIPTYCH_PREPARATION.md`; do not duplicate its full prompt here.

Current `FASHION_PRODUCT`:
- ACCEPTED for downstream work;
- exactly one triptych;
- FRONT / 3/4 / SIDE;
- same exact trousers in all panels;
- white neutral preparation packaging.

Do not reopen current PRODUCT preparation without a concrete downstream failure or explicit new SKU task.

---

# CHARACTER — ACCEPTED CURRENT PACKAGE

Current semantic CHARACTER:

`CHARACTER_FACE_ANCHOR + CHARACTER_BODY_ANCHOR + CHARACTER_IDENTITY`

- `CHARACTER_FACE_ANCHOR`: accepted portrait triptych, FRONT / 3/4 / PROFILE; face/head/skin/hair authority.
- `CHARACTER_BODY_ANCHOR`: accepted full-body triptych, FRONT / 3/4 / SIDE; body morphology/proportions/build authority.
- `CHARACTER_IDENTITY`: accepted binder/conflict policy; exact reusable wording lives in the active preparation contract.

`@FASHION_CHARACTER`: ACCEPTED for downstream testing.

Current limitation: rear/back character truth remains underconstrained.

Do not reopen CHARACTER preparation without a concrete downstream failure, explicit new character task or backlog resumption.

---

# DRESSED_BODY_FIT — ACCEPTED CONTOUR, OUTPUT NOT YET ACCEPTED

Canonical contract:
- `06_PATTERNS/active/FASHION_DRESSED_BODY_FIT_PREPARATION.md`.

Accepted compiler:

`CHARACTER_BODY_ANCHOR + FASHION_PRODUCT + REQUIRED SUPPORTING OUTFIT REFERENCES -> ONE DRESSED_BODY_FIT GENERATION`

Purpose: derive full-body garment-on-body FIT truth, not final face identity or final scene.

Default excluded from this preparation contour:
- FACE authority;
- ENVIRONMENT;
- SERIES STYLE;
- final-shot complexity.

One-pass assembly is accepted for current production: add required trousers/top/footwear together where practical instead of sequentially regenerating the dressed body.

Primary QC:
1. exact trousers/SKU;
2. correct trousers fit/volume/drape;
3. accepted body morphology/proportions;
4. supporting outfit fidelity;
5. garment/body physical coherence;
6. three-view coherence/photorealism.

Face resemblance is not a gating QC dimension for this preparation artifact.

First minimum-sufficient runtime baseline is accepted for production testing and is owned by the canonical reusable contract/current Git history. This is acceptance of the contour/runtime baseline, not acceptance of a generated `DRESSED_BODY_FIT` artifact and not evidence that the prompt is optimal.

---

# ENVIRONMENT / SPACE CONTROL — ACCEPTED CURRENT BASELINE

## Status
Accepted as the current working production baseline for this case. Acceptance means the contour is used as current baseline; it does not claim deterministic geometry recovery or universal optimality.

The environment is treated as one continuous generative world.

The incoming/accepted view is visual truth for the already established visible part of that world. The operator describes a requested new view in ordinary natural language. A stable space-control contract interprets the request as virtual-camera work inside the same space, preserves the established world, and permits plausible completion of previously unseen space only as required by the new view.

The objective is a photographically and spatially coherent photorealistic result. The objective is not factual recovery of an unknown real-world location beyond the supplied evidence.

For subject integration, first obtain/select the exact environment `TARGET_VIEW`; do not reopen environment control unless a concrete subject-integration failure proves a missing requirement.

---

# CURRENT USER-SELECTED WORKSTREAM — SUBJECT / CHARACTER INTEGRATION INTO ENVIRONMENT

## Objective
Place the prepared dressed person into the selected environment view so the output reads as one real photograph of a person physically occupying the scene rather than an insert, collage or approximate likeness transfer.

Primary problem:
- unambiguous physical stature/scale relative to the world;
- correct world position/depth;
- perspective projection and projected size under the fixed scene camera;
- support/contact with the floor or other surface;
- correct foreground/subject/background occlusion;
- scene-consistent illumination and shadows;
- preservation of CHARACTER + PRODUCT truth.

## Current research owner
- `03_RESEARCH/SUBJECT_ENVIRONMENT_INTEGRATION_20260829.md`.

## Minimum subject-to-space domain model — current candidate
For an already selected `TARGET_VIEW`, do not treat projected image size, contact, occlusion and lighting as separate equal-priority controls by default.

Independent subject information currently identified:
1. **physical subject scale/stature** — real-world size invariant; not pixel occupancy;
2. **pose/action/orientation** — body configuration, facing and support state;
3. **world placement/support location** — the physical place/depth in the depicted scene on which the posed person is located.

The selected `TARGET_VIEW` already supplies the current camera/projection and environment context.

Therefore the following are expected derived consequences of `TARGET_VIEW + stature + pose + world placement`:
- projected person size;
- perspective/foreshortening;
- foot projection/contact;
- occlusion ordering implied by scene geometry;
- contact/cast shadows;
- subject relighting consistent with the scene.

Add an independent control for one of those consequences only after a concrete ambiguity/failure shows that the generator cannot derive it reliably enough.

## Important scale limitation
A full-body triptych establishes body morphology/proportions visually but does not by itself metrically prove absolute physical height.

If exact stature is a production requirement, a verified height value is missing semantic information. It may be added to existing CHARACTER/body truth without creating a new permanent visual layer.

Do not claim centimetre-accurate world placement from an arbitrary scene image unless exact-stack evidence establishes the required calibration/control.

## CHARACTER / dressed-body architecture status
Existing persistent CHARACTER remains accepted and is not replaced:

`CHARACTER_FACE_ANCHOR + CHARACTER_BODY_ANCHOR + CHARACTER_IDENTITY`

Current downstream hypothesis:
- an accepted `DRESSED_BODY_FIT` may be the most efficient primary full-body embodiment reference for final scene insertion because it already carries body morphology + actual dressed silhouette + garment-on-body fit/volume/drape;
- `CHARACTER_FACE_ANCHOR` remains the strong face/head authority when face identity is gating;
- `FASHION_PRODUCT` remains canonical SKU truth and is added to the final integration input set only when direct PRODUCT reinforcement materially improves fidelity or the dressed-body artifact is insufficient;
- `CHARACTER_BODY_ANCHOR` is not automatically duplicated into final synthesis when an accepted `DRESSED_BODY_FIT` already carries its required body truth.

This is a research hypothesis/task-optimized representation, not a change to persistent CHARACTER authority.

## PRODUCT multiplicity requirement
PRODUCT remains one semantic authority even when one SKU requires a variable physical set of references/prepared artifacts/text evidence.

Do not create permanent `PRODUCT_1`, `PRODUCT_2`, etc. semantic layers merely to match physical reference count. Multiple selected PRODUCT artifacts jointly describe the same PRODUCT authority unless a real split-gate reason exists.

## Direct placement vs replace-existing-person
`DIRECT PLACEMENT` is the first test path.

`REPLACE EXISTING PERSON` remains a separate hypothesis, not an accepted solution.

Replacement may help because the source person already supplies projected scale, depth, support, pose and occlusion scaffold. Replacement may also hurt because the source person's morphology, silhouette, clothing and pose details compete with current CHARACTER/PRODUCT truth.

Test replacement only if direct placement reveals a concrete geometry/grounding problem, or when a suitable source person already closely matches the intended pose/physical footprint.

## Candidate minimum physical contour
For identity-sensitive final fashion photography:

`TARGET_VIEW + DRESSED_BODY_FIT + CHARACTER_FACE_ANCHOR (+ selected PRODUCT evidence only when needed) + one narrow placement/pose instruction -> FINAL_PHOTO`

Exact current Spaces Nano Banana Pro reference budget/ordering remains `UNKNOWN` until verified on the exact surface; do not transfer API limits automatically.

## Next test
Test direct placement first with one fixed `TARGET_VIEW` and fixed subject references/model/settings.

Vary only requested world placement/depth while holding pose constant.

Evaluate separately:
1. scale/perspective consistency;
2. support/contact;
3. occlusion;
4. body/face fidelity;
5. PRODUCT/SKU fidelity;
6. lighting/shadows;
7. photographic realism.

Only after a specific failure should the runtime representation gain another control or replacement-person branch.

## Case precedence
This file overrides historical MASTERs, TEMP builds, previous prompt candidates, old product truth manifests and deprecated runtime snapshots for current mutable case truth.
