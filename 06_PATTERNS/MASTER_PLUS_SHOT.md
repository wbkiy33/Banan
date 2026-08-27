# PATTERN — MASTER + SHOT COMPOSITION

**Status:** SUPERSEDED AS CURRENT DEFAULT / historical comparison pattern  
**Current replacement:** runtime compilation under `DEC-20260827-011` + SCHEME-002 v0.2 under `DEC-20260827-012`

> Retained as provenance for the earlier stable-MASTER + local-shot topology. Do not use this file to reconstruct current production architecture.

## Historical concept
Separate stable continuity/world/reference instructions from the local intent of one photograph:

```text
VISUAL SOURCES + STABLE MASTER + CURRENT SHOT INTENT -> IMAGE GENERATION
```

## Historical Magnific Spaces topology
At the time of `DEC-20260826-003`, the ordinary one-generator candidate was:

```text
MASTER Text
      │ resolved @mention
      ▼
Image Generator local Prompt:

@MASTER

КАДР
<current shot written directly here>

Visual reference images ──> Image Generator / Reference
```

A separate `CURRENT_SHOT` Text node was not required for that candidate.

This topology avoided relying on undocumented additive merge behavior between a connected Prompt input and simultaneous local card text.

## Historical MASTER responsibility
The then-active MASTER carried stable reference/continuity rules while the local generator text carried the per-shot request.

The historical MASTER did not contain a CURRENT_SHOT node dependency.

## Historical comparison topology
An older comparison used:

```text
CURRENT_SHOT Text
        │ resolved @mention
        ▼
MASTER Text
        │ Text output
        ▼
Image Generator / Prompt
```

It remains useful only if explicitly running a historical topology comparison.

## Still-valid exact-surface caution
Do not assume this undocumented topology is additive unless current Magnific evidence proves it:

```text
MASTER Text -> Image Generator Prompt port
PLUS
SHOT typed simultaneously in Image Generator local Prompt field
```

## Evidence status
The original MASTER + SHOT observations/topology were candidates, not image-quality operational rules.

Current architecture no longer requires one persistent MASTER. Current production should compile only the task-specific minimum sufficient runtime specification from active semantic authorities and current case truth.