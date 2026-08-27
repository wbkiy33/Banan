# OBS-20260827-012 — Direct text-only multi-view NEW CHARACTER failure

**Status:** USER_OBSERVATION  
**Date:** 2026-08-27  
**Surface:** Magnific Spaces Image Generator / Nano Banana Pro  
**Case:** FASHION_CASE_001

## Setup
NEW CHARACTER generated directly from accepted `@CHARACTER_BRIEF` through a reusable text build contract, with no image reference connected. Target output was one full-body FRONT | 3/4 | SIDE multi-view artifact of the same person.

## Observed behavior
Across attempts, the direct text-only multi-view approach was not reliable enough for canonical CHARACTER creation:
- output could drift from photorealistic human photography toward 3D/CGI or character-sheet presentation;
- requested views could all appear, but body rotation was not consistently governed as one coherent rotation system;
- view ordering / left-right laterality was not stable or semantically guaranteed;
- earlier attempts could repeat or collapse requested view distinctions;
- labels/captions were also not consistently controlled.

## Interpretation boundary
This observation does not prove a universal Nano Banana Pro limitation. It is evidence for the current exact Magnific Spaces + Nano Banana Pro workflow and prompt realization.

## Current operational consequence
For the active case, do not treat direct text-only one-shot triptych generation as a sufficiently reliable first identity-establishment step.

Prefer an anchor-first path:
`accepted @CHARACTER_BRIEF -> one accepted photorealistic frontal identity anchor -> controlled derived views from that visual anchor`.

Laterality must be explicit and consistent when derived views are produced. This is a current case decision based on observed failure, not yet a universal rule.
