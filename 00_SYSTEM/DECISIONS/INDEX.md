# DECISIONS — CANONICAL NAMESPACE

**Canonical path:** `00_SYSTEM/DECISIONS/`

All durable system decision records belong under this uppercase namespace. Do not create or route to `00_SYSTEM/decisions/`.

## Decision creation boundary
Create a system DEC only for durable changes in:
- project scope;
- evidence/authority model;
- workflow architecture;
- reference policy;
- prompt/runtime contract with reusable architectural effect;
- supported model/surface;
- QC/promotion criteria.

Ordinary case-specific requirements, prompt wording revisions, reference-view corrections and current asset truth belong in `cases/<CASE_ID>/` plus Git history, not in system decisions.

## Current controlling lineage
For current execution, do **not** infer authority from an old decision merely because its original status was `accepted`.

The current high-level control chain is:
- `DEC-20260826-010` — hot-layer compression / single-owner current state;
- `DEC-20260827-011` — repository knowledge vs reusable contract vs runtime prompt boundary;
- `DEC-20260827-012` — current SCHEME-002 persistent-truth + shot-state architecture;
- `DEC-20260827-013` — current composite CHARACTER representation (`FACE + BODY + IDENTITY`);
- `DEC-20260827-014` — minimum-sufficient physical splitting, consolidated `PRODUCT_SPEC`, conditional per-reference role mapping, prompt-language neutrality.

Current case truth still comes from `cases/<CASE_ID>/CASE.md`, not from decisions.

## Explicitly superseded older workflow realizations
These remain provenance and must not be reconstructed as current defaults:
- `DEC-20260826-003` — stable MASTER + generator-local shot topology;
- `DEC-20260826-005` — trousers MASTER v1.3;
- `DEC-20260826-006` — three-trouser-reference MASTER v1.4;
- `DEC-20260826-007` — five-role SCHEME-002 realization;
- `DEC-20260826-009` — single-triptych physical CHARACTER realization.

`DEC-20260826-008` remains relevant at the higher level that PRODUCT is a persistent semantic authority built from temporary preparation inputs, but its exact physical product format remains subject to the current PRODUCT workstream and case truth.

Under `DEC-20260827-014`, conceptual PRODUCT subdimensions, multiple images or multiple textual facts do not automatically imply separate physical controls. `PRODUCT_TARGET + PRODUCT_CLARIFICATIONS` is not a current default interface; one `PRODUCT_SPEC` is the current text-side candidate unless a split has a concrete functional/evidence reason.

## Historical namespace migration
Under `DEC-20260826-010`, the former lowercase decision files were moved here. One old record used `DEC-20260825-003`, which collided with an already existing canonical decision ID. It is preserved explicitly as:
`HISTORICAL-DEC-20260825-003-model-agnostic-repo-current-stack-specific.md`

Do not treat that historical collision record as a second current canonical `DEC-20260825-003`.
