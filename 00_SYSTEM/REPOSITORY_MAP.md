# REPOSITORY_MAP

**Status:** authoritative  
**Updated:** 2026-11-10

## Layers

### `00_SYSTEM/`
Governance: scope, evidence taxonomy, authority, change control and working/rebuild protocols. Cold unless governance/promotion is material.

### `01_ROADMAP/`
Rebuild plan and phase gates. `PROGRESS.md` is the sole current phase-state owner.

### `cases/` — legacy/transitional
Existing FASHION_CASE_001..003 retain historical case requirements, observations, asset pointers and provenance. Since DEC-20261110-019 they are **not** the destination for new mutable SKU/product production truth. Their current details require reconciliation against each live product workspace before use. Migration is not yet verified; do not delete these records or silently declare their state current.


### `02_EMPIRICAL/`
Observed production behavior and user experience. Observations are evidence of what happened under stated conditions, not automatic causal laws.

### `03_RESEARCH/`
External sources and research synthesis with provenance, verification date, exact surface/model scope and limitations. Research may contain competing hypotheses; it does not own current production state.

### `04_EXPERIMENTS/`
Controlled test plans/results, QC criteria and confounders. A PLAN is not a RESULT and neither is current case truth by file presence.

### `05_KNOWLEDGE/`
Promotion layer for synthesized durable knowledge. **File presence alone grants no authority.** Only material explicitly promoted through `AUTHORITY_AND_EVIDENCE.md` may act as an `OPERATIONAL_RULE`; candidate/to-be-rebuilt placeholders are non-authoritative.

### `06_PATTERNS/`
Reusable non-authoritative prompt/workflow/QC candidates plus historical candidate provenance. Current reusable candidates are selected only by `06_PATTERNS/active/UNIVERSAL_SCHEME_WORKING_SET.md` and its explicit links. Root-level versions are not current by presence or filename.

### `runtime/`
Minimal current execution/router layer. Normal startup uses only `PROJECT_CARD.md` and `SOURCE_INDEX.md` together with `01_ROADMAP/PROGRESS.md`. Runtime is not a case store, evidence archive or prompt-history registry. Deprecated runtime snapshots were removed from the live tree; Git history preserves them.

### `08_MIGRATION/`
Legacy migration/audit provenance.

### `legacy/`
Historical source layer. Never current truth by presence alone.

## Routing
- current SKU, acceptance, source assets, shot/run/status -> the independently owned product workspace entrypoint (e.g. WORKSPACE.md and its declared authority); legacy `cases/` only as transitional history;
- actual observed behavior -> `02_EMPIRICAL/`;
- external fact -> `03_RESEARCH/`;
- causal question/test -> `04_EXPERIMENTS/`;
- evidence-promoted durable rule -> `05_KNOWLEDGE/`;
- reusable candidate -> `06_PATTERNS/active/` via its working-set index;
- minimal current project routing/state -> `runtime/`;
- durable architecture/policy change -> `00_SYSTEM/DECISIONS/` through change control;
- historical migration/provenance -> `08_MIGRATION/` / `legacy/`.

## Ownership principle
A mutable fact must not have multiple current owners. Link to the canonical owner instead of copying its content into several layers.

When historical text conflicts with a current canonical owner, preserve the historical record but do not merge the two into a compromise interpretation.