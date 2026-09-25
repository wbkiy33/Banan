# ENVIRONMENT VIEW CONTROL v0.1 — SUSPENDED

**Status:** HISTORICAL / NOT CURRENT PRODUCTION CONTRACT
**Reason:** the former `-3..+3` translation/FoV operator interface was an internally invented abstraction, not supported by exact Magnific Spaces + Nano Banana Pro evidence.

## Retained reasoning
Standard camera geometry still distinguishes:
- camera rotation/translation;
- projection/intrinsics such as focal-length/FoV behavior;
- output framing/aspect ratio.

That decomposition is useful for reasoning, but it does not establish a prompt API.

## Not established
No current Banan evidence establishes that Spaces Image Generator:
- accepts structured camera-pose fields such as `TRANSLATION_X`, `YAW_DEG` or `FOV_DELTA`;
- interprets normalized `-3..+3` levels consistently;
- maps numeric camera requests deterministically;
- has a universal scene-agnostic camera-control syntax.

Magnific's separate camera tools and adjacent API surfaces must not be transferred automatically into Nano Banana Pro prompt semantics.

Use current environment research routed through `runtime/SOURCE_INDEX.md`.