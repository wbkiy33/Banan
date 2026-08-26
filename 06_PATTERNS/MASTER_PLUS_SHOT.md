# PATTERN — MASTER + CURRENT SHOT

**Status:** CANDIDATE / high-priority for P2 and P5; surface-integration blocker active

## Concept

Separate stable continuity/world/reference instructions from the local intent of one photograph.

Conceptual semantic topology:

```text
VISUAL SOURCES ─┐
MASTER ─────────┼─> IMAGE GENERATION
CURRENT SHOT ───┘
```

This diagram is semantic only. It is **not** a validated Magnific Spaces wiring diagram.

## Current Magnific Spaces engineering candidate

Based on current official Magnific Spaces documentation, the best-grounded physical/dynamic topology is presently:

```text
Creation: BASE ───────────────┐
Creation: MODEL_ID ───────────┼──> Image Generator / Reference
Creation: LOCATION ───────────┘

Text: CURRENT_SHOT ── resolved dynamic @mention ──> Text: MASTER
                                                      │
                                                      └──> Image Generator / Prompt
```

Why this is only a candidate:
- Text is documented as a source node with no input ports;
- dynamic `@mentions` of node outputs are documented;
- Image Generator Prompt normally accepts one Text connection;
- visual references use a separate multiple-image `Reference` input;
- node-name/mention binding scope under rename/duplicate/Page/Space operations is not yet characterized.

See `03_RESEARCH/MAGNIFIC_SPACES_FOUNDATION_TEXT_REFERENCES_IMAGE_GENERATOR.md` and `DEC-20260826-001`.

## MASTER candidate responsibilities
- source role mapping;
- persistent identities;
- persistent garment truth;
- continuity properties;
- allowed vs forbidden reinterpretation;
- photographic realism/capture constraints that should persist.

## CURRENT SHOT candidate responsibilities
- shot purpose;
- pose/action;
- view/camera position;
- crop/framing;
- gaze/expression;
- local moment and only intentionally variable shot properties.

## Evidence status

`OBS-20260826-003` is the first direct current P2 observation: the user reports that a concrete three-reference `MASTER + CURRENT_SHOT` implementation has at least intermittently begun producing needed results. Exact success rate and causal explanation remain UNKNOWN.

`OBS-20260826-004` establishes that current production is exclusively in Magnific Spaces and raises node-name/binding semantics as a possible higher-order confounder.

This pattern is therefore still **candidate**, not an OPERATIONAL_RULE.

Exact original prompt is preserved in `02_EMPIRICAL/USER_OBSERVATIONS.md` under `OBS-20260826-003`.

A minimally corrected analytical candidate is stored in:
- `06_PATTERNS/MASTER_CONTINUOUS_ON_LOCATION_V1_1_CANDIDATE.md`

The v1.1 candidate does not supersede the original on evidence grounds. Its final placeholder `[connect separate CURRENT_SHOT text node here]` must **not** be treated as a validated integration instruction. Actual resolved `@mention` behavior and namespace scope are being tested first.

## Required tests — order matters

### Foundation first
- `MS-BIND-001..008` from the Magnific foundation research record;
- exact current Nano Banana Pro model feature tags/settings;
- Reference-port vs text-mention semantics where necessary.

### Prompt/model tests only after foundation
- original supplied MASTER vs minimally corrected v1.1;
- monolithic prompt vs split MASTER + SHOT;
- exact same refs and output settings;
- continuity score;
- SKU fidelity score;
- photographic quality score;
- diversity/control score;
- separate identity/body/outfit/location/shot-compliance QC.
