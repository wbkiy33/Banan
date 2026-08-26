# PATTERN — MASTER + SHOT COMPOSITION

**Status:** CANDIDATE / high-priority for P2 and P5

## Concept

Separate stable continuity/world/reference instructions from the local intent of one photograph.

The semantic split remains:

```text
VISUAL SOURCES + STABLE MASTER + CURRENT SHOT INTENT -> IMAGE GENERATION
```

The open question is the simplest technically clean Magnific Spaces composition surface.

## Current Magnific Spaces mechanics established

- Text is a source node and can be referenced dynamically with resolved `@mentions`.
- Image Generator has a local Prompt field that supports `@mentions`.
- Image Generator also exposes a Text `Prompt` input and a separate multiple-image `Reference` input.
- Official docs describe direct card prompt authoring **or** connected Text/Assistant prompt authoring, but current reviewed documentation does not specify additive merge behavior when both a Prompt connection and local card text are populated.

## Candidate topology A — separate CURRENT_SHOT Text

```text
CURRENT_SHOT Text
        │ resolved @mention
        ▼
MASTER Text
        │ Text output
        ▼
Image Generator / Prompt

Visual reference images ──> Image Generator / Reference
```

Advantages:
- CURRENT_SHOT is reusable/shareable across multiple downstream generators;
- stable and variable text are both explicit nodes;
- earlier current user workflow was based on this conceptual pattern.

Costs/risks:
- additional node and binding;
- repeated `@CURRENT_SHOT` mentions inside MASTER could unintentionally reference the same dynamic content multiple times if used literally as resolved mentions;
- more workflow surface to manage for a single-generator use case.

## Candidate topology B — generator-local shot with one `@MASTER` mention

Proposed in `DEC-20260826-003` after the user's current Image Generator screenshot showed the direct local prompt field.

```text
MASTER Text
      │
      │ one actual resolved @mention inside Image Generator Prompt field
      ▼
Image Generator local Prompt:

@MASTER

SHOT-SPECIFIC INSTRUCTIONS
<current shot written directly here>

Visual reference images ──> Image Generator / Reference
```

Advantages:
- no separate CURRENT_SHOT Text node for ordinary one-generator production;
- shot instructions are edited where generation is triggered;
- exactly one dynamic MASTER inclusion;
- stable vs variable separation remains intact;
- avoids relying on undocumented merge semantics between a connected Prompt source and simultaneous local prompt-card text.

Costs/risks:
- if the same shot must feed several generators, local duplication can create provenance/manual-sync problems;
- model-quality effect vs topology A is untested;
- local shot text must be captured in experiments for reproducibility.

## Important non-candidate

Do **not** currently assume this topology is additive:

```text
MASTER Text -> Image Generator Prompt port
PLUS
SHOT typed simultaneously in Image Generator local Prompt field
```

Current reviewed Magnific documentation does not specify whether those two prompt sources merge, override, or otherwise interact.

## MASTER responsibilities

- source role mapping;
- persistent identities;
- persistent garment truth;
- continuity properties;
- allowed vs forbidden reinterpretation;
- photographic realism/capture constraints that should persist.

## SHOT responsibilities

- shot purpose;
- pose/action;
- view/camera position;
- crop/framing;
- gaze/expression;
- exact position/moment;
- only intentionally variable photographic properties.

## Evidence status

`OBS-20260826-003`: the user's earlier role-separated MASTER + CURRENT_SHOT approach intermittently produced useful results; exact causal mechanism and success rate remain UNKNOWN.

`OBS-20260826-005`: the current Magnific Image Generator exposes a local prompt field; user proposes writing per-shot instructions there and dropping the separate CURRENT_SHOT node.

Both topology A and B remain candidates. Topology B is currently the simpler exact-surface engineering candidate for a single Image Generator, but it is not yet validated for image quality.

## Next useful comparison

After exact Nano Banana Pro Spaces settings/reference inputs are frozen, compare A vs B using:
- identical visual references;
- identical MASTER semantic text;
- identical shot instruction;
- identical available generation settings;
- identity, garment/SKU, location, shot-compliance and photographic-quality QC.
