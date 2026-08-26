# PATTERN — MASTER + SHOT COMPOSITION

**Status:** ACTIVE CANDIDATE / high-priority for P2 and P5

## Concept

Separate stable continuity/world/reference instructions from the local intent of one photograph.

The semantic split remains:

```text
VISUAL SOURCES + STABLE MASTER + CURRENT SHOT INTENT -> IMAGE GENERATION
```

## Accepted Magnific Spaces integration architecture

Per `DEC-20260826-003`, the ordinary one-generator topology is:

```text
MASTER Text
      │
      │ one actual resolved @mention inside Image Generator Prompt field
      ▼
Image Generator local Prompt:

@MASTER

КАДР
<current shot written directly here>

Visual reference images ──> Image Generator / Reference
```

A separate `CURRENT_SHOT` Text node is no longer required for the active ordinary one-generator candidate.

Why:
- Image Generator has a local Prompt field supporting `@mentions`;
- the stable MASTER can be included once through a resolved mention;
- shot text is authored where generation is triggered;
- stable and variable instructions remain separated;
- the topology does not depend on undocumented additive merge behavior between a connected Prompt input and simultaneous local card text.

## Active MASTER

`06_PATTERNS/MASTER_CONTINUOUS_ON_LOCATION_V1_2_GENERATOR_SHOT_CANDIDATE.md`

The MASTER contains:
- source role mapping;
- persistent identity/body/outfit/location state;
- continuity rules;
- allowed shot-variable classes;
- fixed-state precedence;
- photographic realism/QC constraints.

The MASTER does **not** contain:
- a CURRENT_SHOT reference role;
- a CURRENT_SHOT Text-node dependency;
- repeated `@CURRENT_SHOT` mentions;
- the actual per-shot request.

## Shot responsibilities

The generator-local text after `@MASTER` defines:
- shot purpose;
- pose/action;
- expression/gaze;
- camera position/view;
- crop/framing;
- exact position/moment;
- intentionally variable photographic properties allowed by MASTER.

## Historical topology A — separate CURRENT_SHOT Text

```text
CURRENT_SHOT Text
        │ resolved @mention
        ▼
MASTER Text
        │ Text output
        ▼
Image Generator / Prompt
```

This topology remains useful as a matched comparison condition because `OBS-20260826-003` reports intermittent production success with the earlier MASTER + CURRENT_SHOT concept. It is not the current ordinary one-generator integration architecture.

## Important non-candidate

Do **not** currently assume this topology is additive:

```text
MASTER Text -> Image Generator Prompt port
PLUS
SHOT typed simultaneously in Image Generator local Prompt field
```

Current reviewed Magnific documentation does not specify whether those two prompt sources merge, override, or otherwise interact.

## Evidence status

- `OBS-20260826-003`: earlier separate MASTER + CURRENT_SHOT approach intermittently produced useful results; exact success rate/causal mechanism UNKNOWN.
- `OBS-20260826-005`: current Image Generator exposes a local prompt field and user proposed local shot authoring.
- `DEC-20260826-003`: generator-local shot composition accepted as the current workflow architecture to test.

No image-quality promotion has occurred.

## Next useful comparison

After exact Nano Banana Pro Spaces settings/reference inputs are frozen, compare the active v1.2 generator-local topology with the historical separate-CURRENT_SHOT topology using:
- identical visual references;
- semantically matched MASTER rules;
- identical shot instruction;
- identical available generation settings;
- identity, garment/SKU, location, shot-compliance and photographic-quality QC.
