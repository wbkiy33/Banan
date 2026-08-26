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

`OBS-20260826-003` is the first direct current P2 observation: the user reports that a concrete three-reference `MASTER + CURRENT_SHOT` implementation has at least intermittently begun producing needed results. Exact success rate and causal explanation remain UNKNOWN.

This pattern is therefore still **candidate**, not an OPERATIONAL_RULE.

Exact original prompt is preserved in `02_EMPIRICAL/USER_OBSERVATIONS.md` under `OBS-20260826-003`.

A minimally corrected analytical candidate is stored in:
- `06_PATTERNS/MASTER_CONTINUOUS_ON_LOCATION_V1_1_CANDIDATE.md`

The v1.1 candidate does not supersede the original on evidence grounds; it should be compared against it under matched conditions.

## Required tests
- original supplied MASTER vs minimally corrected v1.1;
- monolithic prompt vs split MASTER + SHOT;
- exact same refs and output settings;
- continuity score;
- SKU fidelity score;
- photographic quality score;
- diversity/control score;
- separate identity/body/outfit/location/shot-compliance QC.
