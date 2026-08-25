# PRELIMINARY_CONTRADICTIONS

**Status:** P1 working inventory complete; not full P4 contradiction audit  
**Created:** 2026-08-25  
**Updated:** 2026-08-25 after claim-level audit

This file records contradictions or authority conflicts visible during P1. It does not replace the systematic P4 audit.

## C-001 — Mandatory staged lock sequence

**Legacy position:** `02_POLICY.md` and workflow/reference files treat `garment lock → mannequin fit → person transfer → location compose → QC` as mandatory/default architecture.

**vNext position:** this sequence is reopened as a workflow hypothesis/candidate. It may remain useful for some high-fidelity tasks, but its superiority and scope must be established from empirical evidence/current research/experiments.

**Status:** unresolved empirically; legacy authority suspended. Claim-level audit explicitly DEPRECATES it as a current rule.

## C-002 — Evidence taxonomy granularity

**Legacy position:** primarily `ФАКТ / ПРЕДПОЛОЖЕНИЕ / НЕИЗВЕСТНО`.

**vNext position:** distinguishes EXTERNAL_FACT, USER_OBSERVATION, EXPERIMENT_RESULT, INFERENCE, HYPOTHESIS, OPERATIONAL_RULE, UNKNOWN, DEPRECATED.

**Interpretation:** refinement rather than factual contradiction, but legacy claims must be reclassified because a user observation and an externally established fact have different evidentiary meaning.

**Status:** resolved at governance level; legacy taxonomy superseded.

## C-003 — Reference-count guidance vs hard capability

**Legacy position:** several working rules favor `2–3 refs`, sometimes `up to 4`, while also acknowledging unknown model-specific caps.

**vNext position:** no fixed current practical count is accepted before fresh official verification and exact-stack experiments. Hard technical limit, vendor recommendation and task-specific sweet spot must remain separate concepts.

**Status:** requires P3 + P5; legacy numeric rule deprecated.

## C-004 — Reference taxonomy as rule vs candidate pattern

**Legacy position:** aliases such as `@OVERVIEW`, `@HOODIE`, `@PANTS`, `@DETAILS`, `@COLOR`, `@FIT`, `@LOCK`, `@PERSON`, `@LOCATION` are normative for new prompts.

**vNext position:** structured reference roles are a candidate pattern, but exact taxonomy and mandatory aliases are not current model truth. They may survive as usability conventions if useful.

**Status:** retain for evaluation; mandatory status removed.

## C-005 — Sequential editing strategy

**Legacy position:** multi-step work is often treated as the safer default; selected winner → upscale → local edit is recommended.

**Recent production concern recorded in bootstrap planning:** repeated generative passes may accumulate synthetic/plastic degradation.

**vNext position:** distinguish useful task decomposition from destructive linear resynthesis. Compare linear chains with sibling branches from trusted anchors before defining a universal workflow rule.

**Status:** high-priority P2/P5 question; no single causal explanation accepted.

## C-006 — MASTER + CURRENT SHOT

**Bootstrap candidate:** separating a stable MASTER continuity contract from a variable CURRENT SHOT has been identified as a recent candidate practice.

**Legacy architecture:** fixed/variable prompt separation exists conceptually, but the specific MASTER + CURRENT SHOT pattern and its boundaries were not established as a validated rule.

**vNext position:** high-priority candidate pattern requiring formal OBS capture and controlled comparison.

**Status:** candidate, not current rule.

## C-007 — Cross-surface evidence leakage

**Legacy position:** file `10` combines Freepik surface claims with Google/Gemini guidance and sometimes uses the combination to justify project-level rules.

**vNext position:** Google guidance may be relevant evidence, but Google API/model documentation cannot automatically establish Freepik Spaces UI behavior, controls, limits, or exact hosted-model semantics.

**Status:** authority conflict identified. P3 must preserve exact surface/model scope.

## C-008 — Vendor/professional recommendation promoted toward operational rule

**Legacy position:** examples include “no more than 3 refs,” 2–3 ref defaults, 50–85 mm apparel lens guidance, soft-light defaults, and staged decomposition being presented with varying degrees of normativity.

**vNext position:** vendor recommendation, professional photography convention, physical-camera fact, model capability, exact-stack experiment, and operational rule are different evidence classes.

**Status:** resolved at P1 classification level; substantive claims remain candidates or P3/P5 questions.

## C-009 — Designed workflow presented as observed workflow

**Legacy position:** `14_FREEPIK_SPACES_WORKFLOW_FRAMEWORK...` describes an S0–S8/N00–N16 pipeline as a “real reproducible workflow,” while most of that topology is a proposed design rather than a clearly recorded user observation.

**vNext position:** only the production/fileflow explicitly reported in `03_PROJECT_BRIEF.md` is extracted as USER_OBSERVATION; the stage/node topology is classified as HYPOTHESIS / pattern.

**Status:** resolved at P1 evidence-classification level.

## C-010 — Marketplace/commercial evidence outside active scope

**Legacy position:** file `11` contains Google Merchant Center, Etsy, UX and conversion-related material that can look like generally active project policy.

**vNext position:** current rebuild scope is Freepik Spaces + Nano Banana Pro + apparel high-fidelity. Marketplace compliance is researched only when a target marketplace/channel is specified; CTR/CVR uplift remains unsupported without baseline.

**Status:** scope conflict resolved for P1; marketplace claims are refresh-on-demand, not current rules.

## C-011 — Implied SKU-specific properties without current truth source

**Legacy position:** reference/QC files sometimes name properties such as black decorative elements as invariants of the “current costume.”

**vNext position:** generic QC dimensions may be retained, but actual SKU properties/values are UNKNOWN unless backed by a current SKU truth source.

**Status:** resolved at P1 classification level; no SKU fact promoted.
