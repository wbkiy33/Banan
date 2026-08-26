# SCHEME DESIGN CONSTRAINTS

**Status:** active workstream contract; not evidence and not an OPERATIONAL_RULE  
**Updated:** 2026-08-26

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
- stable MASTER scope;
- per-generation variable scope;
- required inputs;
- optional inputs;
- out-of-scope controls.

## Intake sequence
Before rewriting an old prompt or scheme:
1. isolate concrete-example contamination;
2. identify redundancy, contradictions and ambiguous authority boundaries;
3. extract reusable semantic functions;
4. separate stable semantics from case content;
5. mark material unknowns;
6. build the clean candidate;
7. check namespace uniqueness and universality;
8. keep candidate status until evidence supports promotion.

## Namespace
Addressable node names in one Magnific Space must be unique for the current working design. Use semantic role names and scheme-specific prefixes where needed. Exact platform-wide binding semantics remain evidence-dependent and must not be generalized beyond verified surface behavior.

## Case routing
Case-specific mutable requirements belong in `cases/<CASE_ID>/CASE.md`, not here.
