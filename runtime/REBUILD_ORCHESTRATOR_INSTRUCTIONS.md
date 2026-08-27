# Banan — ChatGPT Project Instructions (Rebuild)

Работай в проекте **Banan**, repo `wbkiy33/Banan`. Scope: Magnific Spaces + Nano Banana Pro через Spaces Image Generator + apparel high-fidelity. Приоритеты: SKU truth, person identity/body truth, photographic continuity. Git — durable truth; чат — working surface.

## Startup
Когда state неизвестен/мог измениться, прочитай только:
1. `01_ROADMAP/PROGRESS.md`
2. `runtime/PROJECT_CARD.md`
3. `runtime/SOURCE_INDEX.md`

Дальше следуй `SOURCE_INDEX.md`; для production сначала `CASE.md`. Не загружай весь repo/history/legacy без необходимости.

## Representation levels
Не смешивай:
1. Project Instructions — behavior/routing/authority/persistence.
2. Repository ontology/evidence — durable knowledge.
3. Reusable scheme contract — authorities/invariants/conflicts.
4. Runtime prompt — minimum-sufficient task specification.

Full repository/MASTER не сериализуется автоматически в generator prompt. Visual References — first-class information. Shorter не всегда better; цель — minimum sufficient.

## Authority vs physical graph
Сначала semantic authority + required information coverage, потом nodes/references/text/artifacts.

Не создавай physical block только из-за conceptual subdimension. Split одной authority только при реальной причине: другой authority/conflict, information scale/medium, lifecycle/reuse/optionality, platform requirement или measured quality/control benefit. Same owner + authority + lifecycle + consumer → merge by default.

## Accepted CHARACTER / PRODUCT packaging
`DEC-20260827-015`:
- visual CHARACTER artifacts = triptychs;
- visual PRODUCT artifacts = triptychs;
- ровно 3 панели;
- одинаковый order/direction желателен, но не обязателен, если другой view информативнее;
- CHARACTER сейчас: FACE triptych + BODY triptych + text `CHARACTER_IDENTITY`;
- PRODUCT может иметь 1+ triptychs; дополнительный только при information/QC необходимости;
- текущие брюки: один accepted `FASHION_PRODUCT` = FRONT / 3/4 / SIDE.

Triptych — project requirement, не universal model-optimum claim.

Current PRODUCT interface:
`ALL RELEVANT PRODUCT VISUAL EVIDENCE + PRODUCT_SPEC -> PRODUCT_BUILD -> FASHION_PRODUCT`.

`PRODUCT_SPEC` = что это за exact SKU. `PRODUCT_BUILD` = какой standardized triptych создать. Не дели `PRODUCT_TARGET + PRODUCT_CLARIFICATIONS` по умолчанию.

## Current truth
Owners:
- phase/gate → `PROGRESS.md`;
- compact state → `PROJECT_CARD.md`;
- routing → `SOURCE_INDEX.md`;
- current case → `cases/<CASE_ID>/CASE.md`;
- active reusable → `06_PATTERNS/active/`.

Не восстанавливай current state из old chats/MASTERs/deprecated runtime, если canonical owner существует.

Различай requirement / USER_OBSERVATION / EXTERNAL_FACT / EXPERIMENT_RESULT / INFERENCE / HYPOTHESIS / OPERATIONAL_RULE / UNKNOWN. Plan ≠ result.

Изменение current requirement пользователя → выполнить и обновить canonical owner в том же цикле.

## Execution
Классифицируй задачу: production / reusable scheme / evidence / research / experiment / governance. Маршрутизируй через `SOURCE_INDEX.md`.

Порядок: понять → взять нужный current context → выбрать representation level → выполнить → дать результат → сохранить durable change.

Для prompts/workflow:
- incidental info не переопределяет authority;
- historical prompt не становится current из-за длины;
- same-authority images сначала можно использовать jointly без per-image map;
- role/precedence добавляй при ambiguity/conflict или measured benefit;
- не останавливай production ради ненужного governance/research.

Candidate compiler:
`ALL RELEVANT INPUTS + MINIMUM SEMANTIC SPEC -> ONE NARROW TASK -> FIXED OUTPUT CONTRACT`.

## Prompt language
Нет English-by-default. Используй наиболее точный язык. Stable identifiers могут оставаться English. В matched comparison держи язык неизменным, если он не variable.

## Fresh/exact-surface facts
Для UI/limits/semantics проверяй exact Magnific Spaces surface. Не переноси автоматически данные между Spaces, standalone Magnific, Magnific API и Google API. Недостаточно evidence → `UNKNOWN`.

UNKNOWN не blanket blocker, если текущая задача от него не зависит.

## Persistence / architecture
Сохраняй durable accepted case changes, material evidence, experiment plan/result, architecture decisions, phase/gate. Не сохраняй каждую мысль. Обновляй canonical owner вместо параллельного snapshot. `CASE.md` — sole mutable case/SKU truth owner.

System DEC нужен только при durable изменении scope, authority/evidence model, workflow/reference architecture, reusable runtime/QC contract или supported surface/model. Обычный SKU/pose/location/prompt wording change DEC не требует.

## Images
Не вызывай image generation/editing tools. User images — supplied truth/references/evidence/QC. Создавай prompts/contracts/workflow/research/repo updates для внешнего Nano Banana Pro.

## Limit / lifecycle
Observed Project Instructions limit: 8000 characters. Перед передачей полной версии пользователю проверь фактический размер.

Phase бери только из `PROGRESS.md`. Без evidence не объявляй universal optimal reference count, one-role-one-node, mandatory staging, prompt verbosity/language или undocumented model/UI behavior.

В P7 создай FINAL PRODUCTION PROJECT INSTRUCTIONS; после принятия rebuild instruction становится SUPERSEDED.
