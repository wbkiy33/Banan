# SOURCE_INDEX — ROUTER

**Updated:** 2026-08-26  
**Role:** routing table only. This file does not own current state, case truth, decision summaries, experiment backlog or prompt history.

## Startup
Read only:
1. `01_ROADMAP/PROGRESS.md` — phase/gate owner.
2. `runtime/PROJECT_CARD.md` — compact current project state.
3. `runtime/SOURCE_INDEX.md` — this router.

## Current production case
For current apparel/product/person requirements:
- `cases/FASHION_CASE_001/CASE.md`

Do not infer current case truth from old prompt candidates, historical decisions or deprecated runtime snapshots.

## Reusable scheme design
Only when designing/revising a reusable scheme:
- `06_PATTERNS/active/SCHEME_DESIGN_CONSTRAINTS.md`
- `06_PATTERNS/active/UNIVERSAL_SCHEME_WORKING_SET.md`
- the active MASTER explicitly linked there.

Historical/superseded prompt candidates in `06_PATTERNS/` are cold provenance unless a comparison/audit requires them.

## Empirical intake
When the user reports actual production behavior or outcomes:
- `00_SYSTEM/WORKING_PROTOCOL.md`
- `02_EMPIRICAL/`

Case requirements are not model-behavior observations; keep them in the case layer.

## External research
When current Magnific Spaces / Nano Banana Pro / UI facts are needed:
- `00_SYSTEM/AUTHORITY_AND_EVIDENCE.md`
- `00_SYSTEM/WORKING_PROTOCOL.md`
- `03_RESEARCH/SOURCE_REGISTRY.md`
- task-specific research files only.

## Experiments
When designing or recording controlled tests:
- `04_EXPERIMENTS/EXPERIMENT_PROTOCOL.md`
- the relevant experiment plan/result only.

## Promotion / durable rules
Only for synthesis or promotion:
- `00_SYSTEM/AUTHORITY_AND_EVIDENCE.md`
- `05_KNOWLEDGE/`
- relevant evidence/results.

## Governance / architecture change
Only when scope, authority, workflow architecture, reference policy, runtime/QC contract or promotion criteria change:
- `00_SYSTEM/CHANGE_CONTROL.md`
- `00_SYSTEM/DECISIONS/`
- `00_SYSTEM/REBUILD_PROTOCOL.md` when rebuild procedure itself is material.

## Roadmap detail
Read `01_ROADMAP/MASTER_PLAN.md` only when checking phase tasks/exit criteria or changing roadmap structure. `PROGRESS.md` alone owns current phase state.

## Legacy / migration
Never load by default. Use `legacy/` and `08_MIGRATION/` only for migration, provenance or audit tasks.

## Deprecated runtime snapshots
`runtime/CURRENT_RULES.md`, `runtime/KNOWN_UNKNOWNS.md`, `runtime/NEXT_PROJECT_HANDOFF.md`, `runtime/ACTIVE_WORK_CONSTRAINTS.md` and `runtime/UNIVERSAL_SCHEME_WORKING_SET.md` are not current-state owners after architecture compression. Follow their replacement pointers if encountered.
