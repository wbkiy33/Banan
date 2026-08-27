# Nano Banana Pro — official reference-role guidance

**Date:** 2026-08-26  
**Status:** HISTORICAL EVIDENCE MAP / INTERPRETATION SUPERSEDED  
**Scope:** Google Nano Banana Pro guidance + Magnific Spaces boundary

## What remains valid
Official Google guidance does recommend clearly defining the role of uploaded images when multiple references represent distinct functions such as pose, style or background. Official guidance also supports clear/non-blurry inputs and explicit description of critical features when fidelity matters.

Magnific Spaces exposes multiple image `Reference` inputs but does not document hard semantic role locks.

## What was too strong in the original Banan interpretation
The original file generalized the vendor examples into statements such as:
- every Banan reference should have one explicit semantic authority description;
- the MASTER must explicitly state what each reference controls;
- same-PRODUCT references should be individually role-labelled by default.

Those are **not official facts** and are no longer current Banan architecture.

Google's examples establish that explicit role assignment is useful when references have different intended functions. They do not prove that several images belonging to one PRODUCT authority must each receive a separate textual role.

## Current interpretation
Use:
- `00_SYSTEM/DECISIONS/DEC-20260827-014.md`;
- `03_RESEARCH/PRODUCT_MINIMUM_REPRESENTATION_AND_SPEC_INTERFACE_20260827.md`;
- `06_PATTERNS/active/SCHEME_DESIGN_CONSTRAINTS.md`.

Current policy:
- different semantic authorities/conflicting sources -> explicit authority/precedence text when needed;
- multiple images of one PRODUCT -> joint evidence first when no concrete ambiguity/conflict exists;
- per-image role mapping -> add only for local precedence, ambiguity, or measured benefit;
- critical verified SKU facts may be stated in `PRODUCT_SPEC` when they add information/control;
- no fixed reference count or one-role-one-image doctrine.

The complete original evidence map remains available in Git history.