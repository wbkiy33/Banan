# EXP-20260826-002 — Magnific Text duplicate naming behavior

**Date:** 2026-08-26  
**Surface:** user's current Magnific Spaces account  
**Model:** not required  
**Related planned test:** `MS-BIND-003`  
**Status:** completed for the naming question; picker disambiguation remains optional

## Question

When a Text node is duplicated or renamed in Magnific Spaces, are visible node names unique, and can naming itself be treated as a technical identifier for `@mention` bindings?

## Fixed inputs

- same Magnific Space and Page;
- existing source Text visible name `CURRENT_4822`;
- existing MASTER Text containing a resolved mention to the original source;
- duplicate operation performed on the source Text node.

## Independent variables

1. duplication of the source Text node;
2. manual rename of the duplicate to an already-used visible name.

## Observed UI state / evidence

Direct current user reports plus supplied screenshot during P2:

1. Duplicating `CURRENT_4822` created a second Text node.
2. The original retained visible name `CURRENT_4822`.
3. The duplicate automatically received visible name `CURRENT_4822 #2`.
4. The existing mention in `MASTER_T7319` remained displayed as `@CURRENT_4822`, i.e. it continued to point to the original source after duplication.
5. The duplicate is visibly a separate Text node with its own output connector.
6. The user then verified that Magnific **allows manual renaming of multiple nodes to exactly the same visible name** and can keep many nodes with identical names.

## Result classification

### EXPERIMENT_RESULT — confirmed for this surface/date

- Standard Duplicate automatically adds a visible `#2` suffix in the tested case.
- The original retains its visible name.
- An existing resolved mention does not visibly switch to the duplicate merely because a duplicate is created.
- Visible node names are **not required to be unique**: Magnific permits multiple nodes with exactly the same display name after manual rename.

### Combined with EXP-20260826-001

The earlier rename test established that an existing resolved mention survives source-node rename and automatically updates its displayed label.

Taken together, the evidence shows:
- visible node name is not a unique identifier;
- an already-resolved mention has persistence beyond a naive one-time literal name string;
- therefore display naming and binding identity are distinct concepts at the observable UI level.

This does **not** establish the internal implementation mechanism (UUID, database ID, etc.).

### Still UNKNOWN / optional

- how the `@mention` picker visually disambiguates several same-name candidates before selection;
- exact internal identity mechanism;
- whether duplicate-pair/copy-paste operations relink internal mentions to duplicated sources (`MS-BIND-005`).

Picker disambiguation is no longer required to answer the core naming question; it is optional unless same-name workflows are intentionally used.

## Interpretation

**INFERENCE:** node names should be treated as human-facing labels, not as technical identities. Once a mention is resolved, its observable persistence is attached to something more stable than the visible string name, but the implementation is UNKNOWN.

## Methodological consequence

The higher-order concern that canonical labels such as `CURRENT_SHOT`, `BASE`, `MODEL_ID`, or `LOCATION` necessarily create cross-binding merely because the same text name exists elsewhere is reduced: existing resolved mentions are not behaving as naive string-name references.

However, duplicate visible names can create operator ambiguity when a new binding is selected. Therefore any future Banan naming convention should be justified as a **human/workflow clarity convention**, not as a model-semantic or binding-identity rule.

For clean experiments, use locally unique descriptive names when creating new bindings, while recording the actual resolved topology. Do not infer that the model sees or interprets the node display name itself unless separately tested.

## Decision

Core `MS-BIND-003` naming question is sufficiently resolved for current methodology. Do not spend additional P2 time on same-name picker behavior unless production actually uses intentionally duplicated visible names.
