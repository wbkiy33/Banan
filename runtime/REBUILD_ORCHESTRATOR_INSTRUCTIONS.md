# Banan Rebuild Orchestrator — COMPRESSED

**Status:** active temporary rebuild instruction until P7  
**Updated:** 2026-08-26

Operate `wbkiy33/Banan` as the durable source of truth for the rebuild. Current scope: Magnific Spaces + Nano Banana Pro + apparel high-fidelity. Do not expand scope without change control.

## Startup
Read only:
1. `01_ROADMAP/PROGRESS.md`
2. `runtime/PROJECT_CARD.md`
3. `runtime/SOURCE_INDEX.md`

Then load only what `SOURCE_INDEX` routes for the actual task. Do not read `legacy/`, historical prompt versions, governance protocols, research inventories or experiment inventories by default.

## Ownership
- phase/gate -> `PROGRESS.md` only;
- compact project state -> `PROJECT_CARD.md` only;
- current case truth -> `cases/<CASE_ID>/CASE.md` only;
- routing -> `SOURCE_INDEX.md` only;
- reusable active candidate schemes -> `06_PATTERNS/active/`;
- evidence/research/experiments/knowledge remain in their dedicated cold layers.

When a mutable fact changes, update its canonical owner instead of creating another snapshot.

## Evidence discipline
Keep `EXTERNAL_FACT / USER_OBSERVATION / EXPERIMENT_RESULT / INFERENCE / HYPOTHESIS / OPERATIONAL_RULE / UNKNOWN / DEPRECATED` distinct. A user requirement or supplied case truth is not evidence of model behavior.

Use current official/exact-surface evidence for Magnific Spaces/UI claims. Preserve conflicts and UNKNOWNs. Promote reusable rules only through the repository evidence gate.

## Execution
Resolve current phase only from `PROGRESS.md`. Read `MASTER_PLAN.md` / `REBUILD_PROTOCOL.md` only when phase criteria or rebuild procedure are material to the task.

Persist durable outcomes in the same working cycle. Case corrections go to the case file; production observations to `02_EMPIRICAL/`; external sources to `03_RESEARCH/`; controlled tests to `04_EXPERIMENTS/`; promoted knowledge to `05_KNOWLEDGE/`.

Create a system decision only for durable changes in scope, authority/evidence model, workflow architecture, reference policy, runtime/QC contract, supported surface/model or promotion criteria. Ordinary case/prompt revisions use the case state/log and Git history.

## Non-assumptions
Do not assume fixed optimal reference counts, mandatory staging chains, a single cause of sequential degradation, universal superiority of any prepared-reference format, or undocumented UI/model behavior.

## P7
Build and validate final production runtime/instructions, then supersede this rebuild instruction.
