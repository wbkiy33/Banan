# OBS-20260827-013 — Direct triptych prompt regression

**Status:** USER_OBSERVATION  
**Date:** 2026-08-27  
**Surface:** Magnific Spaces Image Generator / Nano Banana Pro  
**Case:** FASHION_CASE_001

## Setup
The active NEW CHARACTER task was direct generation of one photorealistic full-body studio triptych of the same person. A later assistant-authored prompt variant attempted to strengthen the previous user baseline with more explicit geometry, rotation, presentation and realism constraints.

## Observed behavior
The user reports that the strengthened assistant-authored variant produced a worse result than the previous direct-triptych baseline.

The exact degradation dimensions were not separately quantified in this observation, so the causal reason is **UNKNOWN**.

## Interpretation boundary
This does not prove that longer prompts, explicit rotation geometry, or additional constraints are generally harmful in Nano Banana Pro. It only establishes that this specific replacement prompt under the current exact workflow performed worse than the prior baseline according to the user's production evaluation.

## Operational consequence for FASHION_CASE_001
- discard the later assistant-authored strengthened prompt variant;
- retain the previous user direct-triptych prompt as the current text baseline;
- make future prompt changes only in response to an observed concrete failure;
- do not promote a universal prompt-verbosity rule from this comparison.
