# SCHEME DESIGN CONSTRAINTS

**Status:** active workstream contract; not evidence and not an `OPERATIONAL_RULE`  
**Updated:** 2026-08-27

## Reusable-scheme boundary
Reusable schemes must remain case-neutral within their declared scope. Apparel-specific semantics are allowed; current SKU/person/location/shot details are not universal rules.

For each semantic role define:
- authority;
- non-authority boundary;
- legitimate variables;
- conflict rule.

For each scheme define:
- task invariant;
- persistent authorities;
- shot controls;
- execution/preservation contract;
- required/optional inputs;
- out-of-scope controls.

## Semantic authority vs physical representation
A semantic control dimension is not automatically a node/reference/text block.

Apply `DEC-20260827-014`. Split one authority physically only for a concrete reason:
1. different authority/conflict rule;
2. materially different information scale/medium;
3. different lifecycle/reuse/update cadence;
4. independent optionality;
5. platform/dataflow requirement;
6. measured quality/control benefit.

Same owner + authority + lifecycle + downstream consumer -> **merge by default**.

## Accepted CHARACTER / PRODUCT packaging
`DEC-20260827-015` is an explicit project-level packaging decision and therefore narrows the generic minimum-representation rule for two contours:

- every accepted CHARACTER visual artifact is a triptych;
- every accepted PRODUCT visual artifact is a triptych;
- exactly three panels per visual artifact;
- consistent panel order/directional logic is preferred where useful;
- exact view semantics may differ when another view better exposes the authority truth;
- CHARACTER currently has two visual triptychs;
- PRODUCT may have one or more triptychs, with additional artifacts still requiring split-gate justification.

Do not generalize this packaging decision to ENVIRONMENT, SERIES STYLE or unrelated schemes without a separate decision.

## Stable truth vs shot state
Distinguish:
1. persistent truth;
2. current shot state;
3. derived physical/projection consequences.

Normally regenerate folds, shadows, perspective, occlusion and current background projection from stable truth + current pose/camera/lighting.

## Representation stack and runtime compilation
Follow `DEC-20260827-011`.

Separate:
1. full reusable scheme contract;
2. runtime compilation for the current execution.

Runtime target is **minimum sufficient specification**, not minimum length.

A runtime clause should normally add at least one of:
- current task requirement;
- needed authority/conflict disambiguation;
- visible success criterion;
- corrective detail supported by evidence/current requirement.

Do not duplicate visual truth textually without a reason. Do not assume either short or long prompting is universally superior.

## PRODUCT interface
Current accepted PRODUCT preparation boundary:

`ALL RELEVANT PRODUCT VISUAL EVIDENCE + PRODUCT_SPEC -> PRODUCT_BUILD -> FASHION_PRODUCT`

- `PRODUCT_SPEC` = what exact PRODUCT/SKU this is;
- `PRODUCT_BUILD` = what standardized PRODUCT triptych to produce now;
- do not split `PRODUCT_TARGET + PRODUCT_CLARIFICATIONS` by default;
- same-PRODUCT source images may be used jointly without per-image role maps unless ambiguity/conflict/QC requires them.

## Prompt language
Runtime language is not architecture-fixed. No English-by-default quality rule exists. Keep language fixed in matched comparisons when language is not the tested variable.

## Result-first prompting
Current candidate compiler shape:

`ALL RELEVANT INPUTS + MINIMUM SEMANTIC SPEC -> ONE NARROW TASK -> FIXED OUTPUT CONTRACT`

This does not remove semantic authority modeling; it prevents full repository/contract text from being serialized when the current task does not need it.

## Intake sequence
Before changing a scheme:
1. identify current canonical owner;
2. isolate historical/case contamination;
3. define semantic authorities;
4. separate persistent truth / shot state / derived consequences;
5. apply split gate;
6. apply any accepted physical packaging decision;
7. compile minimum-sufficient runtime;
8. mark unknowns/evidence status;
9. preserve case-neutrality within scope.

## Case routing
Case-specific mutable requirements belong in `cases/<CASE_ID>/CASE.md`, not here.
