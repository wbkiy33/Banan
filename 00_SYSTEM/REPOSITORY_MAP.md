# REPOSITORY_MAP

**Status:** authoritative  
**Updated:** 2026-08-26

## Layers

### `00_SYSTEM/`
Governance: scope, evidence taxonomy, authority, change control and working/rebuild protocols. Cold unless governance/promotion is material.

### `01_ROADMAP/`
Rebuild plan and phase gates. `PROGRESS.md` is the sole current phase-state owner.

### `cases/`
Mutable production-case truth: requirements, supplied ground truth, current asset/preparation state, case-specific corrections and pointers to active artifacts/QC. One `CASE.md` owns current truth for each case.

Case state is not evidence of general model behavior and is not a system decision.

### `02_EMPIRICAL/`
Observed production behavior and user experience. Observations are evidence of what happened under stated conditions, not automatic causal laws.

### `03_RESEARCH/`
External sources and research synthesis with provenance, verification date, exact surface/model scope and limitations.

### `04_EXPERIMENTS/`
Controlled test plans/results, QC criteria and confounders. Avoid storing ordinary case ground truth here when it is only an experiment input/case requirement.

### `05_KNOWLEDGE/`
Synthesized promoted/working knowledge traceable to evidence.

### `06_PATTERNS/`
Reusable non-authoritative prompt/workflow/QC candidates. `06_PATTERNS/active/` identifies candidates currently under active development; historical/superseded variants are cold by default.

### `runtime/`
Minimal current execution/router layer. Normal startup uses only `PROJECT_CARD.md` and `SOURCE_INDEX.md` together with `01_ROADMAP/PROGRESS.md`. Runtime is not a case store, evidence archive or prompt-history registry.

### `08_MIGRATION/`
Legacy migration/audit provenance.

### `legacy/`
Historical source layer. Never current truth by presence alone.

## Routing
- current production requirement / supplied truth -> `cases/<CASE_ID>/CASE.md`;
- actual observed behavior -> `02_EMPIRICAL/`;
- external fact -> `03_RESEARCH/`;
- causal question/test -> `04_EXPERIMENTS/`;
- sufficient evidence -> `05_KNOWLEDGE/`;
- reusable candidate -> `06_PATTERNS/`;
- minimal current project routing/state -> `runtime/`;
- durable architecture/policy change -> `00_SYSTEM/DECISIONS/` through change control;
- historical migration/provenance -> `08_MIGRATION/` / `legacy/`.

## Ownership principle
A mutable fact must not have multiple current owners. Link to the canonical owner instead of copying its content into several layers.
