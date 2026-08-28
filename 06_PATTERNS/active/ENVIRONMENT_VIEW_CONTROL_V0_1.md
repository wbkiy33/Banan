# ENVIRONMENT VIEW CONTROL v0.1

**Status:** SUSPENDED / NOT CURRENT PRODUCTION CONTRACT  
**Reason:** the previous `-3..+3` translation/FoV operator interface was an internally invented abstraction, not supported by Nano Banana Pro or Magnific Spaces evidence. Do not use it as a current runtime contract.

## What remains valid

The following decomposition is grounded in standard camera geometry, not in prompt-engineering evidence:
- camera extrinsics: rotation + translation;
- camera intrinsics/projection: focal length / field-of-view related parameters;
- output framing/aspect ratio is a separate image/output constraint.

This decomposition is useful for reasoning about physically different camera operations.

## What is NOT established

There is currently no evidence that Magnific Spaces + Nano Banana Pro:
- accepts a structured camera-pose parameter contract through the Image Generator prompt;
- benefits from pseudo-machine fields such as `TRANSLATION_X`, `YAW_DEG`, `FOV_DELTA`;
- interprets arbitrary normalized levels `-3..+3` consistently;
- maps numeric angular or translation requests to deterministic camera motion;
- has an optimal universal scene-agnostic camera-control syntax known to this project.

The former `-3..+3` levels, sign convention and deterministic compiler were project-internal hypotheses created to remove free-form ambiguity. They were not derived from vendor documentation or empirical validation.

## Current evidence boundary

Official Google/Nano Banana guidance supports natural-language control of composition, camera angle, focus, lighting and aspect ratio, and generating new views from different angles while retaining the same setting. It does not document a structured numeric camera-pose prompt API.

Magnific Spaces exposes explicit camera controls in its separate `Change Camera Angle` tool (horizontal rotation, vertical rotation, zoom), but those controls belong to that tool and must not be transferred automatically to Nano Banana Pro Image Generator prompt semantics.

## Current project position

`SOURCE_VIEW -> another view of the same environment` remains the active problem.

The correct Nano Banana Pro operator/runtime representation is **UNKNOWN** and must be determined empirically.

Do not promote any numeric, symbolic or natural-language control syntax to an operational contract until tests show repeatable control advantage over simpler alternatives.
