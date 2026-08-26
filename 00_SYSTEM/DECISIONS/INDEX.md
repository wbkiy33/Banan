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

## Historical namespace migration
Under `DEC-20260826-010`, the former lowercase decision files were moved here. One old record used `DEC-20260825-003`, which collided with an already existing canonical decision ID. It is preserved explicitly as:
`HISTORICAL-DEC-20260825-003-model-agnostic-repo-current-stack-specific.md`

Do not treat that historical collision record as a second current canonical `DEC-20260825-003`.
