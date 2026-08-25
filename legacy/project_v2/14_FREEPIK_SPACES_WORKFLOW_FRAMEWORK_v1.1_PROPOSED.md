# 14_FREEPIK_SPACES_WORKFLOW_FRAMEWORK

**Файл:** `14_FREEPIK_SPACES_WORKFLOW_FRAMEWORK.md`
**Версия:** v1.1-proposed
**Lifecycle:** active
**Authority:** authoritative

## 1. Scope

Этот файл фиксирует реальный воспроизводимый workflow пользователя в Freepik Spaces
для apparel-задач под Nano Banana Pro, с текущим приоритетом на tracksuit workflow.

## 2. Pipeline goal

Построить управляемый pipeline, который:
- сохраняет SKU-идентичность;
- отделяет fixed logic от variable slots;
- позволяет работать как в generate-first, так и в edit-first режиме;
- поддерживает single и triptych;
- встраивается в production flow:
  Spaces → export → split triptych → shortlist → Photoshop → costume folder → Figma.

## 3. Working mode
- Model: Nano Banana Pro
- Environment: Freepik Spaces
- Main contour: PIPE
- Priority: reproducibility over one-off creativity

## 4. Stage map
- S0 Intake
- S1 Reference normalization
- S2 Garment lock
- S3 Mannequin fit
- S4 Person transfer
- S5 Location compose
- S6 Variant generation
- S7 QC gate
- S8 Export routing

## 5. Node map
### N00_TASK_BRIEF
Role:
Inputs:
Output:
Fixed:
Variables:
QC:

### N01_REF_INTAKE
Role:
Inputs:
Output:
Fixed:
Variables:
QC:

### N02_REF_ROUTER
Role:
Inputs:
Output:
Fixed:
Variables:
QC:

### N03_REF_NORMALIZER
Role:
Inputs:
Output:
Fixed:
Variables:
QC:

### N04_PROMPT_SCHEMA
Role:
Inputs:
Output:
Fixed:
Variables:
QC:

### N05_IMAGE_GEN_LOCK
Role:
Inputs:
Output:
Fixed:
Variables:
QC:

### N06_QC_LOCK
Role:
Inputs:
Output:
Decision rules:
- keep
- reject
- refine

### N07_IMAGE_GEN_FIT
...

### N08_QC_FIT
...

### N09_IMAGE_GEN_PERSON
...

### N10_QC_PERSON
...

### N11_IMAGE_GEN_LOCATION
...

### N12_VARIANT_GEN
...

### N13_QC_VARIANTS
...

### N14_UPSCALE_OR_POLISH
...

### N15_EXPORT_ROUTER
...

### N16_POSTPROCESS_HANDOFF
...

## 6. Fixed rules
- Always keep garment identity
- No redesign of SKU
- Lock order is mandatory
- Each node must have explicit role, inputs, outputs, variables, QC
- Single output on lock-critical stages
- Triptych only for controlled exploration
- Approved output only moves to the next critical stage

## 7. Variable slots
### Core task vars
- task_type
- stage
- output_role
- generation_mode
- batch_mode

### Garment vars
- sku_id
- garment_color
- melange_level
- garment_invariants
- allowed_variations

### Fit vars
- mannequin_type
- fit_profile
- body_proportions

### Person vars
- person_type
- pose_family

### Scene vars
- location_type
- background_type
- lighting_style
- camera_angle
- crop_type

### Routing vars
- qc_threshold
- export_target
- postprocess_required

## 8. Prompt normalization rules

Каждый node-level prompt должен иметь:
1. Node role
2. Current stage
3. Input role mapping
4. Fixed instructions
5. Variable instructions
6. Failure conditions
7. Required output

Не писать:
- "same outfit"
- "make it stylish"
- "keep details"
без перечисления инвариантов и ролей refs.

### 8.1. Обязательное именование референсов в prompt

Для всех новых prompt-контрактов проекта использовать короткие имена референсов с обязательным префиксом `@`.

Базовый набор:
- `@OVERVIEW`
- `@HOODIE`
- `@PANTS`
- `@DETAILS`
- `@COLOR`
- `@FIT`

Разрешённые stage-specific имена:
- `@LOCK`
- `@PERSON`
- `@LOCATION`

### 8.2. Депрекейт старой схемы

Схема `Reference A / Reference B / Reference C / Reference D` считается устаревшей.

Её можно встретить в старых SHOT-черновиках, но для новых PIPE-узлов и новых готовых решений использовать её нельзя.

### 8.3. Что означает alias

- `@OVERVIEW` — общий силуэт, общая идентичность костюма, базовые пропорции.
- `@HOODIE` — конструкция худи и все upper-body garment details.
- `@PANTS` — конструкция брюк и все lower-body garment details.
- `@DETAILS` — критичные мелкие детали и проблемные зоны.
- `@COLOR` — контроль цвета и меланжа.
- `@FIT` — посадка на манекене или человеке.
- `@LOCK` — утверждённый output предыдущего garment lock stage.
- `@PERSON` — identity/person source.
- `@LOCATION` — space/location source.

### 8.4. Обязательный формат готового prompt-решения

Каждое готовое prompt-решение для пользователя должно выдаваться одним кодовым блоком в следующем порядке:

1. `# Название задачи` — на русском.
2. Подробное описание задачи — на русском, в виде markdown-цитаты и курсива.
3. Нумерованный список refs в формате `@ИМЯ — роль`.
4. Ниже — основной prompt на английском без дополнительного форматирования.

### 8.5. UI-параметры не дублировать в тексте prompt, если они уже задаются в node settings

Если в интерфейсе или ноде отдельно выставляются:
- aspect ratio;
- number of images;
- resolution;
- seed;
- guidance;
- negative prompt;

то не дублировать эти значения как жёсткие числовые требования внутри основного prompt без явной причины.

## 9. QC gates
### G1 Input QC
Checklist:
- refs complete?
- clean and annotated separated?
- overview / hoodie / pants / details / fit available?

### G2 Garment QC
Checklist:
- color
- melange
- logos
- zipper/puller
- seam lines
- black trim
- cuffs and hem
- hoodie volume
- pants taper

### G3 Fit QC
Checklist:
- shoulder line
- sleeve behavior
- hood behavior
- hoodie length
- pants fit
- knee area
- ankle opening

### G4 Person QC
Checklist:
- SKU unchanged?
- fit preserved?
- face/pose not dominating product?

### G5 Location QC
Checklist:
- environment supports product?
- no detail loss?
- no color cast?

### G6 Variant QC
Checklist:
- only allowed variables changed?
- enough differentiation?
- shortlist-worthy?

## 10. Output routing
### Reject
Conditions:

### Refine in Spaces
Conditions:

### Shortlist
Conditions:

### Photoshop
Conditions:

### Costume folder
Conditions:

### Figma
Conditions:

## 11. Triptych policy
Use triptych for:
- variant exploration
- pose comparison
- background comparison
- shortlist generation

Do not use triptych for:
- garment lock truth
- detail truth
- color anchor
- next-step critical reference
