# MASTER v1.1 — Magnific CURRENT_SHOT integration correction

**Status:** CANDIDATE integration correction; not validated for image quality  
**Date:** 2026-08-26  
**Exact surface:** Magnific Spaces  
**Base prompt:** `06_PATTERNS/MASTER_CONTINUOUS_ON_LOCATION_V1_1_CANDIDATE.md`

## Decision

Do **not** replace the v1.1 reference-role wording yet.

The only Magnific-specific change currently supported by direct UI evidence is the `CURRENT_SHOT` integration:
- keep `CURRENT_SHOT` as a separate Text node;
- inside the MASTER Text node insert a real UI-resolved `@mention` to that Text node;
- do not use the historical placeholder `[connect separate CURRENT_SHOT text node here]` in production.

The rest of v1.1 remains unchanged for now, including `@BASE`, `@MODEL_ID`, and `@LOCATION`, because current evidence has **not** established that those constructs are wrong or that they should be replaced by generic prose descriptions.

## Exact production-facing ending

In the actual MASTER Text node, the ending should be conceptually:

```text
## CURRENT_SHOT

@CURRENT_SHOT
```

where `@CURRENT_SHOT` is the actual purple Magnific mention token created by typing `@` and selecting the intended CURRENT_SHOT Text node. The literal characters alone are not treated as equivalent unless Magnific resolves them into the token.

## Why v1.2 is not promoted

`MASTER_CONTINUOUS_ON_LOCATION_V1_2_MAGNIFIC_SAFE_CANDIDATE.md` removed `@BASE`, `@MODEL_ID`, and `@LOCATION` pre-emptively. That change was analytically plausible but not supported by enough surface evidence. It is therefore a **premature branch** and must not supersede v1.1.

The next unresolved technical question is visual-reference role binding in Magnific Spaces / Nano Banana Pro. Until that is characterized, keep v1.1 reference semantics stable so later experiments do not change multiple independent variables at once.
