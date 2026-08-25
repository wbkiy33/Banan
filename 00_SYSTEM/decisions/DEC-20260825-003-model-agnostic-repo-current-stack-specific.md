# DEC-20260825-003 — Repository name is model-agnostic; current operating scope is not

**Status:** accepted
**Date:** 2026-08-25

## Decision

Keep the repository conceptually capable of supporting future image-model domains, but do not generalize current rules beyond the active stack.

Current active stack:
- Freepik Spaces
- Nano Banana Pro
- apparel/high-fidelity production

## Rationale

The repository name `Banan` is intentionally provisional and broader than Nano Banana Pro. However premature cross-model abstraction would reduce precision and could contaminate model/surface-specific rules.

## Consequences

- current research, experiments and runtime must label exact model/surface scope;
- adding another model requires a separate change decision and likely model-specific knowledge/runtime modules;
- shared rules may only be extracted after evidence shows they are genuinely cross-model.
