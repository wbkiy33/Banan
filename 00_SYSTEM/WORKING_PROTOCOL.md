# WORKING_PROTOCOL

**Status:** authoritative  
**Updated:** 2026-08-26

## Startup
Every new session starts with only:
1. `01_ROADMAP/PROGRESS.md`;
2. `runtime/PROJECT_CARD.md`;
3. `runtime/SOURCE_INDEX.md`.

Then load only the contour routed by the actual task.

## Single-owner rule
Mutable state must have one canonical owner:
- phase/gate -> `PROGRESS.md`;
- compact project state -> `PROJECT_CARD.md`;
- current case truth -> `cases/<CASE_ID>/CASE.md`;
- routing -> `SOURCE_INDEX.md`.

Do not copy the same mutable truth into README, decisions, runtime snapshots, research backlogs and prompt registries.

## Object-role separation
Route these separately:
- case input/requirement -> `cases/<CASE_ID>/`;
- observed production behavior -> `02_EMPIRICAL/`;
- external fact/source -> `03_RESEARCH/`;
- hypothesis/test/result -> `04_EXPERIMENTS/`;
- promoted reusable knowledge -> `05_KNOWLEDGE/`;
- reusable non-authoritative candidate pattern -> `06_PATTERNS/`.

A user requirement or supplied product truth is not automatically a USER_OBSERVATION about model behavior.

## Intake
When the user reports actual experience, preserve the observation separately from explanations. Capture relevant conditions, inputs, outcome, repeatability/counterexamples and confounders. Missing noncritical fields become UNKNOWN.

## Research
Prefer current official exact-surface sources. Record surface/model/date/scope and distinguish hard limits, documented capability, vendor recommendation and inference.

## Experiments
Define the question and QC before judging. Control relevant inputs and vary one principal factor per family where practical. One attractive winner is not causal proof.

## Knowledge / promotion
Promote only through `AUTHORITY_AND_EVIDENCE.md`. Deprecated current rules remain traceable.

## New-file gate
Before creating a durable file, answer:
1. What unique object/question does this file own?
2. Why can an existing canonical owner not hold it?
3. Is it current state, case input, evidence, experiment, synthesis, reusable pattern or history?
4. Must it be hot by default?

If the proposed file would be another snapshot of current state or another near-identical working prompt version, update the canonical owner or use Git history/logging instead.

## Context discipline
Evidence archives may be large; active context must stay small. Research, experiments, governance detail, historical candidates and legacy are cold by default.

## Repository-first rule
Durably useful results must be persisted in the correct canonical layer in the same working cycle. A chat must not become their sole owner.
