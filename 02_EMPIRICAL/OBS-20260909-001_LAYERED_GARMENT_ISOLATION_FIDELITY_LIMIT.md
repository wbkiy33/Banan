# OBS-20260909-001 — Layered garment isolation produced unstable SKU fidelity

**Date:** 2026-09-09  
**Type:** USER_OBSERVATION  
**Status:** QUALITATIVE / REPEATED ATTEMPTS; not a controlled experiment result  
**Surface/model:** Magnific Spaces + Nano Banana Pro through Spaces Image Generator  
**Exact generator settings:** UNKNOWN

## Observation
The user attempted to reconstruct one exact sleeveless padded vest from a set of supplied fashion photographs in which the vest is worn over a visually overlapping grey hoodie.

The input set included multiple full/partial body views plus detail views showing front, rear, side/three-quarter construction, logo, quilting, pocket/zipper area and the relationship between black quilted and grey melange vest panels.

A direct single-prompt reconstruction was used, explicitly instructing the model to isolate only the vest, exclude the hoodie and preserve exact garment construction/details while producing a three-view product triptych.

Across approximately ten attempts, the model eventually produced results that were **close**, but not sufficiently exact. Earlier attempts either failed to cleanly separate the vest from the underlying hoodie or, after successful isolation, invented/simplified garment construction and omitted distinctive SKU details.

## What this observation supports
- In this exact production situation, isolating an exact garment that is visually layered/interleaved with another garment is materially harder than the previously tested trousers case.
- Stronger target-isolation wording can improve separation, but separation alone does not guarantee exact SKU reconstruction.
- The failure mode is a tradeoff between isolation and fidelity: after removing non-target garment cues, the model may reconstruct hidden/ambiguous areas using category priors and lose exact construction details.
- This case should not be used as evidence that the existing general PRODUCT contour is universally sufficient for layered-garment extraction.

## What this observation does NOT establish
It does not prove:
- that layered-garment isolation is impossible in Nano Banana Pro;
- that no alternative reference set, preprocessing method, surface, settings or staged workflow can solve the task;
- that the current PRODUCT architecture is invalid for ordinary single-garment preparation;
- that a universal dedicated layered-garment extraction branch is required;
- a causal mechanism for why exact details were lost.

## Current operational decision
For current production, do not continue optimizing this vest-isolation edge case as part of the reusable PRODUCT system.

Treat it as an out-of-system / unresolved production exception unless a later task makes it worth reopening with better source evidence or a dedicated controlled experiment.

Do not promote the special isolation prompt used here into the reusable PRODUCT contract.

## Relation to existing evidence
This observation narrows the scope suggested by `OBS-20260827-015_UNLABELED_PRODUCT_FUSION_FIRST_RUN.md`: broadly useful unlabeled same-product fusion on trousers does not imply equivalent fidelity when the target garment is strongly visually entangled with another garment.
