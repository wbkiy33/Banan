# ACTIVE WORK CONSTRAINTS

**Status:** temporary active workstream contract; not evidence and not an OPERATIONAL_RULE  
**Established:** 2026-08-26  
**Applies to:** the current workflow-design work in this ChatGPT conversation and the new Magnific Space being assembled from it, until explicitly superseded by the user.

## U1 — Universal-scheme constraint

All workflow linkages/schemes created in this workstream must be **universal templates**, not constructions specialized to the currently supplied trousers, model, location, or any other present reference content.

Therefore:
- do not copy, infer, or bake properties from the current reference images into a universal scheme;
- do not hard-code current SKU details, current model identity, current location features, or current shot content into the scheme;
- reference names in the scheme must express **semantic roles**, not the identity/content of the current example;
- every scheme must state explicitly **which information layer is authoritative from which reference role**;
- when several references contribute to one output, their authority boundaries must be explicit enough to prevent accidental cross-control;
- current images may be used only as test instances/examples for evaluating a universal scheme, never as the source of the scheme's semantic rules;
- if a proposed rule is valid only for the present case, it must be marked case-specific and must not be presented as part of the universal scheme.

## U2 — Old-prompt intake and semantic cleanup

For each task/scheme, work starts from material supplied by the user (old prompt, old linkage description, notes, or equivalent).

First-pass analysis must **not** immediately rewrite the prompt. It must:
1. identify concrete-instance contamination: specific product/SKU properties, specific person/model identity, specific location content, specific shot details, or other example-bound information;
2. identify noise, redundancy, contradictions, ambiguous authority boundaries, accidental coupling between references, and wording that does not contribute to the intended control contract;
3. extract the underlying intent and semantic functions of the prompt;
4. restructure those functions into a neutral scheme model;
5. explicitly separate stable reusable semantics from case-specific content;
6. surface genuine ambiguities/unknowns that materially affect the scheme.

Only after this semantic analysis do user and assistant refine the intended behavior and assemble a new clean prompt.

## U3 — Space-wide namespace

All identifiers used anywhere in the new Magnific Space for nodes that may be addressed through `@...` must be **globally unique within that Space**.

This includes at minimum:
- image/reference inputs;
- MASTER text nodes;
- intermediate generated outputs when they are later reused as referenced inputs;
- any other named node that can participate in resolved mention/binding.

Requirements:
- no two different roles/nodes may share the same addressable name;
- names must be semantic, reusable, and content-neutral;
- names must remain interpretable when schemes are viewed together in one Space;
- a scheme must not rely on local naming collisions or on context to disambiguate two different inputs;
- before finalizing a new scheme, check proposed names against names already assigned in this workstream.

Use a **scheme-specific prefix plus semantic role** when necessary to guarantee Space-wide uniqueness. The exact prefix convention may evolve while the first schemes are assembled; global uniqueness is fixed.

## U4 — Scheme prompt topology

Each scheme is designed around two prompt layers:

- **MASTER** — stable reusable contract for that scheme: reference roles, authority boundaries, preservation/change rules, conflict handling, and other invariant instructions;
- **SHOT** — per-generation instructions describing what should change or be produced in the specific image.

The generated image is controlled from the Image Generator using the scheme's MASTER together with the local SHOT instructions.

Do not mix one-off shot content into MASTER unless it is genuinely invariant across all uses of that scheme.

**Current implementation note:** the conceptual MASTER + SHOT split is fixed for this workstream. The exact UI/storage/binding form of MASTER inside the new Space is not promoted here as a universal platform rule; preserve the currently working topology unless a scheme requires an explicit implementation decision.

## Required representation for each future scheme

For every reference/input role define at minimum:
1. **Role name** — neutral reusable identifier;
2. **Authoritative layer(s)** — what this reference controls/fixes;
3. **Non-authority boundary** — what it must not control;
4. **Variable layer(s)** — what may legitimately change downstream;
5. **Conflict rule** — which role wins if two references expose overlapping information.

For the scheme itself also define:
6. **Task invariant** — what the scheme is universally intended to accomplish;
7. **MASTER scope** — what belongs in stable instructions;
8. **SHOT scope** — what belongs only to the current generation;
9. **Required inputs** — minimum semantic roles needed for the scheme;
10. **Optional inputs** — roles that may be supplied without changing the core contract;
11. **Out-of-scope controls** — what the scheme intentionally does not solve.

## Working sequence for every task

1. **INPUT** — user supplies the existing prompt/material.
2. **DECONTAMINATE** — detect and remove/isolate concrete-example leakage.
3. **SEMANTIC MAP** — extract purpose, reference roles, authority layers, variable layers, and constraints.
4. **NOISE / CONFLICT AUDIT** — flag redundant, contradictory, ambiguous, unsupported, or over-specific instructions.
5. **OPEN POINTS** — identify only ambiguities that materially affect the reusable scheme; mark nonessential gaps UNKNOWN instead of blocking work.
6. **JOINT REFINEMENT** — refine intended behavior with the user.
7. **CLEAN BUILD** — produce the new universal MASTER and the SHOT contract/example structure.
8. **NAMESPACE CHECK** — ensure all addressable names are globally unique in the new Space.
9. **UNIVERSALITY CHECK** — verify no current-case details leaked into the reusable contract.
10. **TEST CANDIDATE** — treat the resulting prompt as a candidate until empirical use supports stronger status.

## Enforcement in this chat

Before accepting or drafting a new scheme, check it against U1-U4 and the working sequence above. If current-reference-specific information has leaked into the reusable contract, remove it or isolate it as a case example before proceeding.
