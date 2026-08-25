# PATTERN — MASTER + CURRENT SHOT

**Status:** CANDIDATE / high-priority for P2 and P5

## Concept

Separate stable continuity/world/reference instructions from the local intent of one photograph.

Conceptual topology:

```text
VISUAL SOURCES ─┐
MASTER ─────────┼─> IMAGE GENERATION
CURRENT SHOT ───┘
```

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

Recent production experience suggests this pattern has produced comparatively useful results. Formal OBS records have not yet been captured in vNext. Therefore this file is not an OPERATIONAL_RULE yet.

## Required tests
- monolithic prompt vs split MASTER + SHOT;
- exact same refs and output settings;
- continuity score;
- SKU fidelity score;
- photographic quality score;
- diversity/control score.
