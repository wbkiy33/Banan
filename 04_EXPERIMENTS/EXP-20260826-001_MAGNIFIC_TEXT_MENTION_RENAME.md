# EXP-20260826-001 — Magnific Text `@mention` binding and rename persistence

**Date:** 2026-08-26  
**Surface:** user's current Magnific Spaces account  
**Model:** not required  
**Related planned tests:** `MS-BIND-001`, `MS-BIND-002`  
**Status:** partial result captured; content-propagation subtest still open

## Question

When one Text node is inserted into another Text node through the UI-resolved `@mention` mechanism, is the result merely a literal name string, or does the relation persist when the source node is renamed?

## Hypothesis

If the mention is only a naive one-time text substitution by visible name, renaming the source should leave the old displayed name or break the relation. If the relation is attached to a persistent source object/binding, the mention may survive rename and update its displayed label.

This test does **not** attempt to prove the internal implementation mechanism (UUID, database ID, etc.).

## Fixed inputs

- same Magnific Space and Page;
- two Text nodes;
- destination Text initially named `MASTER_T7319`;
- source Text originally created as `CURRENT_SHOT_T7319`;
- actual mention inserted through the Magnific `@` picker, not typed as an unresolved literal string.

## Independent variable

Visible source-node name.

## Observed UI state / evidence

Direct user report plus supplied screenshot during P2:

1. After creating the source Text node, typing `@` in the MASTER Text exposed that node as a selectable entity.
2. Selecting it created a visible dynamic mention token in MASTER and Magnific displayed a purple relationship/connection between the two Text nodes.
3. The source node was then renamed from the original test name to `CURRENT_4822`.
4. The mention displayed inside `MASTER_T7319` automatically changed to `@CURRENT_4822`.
5. No manual edit of the mention text in MASTER was reported.

The screenshot visually shows:
- source Text label: `CURRENT_4822`;
- destination Text label: `MASTER_T7319`;
- destination content: `BEGIN | @CURRENT_4822 | END`, with the mention rendered as a distinct purple UI token;
- a purple visual relationship between the source and destination Text nodes.

## Result classification

### EXPERIMENT_RESULT — confirmed for this surface/date

- A Text node can be selected as an `@mention` target from another Text node.
- The resolved mention is represented as a distinct UI token rather than ordinary literal text.
- An existing Text mention survives a source-node rename at least at the UI-binding/display level.
- The displayed mention label updates automatically to the source's new visible name.

### Not yet established

- whether changing the source Text **content** after rename changes the effective resolved content delivered downstream;
- whether binding survives delete/recreate;
- duplicate-name behavior;
- copy/paste/duplicate relinking;
- Page/Space scope;
- internal implementation (ID/object reference vs another persistent mechanism).

## Interpretation

**INFERENCE:** observed behavior is inconsistent with a naive one-time literal-string substitution model. It supports the bounded interpretation that Magnific stores a persistent relation to the source entity sufficient to survive rename and refresh the displayed label.

Do **not** promote the stronger claim “Magnific binds mentions by UUID/internal ID”; that mechanism has not been observed.

## Methodological consequence

The risk that an existing mention will silently break merely because the source node is renamed is reduced for the tested same-Page case. However, canonical naming standards still remain unvalidated because duplicate-name resolution, duplication, delete/recreate, Page/Space scope and whole-Space duplication are unresolved.

## Next required subtest

Before closing `MS-BIND-002`, change source Text content to a unique marker after rename and verify that the mention remains functionally bound, not merely visually relabeled.

Suggested marker:
- source content → `SHOT_AFTER_RENAME_9471`

Then record whether downstream/resolved behavior reflects that updated content.
