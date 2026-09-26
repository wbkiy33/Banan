# OBS-20260926-018 — Distinctive sportswear material fidelity + single-anchor production requirement

**Date:** 2026-09-26  
**Status:** USER-REPORTED PRODUCTION OBSERVATION; qualitative, not controlled experiment  
**Surface/context:** Magnific Spaces + Nano Banana Pro / apparel production  
**Exact model settings / source pack:** UNKNOWN in this record

## Observation
The user reports a recurring production problem with sports suits made from a distinctive dense material with moderate, non-uniform sheen.

Observed behavior:
- Nano Banana Pro tends to reinterpret/degrade the material character rather than preserve its recognizable real appearance;
- the failure affects material appearance strongly enough that otherwise photographic generations are not acceptable;
- the product still requires exact recognizable SKU/model details and material behavior while pose, movement, camera and composition vary;
- repeated sequential regeneration is not an acceptable production strategy because previously established visual truth degrades across chained outputs.

The required production topology is therefore branch-from-anchor rather than output-to-output chaining:

`ONE ACCEPTED PRODUCTION ANCHOR + CURRENT SHOT -> EACH NEW PHOTOGRAPH INDEPENDENTLY`

The desired downstream outputs include highly photographic, advertising-oriented fashion images with substantial pose/action/composition diversity.

## Evidence boundary
This record establishes the user's production observation and requirement only.

It does **not** establish:
- that the material is rare in Nano Banana Pro training data;
- a causal explanation for the model's reinterpretation;
- that one ordinary photograph contains enough information to preserve the material under arbitrary lighting/view changes;
- that a contact sheet/material-detail plate will solve the problem;
- that sequential degradation is material-specific.

The broader sequential-regeneration observation is already recorded in `OBS-20260827-016_SEQUENTIAL_REGENERATION_DEGRADATION.md`.

## Decision relevance
This observation justifies targeted research/experimentation on material-observability and single-reference packaging while keeping PRODUCT as the semantic owner of material truth.

No new persistent semantic authority is implied by this observation.