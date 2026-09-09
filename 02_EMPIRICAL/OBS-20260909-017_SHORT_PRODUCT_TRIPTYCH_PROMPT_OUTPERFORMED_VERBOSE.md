# OBS-20260909-017 — Short PRODUCT triptych prompt outperformed verbose reconstruction prompt

**Date:** 2026-09-09  
**Status:** USER-REPORTED PRODUCTION OBSERVATION; qualitative, not controlled experiment  
**Surface/context:** Magnific Spaces + Nano Banana Pro through Spaces Image Generator  
**Task:** reconstruct one grey melange sports-trouser PRODUCT triptych from multiple supplied product photographs

## Observation
During current production work, a long all-in-one prompt attempted to specify many garment facts, exclusions, reconstruction rules, material/color constraints and output-format requirements in detail. The user assessed the generated result as poor.

The prompt was then reduced to a short task specification: use all incoming images as references for one pair of sports trousers and create a photorealistic FRONT / 3/4 / SIDE triptych on white while preserving only the key product facts. The user reported that the result was better.

## Supported conclusion
For this specific run/task, adding extensive textual reconstruction detail did not improve the result and appears to have been counterproductive relative to a short, direct triptych instruction.

This supports the existing project doctrine that more prompt text is not automatically more control and that visual references should carry visual truth where possible.

## Evidence boundary
This observation does **not** establish:
- that short prompts are universally superior;
- that any specific sentence in the verbose prompt caused the degradation;
- an optimal prompt length;
- that the two runs were controlled for every generator setting / seed / ordering factor;
- that PRODUCT_SPEC or PRODUCT_BUILD should be removed from the reusable architecture.

It is suitable as production evidence against unnecessary prompt verbosity and for preferring the minimum sufficient task specification before adding failure-targeted constraints.

## Operational consequence
For straightforward PRODUCT triptych reconstruction where source images already communicate the garment clearly:
1. start with a short result-oriented prompt;
2. let the visual references carry geometry, material and appearance;
3. add text only for confirmed ambiguities, omissions or recurrent failure modes;
4. do not narrate visible product truth redundantly by default.
