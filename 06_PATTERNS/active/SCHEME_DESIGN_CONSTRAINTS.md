# SCHEME DESIGN CONSTRAINTS

**Status:** active workstream contract; not evidence and not an OPERATIONAL_RULE  
**Updated:** 2026-08-27

## Universal-scheme boundary
Reusable schemes must remain content-neutral. Current product, person, location or shot details may be test instances but must not become universal semantic rules.

For each addressable reference/input role define:
- semantic role name;
- authoritative information layer(s);
- non-authority boundary;
- legitimate variable layer(s);
- conflict rule.

For each scheme define:
- task invariant;
- stable semantic contract;
- per-generation variable scope;
- required inputs;
- optional inputs;
- out-of-scope controls.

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

## Intake sequence
Before rewriting an old prompt or scheme:
1. isolate concrete-example contamination;
2. identify redundancy, contradictions and ambiguous authority boundaries;
3. extract reusable semantic functions;
4. separate stable semantics from case content;
5. separate full semantic contract from runtime text;
6. mark material unknowns;
7. build the clean candidate;
8. check namespace uniqueness and universality;
9. keep candidate status until evidence supports promotion.

## Namespace
Addressable node names in one Magnific Space must be unique for the current working design. Use semantic role names and scheme-specific prefixes where needed. Exact platform-wide binding semantics remain evidence-dependent and must not be generalized beyond verified surface behavior.

## Case routing
Case-specific mutable requirements belong in `cases/<CASE_ID>/CASE.md`, not here.
