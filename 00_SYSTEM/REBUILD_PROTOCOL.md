# REBUILD_PROTOCOL

**Status:** authoritative rebuild procedure
**Updated:** 2026-09-26
**Scope:** temporary rebuild lifecycle through P7

## Global rules
1. Resolve current rebuild stage only from `01_ROADMAP/PROGRESS.md`.
2. Load only the evidence/governance sources required by the current question.
3. Persist material evidence before synthesis; persist synthesis before promotion.
4. Record durable architecture/rule changes through `CHANGE_CONTROL.md`.
5. Durable results that should survive the chat must be written to Git in the same working cycle.
6. Do not confuse requirement, USER_OBSERVATION, EXTERNAL_FACT, INFERENCE, HYPOTHESIS, EXPERIMENT_RESULT, OPERATIONAL_RULE or UNKNOWN.

## P0/P1
Bootstrap and legacy migration are complete. Reopen only for a concrete integrity/provenance issue.

## P2–P5 — iterative evidence loop
Under `DEC-20260926-017`, route each uncertainty to the smallest required track instead of forcing phase order.

### P2 — Empirical intake
Use for actual production behavior reported or observed in the exact stack.
Capture when material:
- task/surface/model;
- inputs/references;
- prompt/workflow condition;
- result;
- repetition/comparison;
- confounders;
- interpretation separately from observation.

A requirement or desired output is not model-behavior evidence.

### P3 — Fresh external research
Use only when the current decision depends on external/current facts.
Priority:
1. official exact Magnific Spaces source;
2. exact-stack experiment;
3. official adjacent Google/Magnific surface with explicit boundary;
4. applicable peer-reviewed research;
5. secondary/community evidence only when useful.

Hard limit, documented capability, recommendation, inference and task optimum are different claims.

### P4 — Contradiction audit
Use when material sources disagree or a candidate rule exceeds its evidence.
Resolve the conflict if possible; otherwise preserve scope and UNKNOWN. Do not manufacture consensus.

### P5 — Controlled experiments
Use when a consequential question remains unresolved.
Requirements:
- question/hypothesis first;
- one dominant variable per comparison where practical;
- fixed truth refs/settings where they are not the variable;
- QC defined before judging;
- rejects retained;
- PLAN != RESULT;
- one attractive output is not causal proof.

## P6 — Knowledge synthesis
Promote only through `AUTHORITY_AND_EVIDENCE.md`. An OPERATIONAL_RULE requires explicit scope, traceable evidence, limitations/exceptions and a review/falsification trigger.

## P7 — Runtime vNext
After the P6 gate:
- produce compact production runtime files;
- create FINAL PRODUCTION PROJECT INSTRUCTIONS;
- validate representative production tasks;
- retire/supersede rebuild-only runtime artifacts where appropriate.

## Persistence routing
- current case requirement/truth -> `cases/<CASE_ID>/`
- production observation -> `02_EMPIRICAL/`
- external fact/research -> `03_RESEARCH/`
- controlled test -> `04_EXPERIMENTS/`
- promoted knowledge -> `05_KNOWLEDGE/`
- reusable candidate -> `06_PATTERNS/active/`
- compact current routing/state -> `runtime/`
- architecture/policy decision -> `00_SYSTEM/DECISIONS/`
- history -> Git / `legacy/` / `08_MIGRATION/`

## Non-assumptions
Until evidence supports them, do not assume a universal optimal reference count, mandatory staging chain, one cause of sequential degradation, optimal prompt length/language, undocumented model/UI behavior, or that adjacent Magnific/Google surfaces equal Spaces.