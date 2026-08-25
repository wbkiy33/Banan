# RESEARCH_NANO_BANANA_PRO_PROMPTING_AND_REFERENCES

## 1. Scope

Цель файла — собрать максимально актуальные и проверяемые сведения по **Nano Banana Pro** в экосистеме **Freepik** и по работе через **Freepik Spaces** для задач apparel visuals, reference-based generation/editing, garment lock, mannequin fit, person transfer, location compose, shortlist flow, triptych production, постобработки и pipeline-мышления.

Приоритеты источников:
1. **Official Freepik sources**
2. **Official docs / tutorials / help**
3. **Official Google/Gemini layer**, если это помогает понять базовое модельное поведение
4. **Community layer** — только как вторичный слой и только с маркировкой статуса

Правила интерпретации:
- не смешивать marketing copy и operational fact;
- всё, что не подтверждено официально, маркировать как **ПРЕДПОЛОЖЕНИЕ** или **НЕИЗВЕСТНО**;
- если документы Freepik расходятся или описывают разные интерфейсные поверхности, фиксировать это явно;
- точные лимиты текущего интерфейса считать подтверждёнными только если это указано в docs или проверено вручную в UI.

---

## 2. Officially confirmed facts

### 2.1. Nano Banana Pro in Freepik

**ФАКТ**
- Freepik официально описывает **Nano Banana Pro** как вариант с более высокой точностью, более сильным сохранением персонажа / идентичности и фокусом на **branded visuals**, **expressive characters** и **precise rendering**.
- В линейке AI image models Nano Banana Pro позиционируется как более сильный вариант по сравнению с базовым Nano Banana для задач, где важны depth, placement, intent matching и character preservation across renders.
- Freepik показывает Nano Banana Pro как модель не только для генерации новых изображений, но и для продолжения работы в edit workflow.
- Внутри экосистемы Freepik Nano Banana Pro используется как часть общей среды AI image generation, editing и workflow-based production.

**ФАКТ**
- Официальные материалы Freepik отдельно подчёркивают у Nano Banana Pro:
  - stronger prompt following;
  - more accurate visual alignment to task;
  - better identity consistency;
  - support for richer multi-image workflows;
  - use cases, связанные с text-in-image, diagrams, guides, branded assets и structured visual instructions.

**ФАКТ**
- Nano Banana Pro доступен как selectable model в Freepik AI Image Generator.

### 2.2. Official strengths

**ФАКТ**
Официально подтверждённые сильные стороны Nano Banana Pro в материалах Freepik и Google:
- multi-image composition;
- instruction following;
- branded / identity consistency;
- stronger text rendering compared with older image models;
- precise visual control;
- better handling of structured prompts and complex transformations.

### 2.3. Generation vs editing

**ФАКТ**
- Freepik описывает Nano Banana Pro как полезный и для **fresh generation**, и для **editing / detailed adjustments**.
- Модель встроена в экосистему, где generation и editing рассматриваются как части единого production workflow.

### 2.4. Sequential workflow support

**ФАКТ**
- Freepik Spaces — это workflow-oriented среда, где generation, branching, variations, upscale и final edit могут быть частью одной цепочки.
- Это подтверждает пригодность Nano Banana Pro не только для одиночного prompt run, но и для последовательного pipeline-мышления.

### 2.5. Inside Freepik ecosystem

**ФАКТ**
Внутри экосистемы Freepik важны следующие официально подтверждённые компоненты:
- **AI Image Generator**
- **Freepik Spaces**
- **Image Editor**
- **Upscaler**
- **Style / Custom Objects / Custom Characters**
- **Assistant / Text / Media / Generator nodes**

Эти компоненты образуют общий operational layer для reference-aware visual workflows.

---

## 3. Confirmed Spaces-related workflow facts

### 3.1. Node-based workflow

**ФАКТ**
- **Freepik Spaces** — это **node-based workflow environment**.
- Основные сущности: **nodes** и **connectors**.
- Workflows можно сохранять, переиспользовать и разветвлять.

### 3.2. Relevant image nodes

**ФАКТ**
В официальных docs по Spaces встречаются следующие ноды, относящиеся к image workflow:
- Upload / Media
- Text
- Assistant
- Image Generator
- Upscaler
- Variations
- Image Editor
- Camera-related / angle-related utilities в доступных поверхностях

### 3.3. Inputs and outputs

**ФАКТ**
- Image Generator node принимает:
  - text prompt;
  - image reference input.
- Выход — generated images.
- Variations и downstream image-processing nodes позволяют строить ветки и shortlist-логику.
- Image Editor в current docs описывается как terminal node: edited result не отдаёт обычный downstream output connector, а становится новой creation.

### 3.4. Generator controls in Spaces

**ФАКТ**
В docs по Spaces Image Generator node подтверждены следующие элементы управления:
- aspect ratio;
- resolution;
- number of images / generations;
- seed;
- Smart Prompt;
- Negative Prompt;
- Color Palette;
- Guidance Scale.

### 3.5. Batch / output inconsistency across surfaces

**ФАКТ**
- В обычном Freepik AI Image Generator docs встречается описание **1–4 images per prompt**.
- В docs по Spaces Image Generator node встречается описание **1–10 generations**.

**Вывод**
- Это означает, что разные интерфейсные поверхности Freepik могут иметь разные batch/output rules.
- Нельзя автоматически переносить лимит из одной поверхности на другую без проверки.

### 3.6. Resolution and upscale

**ФАКТ**
- В Spaces docs для image nodes описаны режимы генерации и обработки, связанные с 1K / 2K / 4K resolution surfaces.
- Upscaler имеет как минимум режимы **Precision** и **Creative**.
- Precision ориентирован на faithful scaling, product-like visuals, photographs и outputs, где важно не сломать исходную структуру.

### 3.7. Pipeline impact on prompt design

**ФАКТ**
- Spaces как node-based environment способствует разнесению логики на шаги и снижает необходимость в одном сверхнагруженном prompt.
- Это делает оправданным разделение fixed instructions, variable slots и stage-specific prompts.

---

## 4. Reference handling: confirmed / probable / unknown

### 4.1. Confirmed

**ФАКТ**
- Freepik AI Image Generator и Spaces Image Generator поддерживают text + image reference workflows.
- В official Nano Banana Pro use-cases material есть практический совет: **использовать не больше 3 image references для лучшего результата**.
- Этот тезис выглядит как operational recommendation, а не как hard technical limit.

**ФАКТ**
- В docs по Spaces прямо сказано, что лимит reference images **depends on model**.
- Следовательно, нельзя честно объявлять единый глобальный лимит refs для всех моделей и всех поверхностей.

**ФАКТ**
- В official style/object-related docs Freepik рекомендует чистые, focused, high-quality reference inputs и предупреждает о переносе unwanted elements из грязных источников.

**ФАКТ**
- В Google official image generation guidance подтверждается принцип multi-image prompting с явным role mapping для каждой картинки и явным перечислением того, что должно быть сохранено без изменений.

### 4.2. Probable

**ПРЕДПОЛОЖЕНИЕ**
Для apparel-critical workflows лучшая подача refs — разделение по ролям:
- overview / identity;
- hoodie structure;
- pants structure;
- detail crops;
- fit anchor;
- person anchor;
- location / style anchor.

Это напрямую согласуется с:
- official Google multi-image prompting guidance;
- official Freepik logic around clean references and stronger input discipline;
- практикой высокоточных apparel tasks.

**ПРЕДПОЛОЖЕНИЕ**
Для задач с высокой точностью лучше не перегружать один critical step большим количеством refs, даже если UI технически позволяет больше.

### 4.3. Unknown

**НЕИЗВЕСТНО**
- Точный max refs для **Nano Banana Pro** внутри обычного Freepik AI Image Generator.
- Точный max refs для **Nano Banana Pro** внутри Spaces Image Generator node.
- Совпадает ли ref cap в generate surface и edit surface.
- Совпадает ли поведение Nano Banana Pro внутри Freepik с поведением Gemini 3 Pro Image Preview в официальном Google API surface.
- Есть ли дополнительные model-specific ограничения при сочетании direct refs со Style / Objects / Characters.

---

## 5. Prompting patterns: confirmed / strong practice / uncertain

### 5.1. Confirmed

**ФАКТ**
Google official guidance для современных image models рекомендует:
- быть hyper-specific;
- давать context and intent;
- использовать step-by-step instructions для сложных задач;
- делать small iterative edits вместо одного гигантского запроса;
- использовать semantic negative prompts;
- управлять кадром через camera / lens / lighting language;
- в multi-image tasks явно писать, какую роль играет каждая reference image.

**ФАКТ**
Для transfer-задач official Google examples используют формулировки вида:
- взять объект / одежду из одной картинки;
- перенести на человека / сцену из другой картинки;
- перечислить детали, которые должны остаться completely unchanged.

**ФАКТ**
Google отдельно подчёркивает, что для high-fidelity preservation нужно явно перечислять критические детали, иначе модель с большей вероятностью их переинтерпретирует.

**ФАКТ**
Для text-in-image Google указывает, что small text и long paragraphs остаются более рискованной зоной даже у сильных моделей.

### 5.2. Strong practice

**ПРЕДПОЛОЖЕНИЕ**
Для Nano Banana Pro apparel tasks наиболее сильный prompt pattern выглядит так:
1. Task
2. Current stage
3. Reference role mapping
4. Preserve exactly
5. Change only
6. Camera / light / background
7. Output role
8. Failure conditions / QC intent

Этот формат хорошо согласуется с:
- official Google prompting guidance;
- Freepik Spaces node logic;
- официальным акцентом Freepik на control, precise rendering и structured use cases.

### 5.3. Uncertain

**НЕИЗВЕСТНО**
- Насколько сильно Smart Prompt внутри текущего Freepik UI модифицирует original prompt именно для Nano Banana Pro.
- Есть ли у Nano Banana Pro внутри Freepik скрытые surface-specific prompt optimizations, которые не отражены в docs.
- Насколько Guidance Scale и Negative Prompt одинаково важны для разных типов NBP-задач внутри конкретного интерфейса.

---

## 6. Edit workflow rules

### 6.1. Where edit-first is stronger

**ФАКТ**
- Freepik Image Editor поддерживает такие сценарии, как mask-based edits, local retouch, include image и guided modifications.
- Это делает edit-first сильным режимом, когда уже есть хороший base image и нужно менять не всё изображение, а только контролируемые зоны.

**Практическое правило**
- Использовать **edit-first**, когда:
  - есть хороший stable base frame;
  - нужно локально исправить детали;
  - нужно скорректировать фон, часть одежды, мелкие артефакты, локальные несоответствия;
  - нельзя допускать полную перестройку сцены.

### 6.2. Where generate-first is stronger

**ФАКТ**
- AI Image Generator и Spaces Image Generator предназначены для generation-first и exploration-first сценариев.

**Практическое правило**
- Использовать **generate-first**, когда:
  - нужен initial garment lock;
  - нужен перебор композиции;
  - нужно быстро получить shortlist candidate set;
  - исходника нет или исходник слабый;
  - требуется сразу несколько controlled variants.

### 6.3. When multi-step process is justified

**ФАКТ**
- Official Google guidance рекомендует iterative refinement и step-by-step workflows для сложных, насыщенных ограничениями задач.

**Практическое правило**
Для apparel high-fidelity workflow multi-step process — базовый режим, а не исключение.

### 6.4. Recommended stage split

**ПРЕДПОЛОЖЕНИЕ, сильное**
Наиболее устойчивое разделение для проекта:
1. garment lock
2. mannequin fit
3. person transfer
4. location compose
5. final local fixes / detail recovery

Причина:
- снижается simultaneous constraint load;
- уменьшается риск redesign;
- проще контролировать failure modes по шагам;
- логика совпадает с iterative guidance и node-based design.

---

## 7. SHOT recommendations

### 7.1. Core rule

Для одного критичного кадра основной принцип:
- **один dominant goal на один шаг**.

### 7.2. Safe reference policy for SHOT

**Практическое правило**
Для критичных apparel steps использовать по умолчанию:
- 2–3 core refs;
- до 4 refs только если UI это реально позволяет и если каждая картинка имеет отдельную роль.

### 7.3. Reference role mapping

Рекомендуемая role schema:
- **Reference A** — person / body proportions / pose
- **Reference B** — hoodie identity / construction
- **Reference C** — pants identity / structure / details
- **Reference D** — mandatory detail crop / fit anchor / color anchor

### 7.4. Required prompt blocks

Для SHOT-задач в prompt желательно всегда иметь:
- **Task**
- **Stage**
- **Use Reference X for ...**
- **Preserve exactly**
- **Change only**
- **Do not redesign / simplify / restyle / invent**
- **Camera / lighting / background**
- **Output role**

### 7.5. SHOT prompt scaffold

```text
Task: create a realistic commercial apparel image
Stage: garment lock / mannequin fit / person transfer / location compose

Use Reference A for body proportions and pose.
Use Reference B for hoodie identity and construction.
Use Reference C for pants identity and detail fidelity.
Use Reference D for mandatory detail preservation.

Preserve exactly:
- fabric color and melange
- logo placement
- zipper construction and pullers
- seam lines and panel structure
- black trim placement
- cuff and hem shape
- hood volume
- pants taper and fit

Change only:
- [pose / background / crop / camera / environment]

Do not redesign, simplify, stylize, or invent missing garment details.

Camera:
- [front / 3/4 / full-body / detail]
Lighting:
- [soft studio light / diffused daylight / neutral commercial lighting]
Output role:
- [hero / fit demo / detail frame / shortlist candidate]
```

### 7.6. SHOT operational rule

Для garment-critical first pass не стоит одновременно требовать:
- точнейшее сохранение SKU;
- новую позу;
- нового человека;
- сложную атмосферную сцену;
- сложный свет;
- сильную стилизацию.

Лучше раскладывать это на шаги.

---

## 8. PIPE recommendations

### 8.1. Recommended Spaces pipeline logic

Рекомендуемый порядок для reusable pipeline:
1. Media refs intake
2. Text node: fixed instructions
3. Text / Assistant node: variable brief
4. Image Generator: candidate generation
5. Variations or branch split
6. Upscaler Precision on selected winners
7. Image Editor only near the end
8. Export / shortlist routing

### 8.2. Fixed vs variable

#### Fixed
- invariant block;
- anti-redesign rule;
- stage naming;
- QC logic;
- baseline commercial style;
- output discipline.

#### Variable
- color variant;
- person / mannequin / body type;
- background / location;
- crop;
- angle;
- prompt variables for scene use;
- shortlist test label.

### 8.3. Why this helps

**ФАКТ + operational implication**
- Spaces designed for reusable workflows naturally supports fixed/variable separation.
- Это снижает prompt drift и повышает воспроизводимость.

### 8.4. Resolution policy

**Практическое правило**
- Exploration / shortlist: 1K or 2K surface, если доступно.
- Final candidate: 2K or 4K.
- Fidelity-first finishing: prefer **Upscaler Precision** over Creative.

### 8.5. Editing placement in pipeline

**Практическое правило**
- Не ставить Image Editor слишком рано, если результат потом должен идти дальше по обычной нодовой цепочке.
- Edit удобно использовать как near-final correction step.

---

## 9. Known failure patterns

### 9.1. Officially grounded failure risks

**ФАКТ**
- Слишком много нюансных изменений в одном запросе ухудшают шанс на точное первое попадание.
- Неявные роли references ухудшают control в multi-image задачах.
- Small text и long text remain unreliable.
- Dirty refs переносят unwanted visual baggage.
- Terminal nature of Image Editor может ломать наивно спроектированный downstream pipeline.

### 9.2. Strong practical failure patterns for apparel

**ПРЕДПОЛОЖЕНИЕ**
Наиболее частые провалы в apparel-critical workflows:
- logo drift;
- seam loss;
- melange loss;
- zipper / puller drift;
- trim mismatch;
- cuff / hem drift;
- fit drift;
- hood volume drift;
- over-stylization;
- product dominance loss из-за позы, лица, фона или атмосферы.

### 9.3. Structural anti-patterns

**ПРЕДПОЛОЖЕНИЕ**
Сильные anti-patterns:
- просить слишком много трансформаций в одном первом запросе;
- использовать один collage / triptych как единственный truth source для micro-details;
- смешивать garment lock и location compose на первом шаге;
- не писать explicit preserve-exactly block;
- не фиксировать change-only block;
- делать большой batch там, где нужна максимальная точность, а не shortlist speed.

---

## 10. Limits and unknowns

**НЕИЗВЕСТНО**
- exact ref cap for Nano Banana Pro in Freepik AI Image Generator;
- exact ref cap for Nano Banana Pro in Spaces Image Generator;
- exact ref cap for Nano Banana Pro in edit-related surfaces;
- равенство или неравенство model behavior между Google API surface и Freepik UI surface;
- полный список model-specific controls, реально доступных именно в вашем аккаунте;
- наличие / отсутствие certain nodes и split-output behaviors в вашем тарифе и rollout-состоянии;
- точная совместимость Nano Banana Pro с custom style + object + character + direct refs в одном шаге;
- одинаково ли работают 1K / 2K / 4K surfaces для всех NBP сценариев.

### Important documented mismatches

**ФАКТ**
Есть как минимум несколько областей, где нужно быть осторожным:
- standalone Image Generator и Spaces node docs описывают разные batch/output ranges;
- model page и workflow docs могут по-разному описывать resolution surfaces;
- docs говорят, что refs depend on model, но не всегда дают NBP-specific exact number.

---

## 11. Practical rules for our project

### 11.1. Default operating assumptions

**Рабочее правило**
Пока UI не верифицирован вручную, для critical apparel steps использовать safe zone:
- **2–3 references by default**;
- **до 4** — только если интерфейс это подтверждает и если ref roles не смешаны.

### 11.2. Reference pack discipline

Использовать отдельные пакеты:
- overview
- hoodie
- pants
- detail crops
- color anchor
- fit anchor
- person anchor
- location anchor

### 11.3. Apparel-first logic

Для задач с высокой SKU-важностью:
- first pass без сложной lifestyle-среды;
- neutral or controlled lighting;
- без лишней драмы по ракурсу;
- без text overlays;
- без сильной декоративной стилизации.

### 11.4. Correction logic

- сначала выбрать stable winner;
- затем upscale with Precision;
- затем локальный repair/edit;
- не пытаться каждый раз заново генерировать весь финал, если проблема локальная.

### 11.5. Mandatory prompt discipline

В каждом сильном prompt package должны быть:
- reference role mapping;
- preserve exactly;
- change only;
- anti-redesign instruction;
- output role;
- QC focus.

### 11.6. Stage separation rule

Не смешивать в одном первом запросе:
- garment lock;
- person identity transfer;
- atmospheric location compose;
- final polish.

Сначала стабилизировать объект, потом посадку, потом перенос, потом среду.

---

## 12. Короткий operational checklist

1. Подтвердить интерфейсную поверхность: Generator / Spaces / Editor.
2. Подтвердить stage: garment lock / fit / transfer / compose / fix.
3. Выбрать 2–3 основных refs.
4. Назначить роль каждому ref.
5. Выписать garment invariants.
6. Выписать change-only block.
7. Задать camera / crop / light явно.
8. Использовать малый batch для точной задачи.
9. Отобрать одного winner.
10. Довести winner через Precision upscale или локальный edit.
11. Зафиксировать fail reason, если произошёл drift.
12. Сохранять prompt version, ref version и QC notes.

---

## 13. Source map with priorities

### Priority 1 — Official Freepik layer

1. Freepik AI image models pages
2. Freepik AI Image Generator docs
3. Freepik Spaces docs
4. Freepik nodes / connectors docs
5. Freepik Nano Banana Pro launch / blog / use-cases materials
6. Freepik Style docs
7. Freepik Custom Objects / Characters docs
8. Freepik Image Editor docs
9. Freepik image credits / resolution docs

### Priority 2 — Official Google / Gemini layer

1. Google Gemini image generation docs
2. Google blog / release materials for Gemini 3 Pro Image Preview / Nano Banana Pro
3. Official prompting guidance for multi-image composition and structured instruction following

### Priority 3 — Community layer

Use only for:
- latency notes;
- service instability reports;
- anecdotal operational observations;
- only with explicit label that this is not official truth and must be validated.

---

## 14. Recommended structure for future project file

```text
# RESEARCH_NANO_BANANA_PRO_PROMPTING_AND_REFERENCES

## 1. Scope
## 2. Officially confirmed facts
### 2.1 Nano Banana Pro in Freepik
### 2.2 Freepik Spaces facts
### 2.3 Official doc mismatches
## 3. Reference handling
### 3.1 Confirmed
### 3.2 Strong practice
### 3.3 Unknown
## 4. Prompting patterns
### 4.1 Confirmed
### 4.2 Strong practice
### 4.3 Uncertain
## 5. Edit workflow rules
## 6. SHOT recommendations
## 7. PIPE recommendations
## 8. Known failure patterns
## 9. Limits and unknowns
## 10. Practical rules for this project
## 11. Operational checklist
## 12. What to verify manually in UI
## 13. Source map with priorities
## 14. Freshness / change note
```

---

## 15. House rules draft for future USER_NANO_BANANA_PRO_FREEPIK_PLAYBOOK.md

```text
## Scope
- Which Freepik surfaces we actually use
- Which tasks are done in Generator
- Which tasks are done in Spaces
- Which tasks are done in Editor

## Confirmed UI facts
- Actual max refs by surface
- Actual batch sizes by surface
- Available aspect ratios
- Available resolutions
- Which controls appear for Nano Banana Pro

## Safe reference policy
- Default refs count for critical apparel steps
- When extra refs are allowed
- When collage is forbidden

## Reference taxonomy
- overview
- hoodie
- pants
- detail crops
- color anchor
- fit anchor
- person anchor
- location anchor

## Stage routing
- garment lock
- mannequin fit
- person transfer
- location compose
- local repair / polish

## Prompt contract
- Task
- Stage
- Reference role mapping
- Preserve exactly
- Change only
- Camera / light / background
- Output role
- QC focus

## Failure definitions
- logo drift
- seam loss
- melange loss
- zipper drift
- trim mismatch
- cuff/hem drift
- fit drift
- over-stylization

## Preferred production settings
- exploration resolution
- final resolution
- upscaler mode
- preferred batch size
- when edit-first is preferred

## Logging
- prompt version
- refs version
- winner / reject
- fail reason
- notes
```

---

## 16. What to verify manually in UI

### 16.1. Nano Banana Pro ref limits

Проверить отдельно для:
- AI Image Generator
- Spaces Image Generator
- Image Editor
- Retouch / Include Image-like flows

### 16.2. Batch / output limits

Проверить:
- сколько outputs реально даёт обычный Generator для Nano Banana Pro;
- сколько outputs реально даёт Spaces Image Generator node для Nano Banana Pro.

### 16.3. Resolution reality

Проверить:
- есть ли у Nano Banana Pro реально 1K / 2K / 4K в ваших surfaces;
- одинаковы ли доступные resolution options в Generator и Spaces.

### 16.4. Control panel availability

Проверить наличие и поведение:
- Seed
- Smart Prompt
- Negative Prompt
- Guidance Scale
- Color Palette

### 16.5. Node availability in your account

Проверить наличие:
- Variations
- Split Output
- Camera Angle / camera-related nodes
- Assistant branching behavior
- collaboration features if relevant

### 16.6. Fidelity tests

Сделать короткие эмпирические тесты:
- 2 refs vs 3 refs vs 4 refs
- garment lock only
- garment + person transfer
- stable base + edit-first micro-fix

### 16.7. Export behavior

Проверить:
- naming of outputs;
- history behavior;
- как edited result возвращается или не возвращается в дальнейший workflow.

### 16.8. Cost / credit behavior

Проверить:
- когда 1K / 2K unlimited or not;
- когда 4K consumes credits;
- одинаково ли это между Generator и Spaces.

### 16.9. Style / Object / Character interoperability

Проверить, можно ли в реальном UI сочетать:
- Nano Banana Pro
- custom style
- custom object
- custom character
- direct image refs

### 16.10. Latency / reliability

Проверить:
- скорость 1 image vs multi-image run;
- разницу по latency между Generator и Spaces;
- разницу по latency между standard and high-resolution runs.

---

## 17. Freshness note

Этот файл должен считаться **high-freshness research asset**.

Причины:
- Freepik docs, UI surfaces и rollout behaviors меняются;
- model-specific limits и controls могут меняться;
- различия между Generator, Spaces и Editor могут обновляться без сохранения старой интерфейсной логики.

Поэтому:
- точные UI facts лучше периодически подтверждать вручную;
- эмпирику пользователя нужно хранить отдельно и обновлять регулярно;
- при противоречии между старым research и текущим UI приоритет у текущего UI и свежих official docs.
