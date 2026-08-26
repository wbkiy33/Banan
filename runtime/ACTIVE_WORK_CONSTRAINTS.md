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

## Required representation for each future scheme

For every reference/input role define at minimum:
1. **Role name** — neutral reusable identifier;
2. **Authoritative layer(s)** — what this reference controls/fixes;
3. **Non-authority boundary** — what it must not control;
4. **Variable layer(s)** — what may legitimately change downstream;
5. **Conflict rule** — which role wins if two references expose overlapping information.

## Enforcement in this chat

Before accepting or drafting a new scheme, check it against U1. If current-reference-specific information has leaked into the reusable contract, remove it or isolate it as a case example before proceeding.
