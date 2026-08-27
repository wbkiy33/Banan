# SCHEME DESIGN CONSTRAINTS

**Status:** active workstream contract; not evidence and not an OPERATIONAL_RULE  
**Updated:** 2026-08-27

## Reusable-scheme boundary
Reusable schemes must remain **case-neutral within their declared scope**, not domain-neutral. Apparel-specific reusable semantics are allowed when they belong to the declared scope; current SKU, person, location or shot details must not become universal semantic rules.

For each addressable semantic role define:
- semantic role name;
- authoritative information layer(s);
- non-authority boundary;
- legitimate variable layer(s);
- conflict rule.

For each scheme define:
- task invariant;
- persistent truth authorities;
- per-shot control dimensions;
- execution/preservation contract;
- required inputs;
- optional inputs;
- out-of-scope controls.

A **semantic control dimension is not automatically a physical node/reference requirement**. Physical realization must be minimum-sufficient for the task and may use image references, text, resolved mentions or already adequate trusted inputs.

## Physical split gate
Follow `DEC-20260827-014`.

Do not split one semantic authority into several physical nodes/text blocks/references merely because its truth can be conceptually subdivided.

A material split should normally have at least one concrete reason:
1. different semantic authority/conflict rule;
2. different information scale/medium that cannot be carried adequately together;
3. different lifecycle/reuse/update cadence;
4. real independent optionality in production;
5. platform/dataflow requirement;
6. measured quality/control benefit.

If two proposed controls have the same owner, authority, lifecycle and downstream consumer, **merge them by default**.

This is a complexity-control rule, not a one-node doctrine: one semantic authority may still require several physical channels when coverage/resolution/QC justifies them.

## Stable truth vs shot state
For serial synthesis, distinguish:
1. persistent truth that should remain stable across the series;
2. current shot state that may intentionally change;
3. derived physical/projection consequences that should normally be regenerated.

Do not lock folds, shadows, perspective, occlusion or current background projection as independent truth when they should result from stable truth + current pose/camera/lighting.

## Representation stack and runtime compilation
Follow `DEC-20260827-011`.

A reusable scheme contract may be detailed because it documents the full semantic model. That does **not** make the full contract the default runtime prompt.

Design separately:
1. **scheme contract** — full authority/invariant/conflict model;
2. **runtime compilation** — the text actually needed for the current execution.

Runtime target: **minimum sufficient specification**, not minimum length.

A runtime clause should normally supply at least one of:
- current task requirement;
- necessary authority/conflict disambiguation;
- required success criterion;
- corrective detail supported by a measured failure.

State an instruction once by default. Do not duplicate information already carried adequately by a visual Reference unless role ambiguity, fidelity-critical detail or evidence justifies explicit text.

Do not assume either short or long prompting is superior. Before promoting a verbosity/structure rule, compare representative `MINIMAL`, `BOUNDED` and `FULL CONTRACT` variants under controlled inputs and QC.

## Prompt language
Runtime prompt language is **not architecture-fixed**.

- No English-by-default quality rule is current.
- Use the language that most precisely communicates the current task to the operator/model unless an exact-stack comparison establishes a material language effect.
- Stable technical/node identifiers may remain language-neutral/English for workflow continuity.
- When language is not the variable under test, keep it fixed across matched conditions.

Accepted historical/current prompt wording may remain in its tested language without implying a reusable language preference.

## Result-first runtime prompting — active hypothesis
Current production experience indicates that Nano Banana Pro may execute narrow, exact artifact-building tasks reliably with result-centered runtime text. Treat this as an **active test hypothesis**, not an `OPERATIONAL_RULE`.

For tasks where incoming images all contribute to one semantic authority and can be processed jointly without material conflict, test the following compiler behavior:
- address **all incoming images collectively** rather than naming/mapping individual references;
- do not describe where each source should be read unless that disambiguation is needed for a known ambiguity/conflict;
- specify **one narrow transformation task**;
- define the **output invariant** explicitly: count, order, framing/crop, background, viewpoint/geometry and other directly QC-checkable properties;
- keep source-independent output requirements constant regardless of the number/type/arrangement of incoming images;
- omit explanatory rationale, workflow prose and repeated preservation clauses unless a measured failure justifies them;
- judge the prompt by the produced artifact against QC, not by textual completeness.

Canonical test shape:
`ALL RELEVANT INPUTS + MINIMUM SEMANTIC SPEC -> ONE NARROW TASK -> FIXED OUTPUT CONTRACT`

For current PRODUCT preparation, the text-side candidate is one `PRODUCT_SPEC`, not mandatory `PRODUCT_TARGET + PRODUCT_CLARIFICATIONS` or one text block per garment subdimension.

This hypothesis does **not** abolish semantic authority modeling. The full scheme still owns authority/conflict logic; runtime compilation may omit internal structure when the current task does not need it stated explicitly.

## Intake sequence
Before rewriting an old prompt or scheme:
1. isolate concrete-example contamination;
2. identify redundancy, contradictions and ambiguous authority boundaries;
3. extract reusable semantic functions;
4. separate persistent truth from shot-state controls;
5. separate semantic roles from physical nodes;
6. apply the physical split gate;
7. separate full semantic contract from runtime text;
8. mark material unknowns;
9. build the clean candidate;
10. check namespace uniqueness and case-neutrality within scope;
11. keep candidate status until evidence supports promotion.

## Namespace
Addressable node names in one Magnific Space should be unambiguous for the current working design. Use semantic role names and scheme-specific prefixes where useful. Exact platform-wide binding semantics remain evidence-dependent and must not be generalized beyond verified surface behavior.

## Case routing
Case-specific mutable requirements belong in `cases/<CASE_ID>/CASE.md`, not here.
