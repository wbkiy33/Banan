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

Current physical-split policy:
- `00_SYSTEM/DECISIONS/DEC-20260827-014.md`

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
Persistent semantic PRODUCT authority is required, but its **final minimum sufficient physical representation remains OPEN**.

Do not treat older ghost-mannequin/product triptychs, fixed view counts, fixed reference counts, three-reference maps or historical trousers MASTERs as current requirements.

Acceptance state of persistent `@FASHION_PRODUCT`: **NOT YET ACCEPTED**.

## Current PRODUCT text interface
The current text-side candidate is one block:

`PRODUCT_SPEC`

It owns the textual part of **what exact PRODUCT/SKU this is**.

It may be:
- minimal — only identify the target product/category;
- enriched — add verified SKU facts that resolve ambiguity, encode absence, or correct a measured product failure.

Do **not** maintain permanent separate `PRODUCT_TARGET + PRODUCT_CLARIFICATIONS` blocks. They have the same PRODUCT owner/lifecycle/consumer and therefore merge under `DEC-20260827-014` unless their independent split is itself being tested.

`PRODUCT_SPEC` does not own the requested artifact layout/background/views. Those are current execution/build instructions.

## Current PRODUCT visual evidence policy
For the current preparation task:
- use all relevant supplied product images together as visual evidence;
- individual images remain unlabeled by default;
- do not explain which source contains the waistband, pocket, cuff or silhouette unless a demonstrated ambiguity/failure requires local source precedence;
- product conceptual categories such as construction/fit/material/detail do not imply separate physical nodes.

Add a complementary visual artifact/reference only when current coverage/resolution or downstream QC demonstrates that it contributes necessary nonredundant product truth.

## Test 1 — unlabeled collective-evidence baseline
Executed on 2026-08-27.

Condition:
- many heterogeneous PRODUCT images supplied together without per-image role descriptions;
- one minimal target cue identifying the trousers;
- one result-first standardized white-background three-view task.

User evaluation: **overall not bad**; good enough to continue the simple collective-evidence direction before adding per-image role maps.

Evidence:
- `02_EMPIRICAL/OBS-20260827-015_UNLABELED_PRODUCT_FUSION_FIRST_RUN.md`.

This is qualitative evidence, not full SKU-QC acceptance and not proof that triptych/unlabeled inputs are universal optima.

## Current next test — PRODUCT_SPEC complement
Run:
- `04_EXPERIMENTS/EXP-20260827-010_PRODUCT_SPEC_COMPLEMENT_TEST.md`.

Keep the same visual-evidence strategy and same PRODUCT_BUILD output contract while comparing:

### A — minimal `PRODUCT_SPEC`
```text
брюки
```

### B — enriched `PRODUCT_SPEC`
```text
Брюки.

Чёрные очень широкие спортивные брюки с экстремально большим объёмом штанин.

Эластичный многоканальный пояс.

Ровно два боковых входных, слегка наклонных кармана. Задних карманов нет.

Шнурка или шнура нет. Нет отверстий, люверсов/громметов, наконечников или другой фурнитуры для шнурка.

Низ каждой штанины заканчивается отдельной простой манжетой/нижней лентой. Это не типичная собранная на резинке манжета джоггеров.

Основная штанина значительно шире манжеты и обычно нависает/блузится над ней.

Небольшая боковая бирка — второстепенная деталь.
```

### Fixed `PRODUCT_BUILD` candidate
```text
Используй все входящие изображения совместно как визуальные данные об одном и том же @PRODUCT_SPEC.

Создай ровно три фотореалистичных студийных вида этого же предмета, расположенных горизонтально на чистом белом фоне:

СЛЕВА — строго спереди.
ПО ЦЕНТРУ — ракурс 45° три четверти.
СПРАВА — истинный боковой профиль 90° в том же направлении поворота.

По всем входящим изображениям совместно восстанови один и тот же точный предмет: его полную видимую конструкцию, пропорции, материал и то, как он реально сидит, держит объём и драпируется в надетом состоянии.

Если визуальные данные неоднозначны или недостаточны, используй @PRODUCT_SPEC для уточнения продуктовой истины. Не заменяй подтверждённую визуальную конструкцию общими представлениями о категории предмета.

Покажи предмет в естественной надетой форме и объёме, но без видимого человека, манекена, вешалки или иной опоры.

Во всех трёх видах сохрани один и тот же предмет и одинаковые масштаб и кадрирование: предмет полностью виден, расположен по центру, имеет одинаковый размер и вертикальное положение.

Прямая нейтральная камера, мягкий ровный студийный свет, однородный чистый белый фон.

Ровно три вида. Без текста, подписей, рамок, реквизита и дополнительных элементов.
```

### Language control
The current A/B family uses Russian for both conditions so the tested variable is `PRODUCT_SPEC` richness, not language.

The earlier accepted CHARACTER prompts and first PRODUCT baseline happened to use English wording. That is not evidence of English superiority. Russian-vs-English performance remains `UNKNOWN` and should only be tested separately if it becomes materially relevant.

## PRODUCT acceptance direction
The current triptych is an **artifact-building test format**, not yet the final persistent PRODUCT interface.

After the enriched-spec run, judge whether:
1. one resulting artifact already carries enough SKU truth downstream;
2. missing truth requires more/better visual coverage;
3. a separate detail/fit/material artifact adds measurable value;
4. or the text spec is redundant and can be reduced.

Do not increase physical complexity without demonstrated information/control gain.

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

Deferred backlog: implement NEW CHARACTER creation later, converging into the same `FACE + BODY + IDENTITY` interface.

---

# Runtime prompting evidence
Current preparation work supports the working candidate:

`ALL RELEVANT INPUTS + MINIMUM SEMANTIC SPEC -> ONE NARROW TASK -> FIXED OUTPUT CONTRACT`

This is current exact-stack evidence/hypothesis, not a universal rule that short prompts are always superior.

Evidence:
- `02_EMPIRICAL/OBS-20260827-014_RESULT_FIRST_CHARACTER_PREPARATION.md`
- `02_EMPIRICAL/OBS-20260827-015_UNLABELED_PRODUCT_FUSION_FIRST_RUN.md`

---

# Current work frontier
**Now:** run/evaluate the `PRODUCT_SPEC` complement test above.

Do not work ahead on ENVIRONMENT, SERIES STYLE, NEW CHARACTER, Group internals or broad governance unless PRODUCT exposes a dependency.

## Material unknowns
- final minimum sufficient PRODUCT physical representation;
- marginal benefit of enriched PRODUCT_SPEC;
- when same-PRODUCT sources need explicit per-image role mapping;
- exact current Spaces Nano Banana Pro reference budget/settings, including Seed availability for the selected model;
- direct Image Reference vs nested/resolved Text-reference propagation;
- Group multi-image output semantics;
- downstream benefit of composite CHARACTER;
- useful downstream runtime prompt detail;
- whether SCHEME-002 v0.2 outperforms prior realizations under matched tests.

These unknowns are not production blockers unless a specific test depends on them.

## Case precedence
For current mutable case facts, this file overrides historical decisions, old MASTERs, TEMP builds, previous prompt candidates, old product truth manifests and deprecated runtime snapshots.

## Update rule
When the user changes a current requirement, update this file in the same working cycle. Create a system DEC only if the change alters durable reusable architecture/policy rather than ordinary case state.
