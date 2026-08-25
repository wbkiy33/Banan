# PRELIMINARY_CONTRADICTIONS

**Status:** P1 working inventory, not full P4 contradiction audit  
**Created:** 2026-08-25

This file records only contradictions or authority conflicts already visible during bootstrap. It does not replace the systematic P4 audit.

## C-001 — Mandatory staged lock sequence

**Legacy position:** `02_POLICY.md` and workflow/reference files treat `garment lock → mannequin fit → person transfer → location compose → QC` as mandatory/default architecture.

**vNext position:** this sequence is reopened as a workflow hypothesis/candidate. It may remain useful for some high-fidelity tasks, but its superiority and scope must be established from empirical evidence/current research/experiments.

**Status:** unresolved; legacy authority suspended.

## C-002 — Evidence taxonomy granularity

**Legacy position:** primarily `ФАКТ / ПРЕДПОЛОЖЕНИЕ / НЕИЗВЕСТНО`.

**vNext position:** distinguishes EXTERNAL_FACT, USER_OBSERVATION, EXPERIMENT_RESULT, INFERENCE, HYPOTHESIS, OPERATIONAL_RULE, UNKNOWN, DEPRECATED.

**Interpretation:** refinement rather than factual contradiction, but legacy claims must be reclassified because a user observation and an externally established fact have different evidentiary meaning.

## C-003 — Reference-count guidance vs hard capability

**Legacy position:** several working rules favor `2–3 refs`, sometimes `up to 4`, while also acknowledging unknown model-specific caps.

**vNext position:** no fixed current practical count is accepted before fresh official verification and exact-stack experiments. Hard technical limit, vendor recommendation and task-specific sweet spot must remain separate concepts.

**Status:** requires P3 + P5.

## C-004 — Reference taxonomy as rule vs candidate pattern

**Legacy position:** aliases such as `@OVERVIEW`, `@HOODIE`, `@PANTS`, `@DETAILS`, `@COLOR`, `@FIT`, `@LOCK`, `@PERSON`, `@LOCATION` are normative for new prompts.

**vNext position:** structured reference roles are a strong candidate pattern, but exact taxonomy and mandatory aliases are not yet current model truth. They may later survive as usability conventions even if not technically necessary.

**Status:** retain for evaluation; do not silently promote.

## C-005 — Sequential editing strategy

**Legacy position:** multi-step work is often treated as the safer default; selected winner → upscale → local edit is recommended.

**Recent production concern:** repeated generative passes have been reported to accumulate synthetic/plastic degradation.

**vNext position:** distinguish useful task decomposition from destructive linear resynthesis. Compare linear chains with sibling branches from trusted anchors before defining a universal workflow rule.

**Status:** high-priority P2/P5 question.

## C-006 — MASTER + CURRENT SHOT

**Recent practice:** separating a stable MASTER continuity contract from a variable CURRENT SHOT has recently produced comparatively useful results.

**Legacy architecture:** fixed/variable prompt separation exists conceptually, but the recent specific pattern and its boundaries were not established as a validated rule.

**vNext position:** high-priority candidate pattern, requiring formal OBS capture and controlled comparison.

**Status:** candidate, not contradiction in the strict sense; included because it may supersede parts of the old monolithic/staged prompt logic.
