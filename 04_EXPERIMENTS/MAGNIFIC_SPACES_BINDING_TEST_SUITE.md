# MAGNIFIC SPACES BINDING TEST SUITE

**Status:** DEFERRED SUPPORTING SUITE / no longer a general prompt-experiment gate  
**Created:** 2026-08-26  
**Updated:** 2026-08-26 by `DEC-20260826-002`  
**Surface:** user's current Magnific Spaces account  
**Model:** not required for MS-BIND-001..008  
**Parent research:** `03_RESEARCH/MAGNIFIC_SPACES_FOUNDATION_TEXT_REFERENCES_IMAGE_GENERATOR.md`

## Purpose

These tests characterize edge-case `@mention`/template behavior when needed. They are no longer mandatory prerequisites for ordinary same-Page MASTER experiments.

Current bounded conclusion from completed observations:
- a resolved Text mention is a real UI relation/token and survives source rename at display/binding level;
- visible node names are not unique identifiers because exact duplicate names can be created manually;
- standard Duplicate auto-suffixes the copy;
- therefore names should be treated as workflow labels and actual topology/bindings should be recorded.

Per `DEC-20260826-002`, continue an individual test below only if the production/experiment workflow actually uses the corresponding operation.

---

## MS-BIND-001 — Basic dynamic Text binding

**Status:** PARTIAL RESULT / sufficient for current ordinary workflow.

Confirmed:
- source Text appears as selectable entity after typing `@`;
- selection produces a distinct mention token and visible relationship.

Official Magnific docs state referenced content updates automatically when the source changes. Direct source-content propagation remains available for a later sanity check but is no longer a global blocker.

## MS-BIND-002 — Rename persistence

**Status:** SUFFICIENT RESULT for current ordinary workflow.

Observed:
- source renamed to `CURRENT_4822`;
- existing mention inside `MASTER_T7319` automatically updated its visible token label;
- relation remained present;
- no manual destination edit was required.

Detailed record: `04_EXPERIMENTS/EXP-20260826-001_MAGNIFIC_TEXT_MENTION_RENAME.md`.

## MS-BIND-003 — Duplicate-name resolution

**Status:** BOUNDED RESULT / further picker study deferred.

Observed:
- Duplicate of `CURRENT_4822` was auto-named `CURRENT_4822 #2`;
- user subsequently confirmed manual rename permits many nodes with identical visible names.

Conclusion: visible name uniqueness is false; name is not a unique technical identifier. Picker disambiguation can be tested only if ambiguous same-name selection becomes an actual workflow problem.

Detailed record: `04_EXPERIMENTS/EXP-20260826-002_MAGNIFIC_TEXT_DUPLICATE_NAMING.md`.

## MS-BIND-004 — Delete/recreate same name

**Status:** DEFERRED.

Run only if delete/recreate reuse becomes part of template maintenance or an experiment.

## MS-BIND-005 — Duplicate/copy-paste relinking

**Status:** DEFERRED UNTIL TEMPLATE DUPLICATION IS USED.

Question: when a linked MASTER/CURRENT_SHOT pair is duplicated, does the duplicated MASTER point to duplicated CURRENT_SHOT or original CURRENT_SHOT?

This becomes important before using duplicated node groups as independent experimental fixtures.

## MS-BIND-006 — Page boundary

**Status:** DEFERRED.

Known official fact: normal port connections cannot cross Pages. Dynamic mention scope across Pages remains UNKNOWN and only matters if the workflow spans Pages.

## MS-BIND-007 — Cross-Space boundary

**Status:** DEFERRED.

Run only if cross-Space mentions are intentionally attempted. No evidence currently indicates that same visible names create hidden cross-Space coupling.

## MS-BIND-008 — Whole-Space duplication relinking

**Status:** DEFERRED UNTIL DUPLICATED SPACES ARE USED FOR EXPERIMENTS.

This must be tested before treating a duplicated whole Space as an isolated experimental environment, but it does not block ordinary work in the current Space.

## MS-BIND-009 — rich-text serialization

**Status:** DEFERRED.

Investigate if formatting becomes an independent experimental variable or if model behavior suggests serialization effects.

## MS-REF-001 — image `@mention` vs physical Reference input

**Status:** HIGH-VALUE FUTURE TEST.

This belongs to the current reference-role research family and should be designed only after the exact Nano Banana Pro Spaces feature tags/settings are captured.

## Current gate

This binding suite is **not** a general gate anymore.

The immediate technical prerequisites for the next MASTER/reference experiments are:
1. freeze the current Magnific topology: CURRENT_SHOT resolved mention → MASTER Text → Image Generator Prompt; visual images → Image Generator Reference;
2. capture the selected Nano Banana Pro model tooltip/inspector and exact available settings;
3. design the reference-role experiment under that frozen surface.
