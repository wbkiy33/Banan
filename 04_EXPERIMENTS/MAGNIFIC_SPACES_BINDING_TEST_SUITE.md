# MAGNIFIC SPACES BINDING TEST SUITE

**Status:** IN PROGRESS / foundational UI-semantics tests, not model-quality experiments  
**Created:** 2026-08-26  
**Surface:** user's current Magnific Spaces account  
**Model:** not required for MS-BIND-001..008  
**Authority:** experiment plan; results must be recorded separately before conclusions  
**Parent research:** `03_RESEARCH/MAGNIFIC_SPACES_FOUNDATION_TEXT_REFERENCES_IMAGE_GENERATOR.md`

## Objective

Determine whether Magnific Spaces node naming and dynamic `@mention` bindings can confound downstream prompt experiments.

These tests intentionally avoid image generation where possible. Their outputs are UI/dataflow observations, not aesthetic judgments.

## Common controls

- Use one temporary test Space unless the test specifically requires another Space.
- Use unique marker strings unlikely to appear elsewhere, e.g. `SHOT_A_7319`, `SHOT_B_4821`.
- When testing `@mentions`, insert/select the actual UI-resolved mention. Record if the UI does not offer a selectable token.
- Take a before/after screenshot or exact note for each state.
- Do not alter unrelated nodes during a test.
- Record exact date and current Magnific UI surface.

## Predefined success / observation criteria

For each test record:
- whether mention target is selectable;
- whether resolved content updates;
- visible display name after operation;
- whether target remains original, becomes duplicate, breaks, or rebinds;
- whether any ambiguity/disambiguation UI appears;
- whether operation is prevented;
- counterexample or unexpected behavior.

Do not infer internal implementation (e.g. “uses UUID”) unless evidence supports only a bounded inference such as “binding survived rename, so behavior is not consistent with naive one-time string substitution.”

---

## MS-BIND-001 — Basic dynamic Text binding

**Status:** PARTIAL RESULT 2026-08-26. Mention target selection and UI binding confirmed; source-content propagation still needs explicit verification.

**Question:** does a resolved Text mention dynamically follow source content?

**Fixed:** Page, Space, node names, destination text.  
**Variable:** source Text content only.

Procedure:
1. Create Text `CURRENT_SHOT_T7319` with `SHOT_A_7319`.
2. Create Text `MASTER_T7319` with `BEGIN | ` + actual resolved mention of `CURRENT_SHOT_T7319` + ` | END`.
3. Observe resolved destination state.
4. Change source content to `SHOT_B_4821`.
5. Observe whether destination updates.

Decision:
- update confirmed → retain dynamic-binding fact for this surface/date;
- no update → document exact behavior and investigate whether mention was truly resolved.

Observed so far:
- source Text appeared as selectable entity after typing `@`;
- selection produced a distinct purple mention token and a visible purple relationship between source and destination;
- content-update subtest not yet explicitly completed.

## MS-BIND-002 — Rename persistence

**Status:** PARTIAL RESULT 2026-08-26. UI binding/display persistence confirmed; functional content propagation after rename still to verify.

**Question:** does an existing mention survive source-node rename?

**Fixed:** contents and existing binding.  
**Variable:** source visible name.

Procedure:
1. Start from successful MS-BIND-001.
2. Rename source to `CURRENT_SHOT_RENAMED_T7319`.
3. Observe mention display and resolved content.
4. Change source content once.
5. Verify whether destination still follows it.

Observed so far:
- source was renamed to `CURRENT_4822`;
- existing mention inside `MASTER_T7319` automatically updated its visible token label to `@CURRENT_4822`;
- relation remained visually present;
- no manual edit of the mention was reported;
- this is evidence against naive one-time literal-string substitution, but does not establish an internal ID/UUID mechanism.

Detailed record: `04_EXPERIMENTS/EXP-20260826-001_MAGNIFIC_TEXT_MENTION_RENAME.md`.

## MS-BIND-003 — Duplicate-name resolution

**Status:** PARTIAL RESULT 2026-08-26. Standard Duplicate auto-disambiguation confirmed; exact duplicate-name/manual rename behavior remains open.

**Question:** are exact duplicate visible node names allowed and how does the mention picker resolve them?

**Variable:** presence of same-name candidate.

Procedure:
1. Duplicate source node.
2. Record automatic duplicate name.
3. Attempt to rename duplicate to exact original name if UI permits.
4. In a fresh Text node type `@` and search that name.
5. Record candidate list/disambiguation.

Observed so far:
- duplicating `CURRENT_4822` left the original name unchanged;
- duplicate was automatically named `CURRENT_4822 #2`;
- existing mention in `MASTER_T7319` remained visibly `@CURRENT_4822` and did not visibly switch to the duplicate;
- therefore standard Duplicate avoids immediate identical visible names in this tested case;
- whether exact duplicate names are prohibited or merely avoided automatically is still UNKNOWN.

Detailed record: `04_EXPERIMENTS/EXP-20260826-002_MAGNIFIC_TEXT_DUPLICATE_NAMING.md`.

## MS-BIND-004 — Delete/recreate same name

**Question:** does an existing mention rebind to a newly created node with the same visible name?

**Variable:** source object continuity while visible name is restored.

Procedure:
1. Create and verify binding.
2. Delete source.
3. Record mention state.
4. Create new Text with identical visible name but unique different content.
5. Record whether old mention remains broken, rebinds, or behaves otherwise.

## MS-BIND-005 — Duplicate/copy-paste relinking

**Question:** when a linked pair is duplicated, does duplicated MASTER point to duplicated CURRENT_SHOT or original CURRENT_SHOT?

**Variable:** duplication operation.

Procedure:
1. Create a verified source→mention pair.
2. Select both nodes and Duplicate (then repeat separately with Copy/Paste if behavior may differ).
3. Change only duplicated source content.
4. Observe original and duplicated destination resolution independently.

This is a high-priority template-safety test.

## MS-BIND-006 — Page boundary

**Question:** can dynamic mention lookup/reference cross Pages in the same Space?

**Known external fact:** normal port connections cannot cross Pages.

Procedure:
1. Page A: create `PAGE_A_SOURCE_7319`.
2. Page B: open a Text editor and search `@PAGE_A_SOURCE_7319`.
3. Record whether Page-A source is visible/selectable.
4. If selectable, change source and test propagation.

## MS-BIND-007 — Cross-Space boundary

**Question:** can node mentions cross independent Spaces or participate in an account-wide node namespace?

Procedure:
1. Space A: create uniquely named source.
2. Space B: search for that name in `@mention` picker.
3. Repeat with identical visible node names in both Spaces.
4. Edit one source and observe any cross-Space effect.

No image generation needed.

## MS-BIND-008 — Whole-Space duplication relinking

**Question:** after duplicating a whole Space, do internal dynamic mentions become self-contained in the duplicate?

Procedure:
1. Create verified MASTER/source binding in Space A.
2. Duplicate Space A using current Magnific Space duplication command.
3. In duplicate, change only duplicated source content.
4. Observe duplicated MASTER.
5. Verify original Space remains unchanged.
6. Then edit original source and verify duplicate does/does not follow it.

This is the highest-priority test before treating a duplicated production Space as an isolated experimental environment.

---

## Deferred until foundation above is known

### MS-BIND-009 — rich-text serialization
Determine what formatted Text actually reaches the generator prompt boundary.

### MS-REF-001 — image `@mention` vs physical Reference input
Requires controlled Nano Banana Pro generation and should not run until exact model feature tags/seed/settings are captured.

## Gate

Prompt-quality experiments (`MASTER original vs v1.1`, monolithic vs split, ref-count comparisons) remain methodologically blocked until at minimum MS-BIND-001, 002, 005, 007 and 008 are resolved, plus current Nano Banana Pro Reference Images feature-tag evidence is captured.
