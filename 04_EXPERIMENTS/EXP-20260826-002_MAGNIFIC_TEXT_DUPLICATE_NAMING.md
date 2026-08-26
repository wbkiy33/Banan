# EXP-20260826-002 — Magnific Text duplicate naming behavior

**Date:** 2026-08-26  
**Surface:** user's current Magnific Spaces account  
**Model:** not required  
**Related planned test:** `MS-BIND-003`  
**Status:** partial result captured; exact duplicate-name/manual-rename subtest still open

## Question

When a Text node is duplicated in Magnific Spaces, does the duplicate keep the same visible name, automatically receive a disambiguating name, or produce another behavior that could affect `@mention` lookup and naming standards?

## Fixed inputs

- same Magnific Space and Page;
- existing source Text visible name `CURRENT_4822`;
- existing MASTER Text containing a resolved mention to the original source;
- duplicate operation performed on the source Text node.

## Independent variable

Duplication of the source Text node.

## Observed UI state / evidence

Direct user report plus supplied screenshot during P2:

1. Duplicating `CURRENT_4822` created a second Text node.
2. The original retained visible name `CURRENT_4822`.
3. The duplicate automatically received visible name `CURRENT_4822 #2`.
4. The existing mention in `MASTER_T7319` remained displayed as `@CURRENT_4822`, i.e. it continued to identify the original source by visible label after duplication.
5. The duplicate is visibly a separate Text node with its own output connector.

## Result classification

### EXPERIMENT_RESULT — confirmed for this surface/date

- Standard Duplicate does not create two immediately identical visible Text-node names in this tested case.
- Magnific automatically appends a disambiguating `#2` suffix to the duplicated node's visible name.
- The original node retains its visible name.
- An existing mention to the original does not visibly switch to the duplicate merely because a duplicate was created.

### Not yet established

- whether the duplicate can be manually renamed to the exact original visible name;
- whether exact duplicate names are prohibited or merely avoided automatically;
- if exact duplicate names are allowed, how the `@mention` picker disambiguates them;
- whether duplicated MASTER+source pairs relink internally to duplicated sources (`MS-BIND-005`);
- whether the suffix rule is always `#N` across repeated duplicates and other node types.

## Interpretation

**INFERENCE:** Magnific's normal Duplicate operation includes automatic visible-name disambiguation, which reduces accidental name collisions during ordinary duplication.

This does **not** establish a unique-name constraint. Automatic suffixing can coexist with either enforced uniqueness or merely a UI convenience convention.

## Methodological consequence

The immediate risk that a simple Duplicate operation silently creates an identically named competing Text source is reduced. Naming standards still cannot be promoted until exact-name manual rename and picker behavior are tested.

## Next required subtest

Attempt to manually rename `CURRENT_4822 #2` to exactly `CURRENT_4822`.

Record one of:
- rename rejected/prevented;
- UI modifies the name automatically;
- exact duplicate accepted.

If exact duplicate is accepted, create a fresh Text node and search `@CURRENT_4822`; capture the picker/disambiguation behavior before selecting a target.
