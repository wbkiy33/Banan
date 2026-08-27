# OBS-20260827-016 — Sequential regeneration degrades established visual truth

**Date:** 2026-08-27  
**Status:** USER-REPORTED PRODUCTION OBSERVATION; qualitative, not controlled experiment  
**Surface/context:** current Banan production workflow / Magnific Spaces + Nano Banana Pro context  
**Exact settings / chain examples:** UNKNOWN in this record

## Observation
The user reports this behavior as repeatedly encountered during production work:

> Each additional sequential generation/reconstruction pass tends to degrade the quality/fidelity of already-established visual truth.

Operationally, a chain such as creating a body, then regenerating it to add one garment, then regenerating the result again to add another garment is considered higher-risk than assembling the required components directly from accepted source authorities in one generation when practical.

The concern is not limited to generic aesthetic quality. The project treats repeated regeneration as a potential source of drift in already-established information such as:
- body morphology/proportions;
- garment/SKU details;
- fit/silhouette;
- other visual truth inherited from earlier generated artifacts.

## Current production consequence
For the current `DRESSED_BODY_FIT` contour, prefer:

`accepted BODY + accepted primary PRODUCT + required supporting outfit references -> one generation`

over serially regenerating intermediate dressed results to add clothing items one by one.

This production policy is formalized by `DEC-20260827-016` and `06_PATTERNS/active/FASHION_DRESSED_BODY_FIT_PREPARATION.md`.

## Evidence boundary
This record establishes that the degradation has been **repeatedly observed/reported by the user in production**.

It does **not** establish:
- a universal deterministic rule for every Nano Banana Pro generation;
- a quantified degradation rate per generation;
- the exact causal mechanism;
- whether every type of sequential edit behaves identically;
- whether branching directly from canonical source authorities eliminates all degradation;
- the exact Magnific settings or reference topology under every prior occurrence.

Those questions remain empirical/experimental work if they become decision-relevant.

## Evidence strength
Qualitative repeated production observation, stronger than a single anecdotal run but weaker than a controlled matched experiment.

Suitable for:
- risk-aware workflow design;
- minimizing unnecessary sequential reconstruction;
- motivating one-pass assembly defaults.

Not suitable for:
- claiming universal model mechanics;
- causal attribution without further evidence.

## Next useful evidence when naturally encountered
When another real sequential chain occurs, record:
- canonical starting authority/artifact;
- each generation/pass;
- what changed at each pass;
- first visible degradation;
- affected fidelity dimensions;
- whether a direct one-pass/branch-from-authority alternative exists;
- relevant current surface/settings.

Do not interrupt unrelated production solely to manufacture this test.
