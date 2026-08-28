# ENVIRONMENT VIEW CONTROL v0.1

**Status:** active candidate for current ENVIRONMENT tests; not yet empirically validated as optimal
**Scope:** scene-agnostic control of a new camera view from one arbitrary environment image in Magnific Spaces + Nano Banana Pro

## Purpose
Provide one exact operator/runtime contract for `SOURCE_VIEW -> TARGET_VIEW` without scene-specific descriptions and without free-form `TARGET VIEW` instructions.

## Physical topology

`SOURCE_VIEW (Image Reference) + VIEW_CONTROL (one Text/Prompt) -> Nano Banana Pro -> TARGET_VIEW`

No separate nodes are required for translation, rotation, FoV or frame.

## Input authority
`SOURCE_VIEW` is the current camera view and authoritative visual evidence for everything visibly established about the environment.

The task is to produce another view of the **same physical environment**, not a visually similar replacement.

## VIEW_CONTROL — operator contract
The operator supplies only the fields below. No free-form scene description is part of the normal interface.

```text
VIEW_CONTROL

TRANSLATION_X = -3|-2|-1|0|+1|+2|+3
TRANSLATION_Y = -3|-2|-1|0|+1|+2|+3
TRANSLATION_Z = -3|-2|-1|0|+1|+2|+3

YAW_DEG   = number
PITCH_DEG = number
ROLL_DEG  = number

FOV_DELTA = -3|-2|-1|0|+1|+2|+3

FRAME = SOURCE | 1:1 | 4:5 | 5:4 | 3:4 | 4:3 | 2:3 | 3:2 | 9:16 | 16:9
```

### Coordinate/sign convention
Relative to the current `SOURCE_VIEW` camera:
- `TRANSLATION_X`: negative = camera left; positive = camera right.
- `TRANSLATION_Y`: negative = camera down; positive = camera up.
- `TRANSLATION_Z`: negative = camera backward; positive = camera forward.
- `YAW_DEG`: negative = look left; positive = look right.
- `PITCH_DEG`: negative = look down; positive = look up.
- `ROLL_DEG`: negative = counter-clockwise; positive = clockwise.
- `FOV_DELTA`: negative = narrower FoV; positive = wider FoV.
- `0` means unchanged.

### Relative translation/FoV magnitude
An arbitrary single image does not provide metric calibration. Therefore translation and FoV use normalized operational levels rather than invented metres/focal lengths:
- `1` = small change;
- `2` = medium change;
- `3` = large/aggressive change.

These levels are intentionally relative. They are not claims of physical metres, focal lengths or world coordinates.

Rotation uses degree deltas because angular change has an interpretable relative meaning without metric scene scale.

## Compiler rule
The normalized operator values are **not sent to the model as unexplained numeric codes**. Compile them into one minimal natural-language prompt.

Always include:
1. source semantics — the input image is the current camera view of one coherent physical environment;
2. only the requested non-zero camera/FoV changes;
3. `all unspecified camera parameters remain unchanged`;
4. same-environment preservation invariant;
5. reconstruction rule for newly revealed unseen regions.

Do not enumerate scene contents unless a concrete observed failure later requires disambiguation.

## Fixed preservation/runtime core

```text
Используй входящее изображение как текущий вид камеры одного физически связного пространства.

Создай новый вид того же самого пространства, изменив только указанные параметры камеры. Все неуказанные параметры камеры оставь без изменений.

Сохрани визуально установленную входным изображением идентичность пространства, его геометрию, материалы, масштаб и пространственные отношения. Не заменяй пространство другим похожим местом и не изменяй его без необходимости.

Если изменение камеры открывает ранее невидимые области, восстанови только необходимое продолжение пространства максимально согласованно с доступными визуальными данными.

[COMPILED CAMERA CHANGES]
```

`[COMPILED CAMERA CHANGES]` is produced deterministically from the operator fields; it is not an operator free-text field.

## Deterministic compilation mapping
Examples of mapping rules:
- `TRANSLATION_X=-1` -> `Слегка перемести камеру влево.`
- `TRANSLATION_X=-2` -> `Умеренно перемести камеру влево.`
- `TRANSLATION_X=-3` -> `Значительно перемести камеру влево.`
- positive X -> same three magnitudes to the right.
- Y uses down/up with the same magnitude mapping.
- Z uses backward/forward with the same magnitude mapping.
- `YAW_DEG=+30` -> `Поверни направление камеры на 30 градусов вправо.`
- `YAW_DEG=-30` -> `Поверни направление камеры на 30 градусов влево.`
- PITCH uses down/up; ROLL uses counter-clockwise/clockwise.
- `FOV_DELTA=+1/+2/+3` -> slightly/moderately/significantly widen FoV.
- `FOV_DELTA=-1/-2/-3` -> slightly/moderately/significantly narrow FoV.
- zero-valued fields produce no change sentence.
- `FRAME=SOURCE` -> preserve source aspect/frame.
- another `FRAME` value -> use that output aspect ratio; prefer setting it in the Image Generator UI when the surface exposes an explicit aspect-ratio control rather than duplicating it in prose.

## Example — operator input

```text
TRANSLATION_X = -1
TRANSLATION_Y = 0
TRANSLATION_Z = -2
YAW_DEG = +20
PITCH_DEG = 0
ROLL_DEG = 0
FOV_DELTA = +1
FRAME = 4:5
```

Compiled camera delta:

```text
Слегка перемести камеру влево.
Умеренно перемести камеру назад.
Поверни направление камеры на 20 градусов вправо.
Слегка расширь угол обзора.
Формат результата 4:5.
```

## Invariants
- one arbitrary environment image must be sufficient to invoke the interface;
- normal operation is scene-agnostic;
- no scene-object names are required;
- no free-form target-view instruction is required;
- zero/unspecified dimensions remain unchanged;
- translation, rotation and FoV are different controls and must not be intentionally substituted for one another;
- generated unseen geometry remains inferred content, not factual source evidence;
- `TARGET_VIEW` is a derived view, not automatically persistent ENVIRONMENT truth.

## Calibration boundary
This v0.1 contract is **relative/un-calibrated**. Exact metric camera translation cannot be derived from one arbitrary image without additional scale/depth/calibration evidence.

If later production requires exact metres, camera coordinates or measured focal length, introduce a calibrated mode only after the necessary evidence/representation exists. Do not fake metric precision inside this contract.

## Current validation question
Does Nano Banana Pro reliably execute this fixed scene-agnostic contract across arbitrary environments while keeping translation, rotation and FoV meaningfully distinct and preserving the same environment?
