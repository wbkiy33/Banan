# OBS-20260928-019 — Lexical material prompts preserved sheen but induced coarse textile texture

**Date:** 2026-09-28  
**Status:** USER-RUN PRODUCTION OBSERVATION; qualitative comparative test  
**Surface/context:** Magnific Spaces + Nano Banana Pro / sportswear material prompt tuning

## Fixed production context
The same source/reference setup and same target task were used while only the material wording was changed.

Reference product truth from user: polyester sportswear material whose visible textile structure is extremely fine at the target viewing distance; the characteristic surface reads smooth with restrained sheen rather than visibly coarse knit/weave.

## Tested wording and observed outcomes

### A
`The fabric is a dense smooth polyester performance fabric with an ultra-fine, tightly packed surface and a subtle restrained sheen. The textile structure is visually uniform at normal viewing distance, with no visible coarse weave or knit pattern.`

Observed: result remained substantially unchanged from prior coarse-texture failures; conspicuous large glossy textile structure remained visible.

### B
`The fabric is a smooth high-density polyester sports fabric with a very fine compact surface, almost visually textureless, with a soft controlled sheen.`

Observed: coarse textile structure remained, but was somewhat reduced compared with A.

### C
`The fabric is a dense polyester performance textile with an extremely fine uniform surface, no visibly pronounced weave, and a subtle low-gloss sheen.`

Observed: closer to A; coarse visible textile structure remained.

Earlier comparative observations in the same test sequence:
- `dense smooth scuba knit with a subtle restrained sheen` produced a sheen closer to the source but an unrealistically coarse visible knit/texture;
- `dense smooth double-knit performance fabric with soft low-luster reflectivity` produced similarly coarse texture with less sheen and was worse overall;
- `dense technical stretch knit with a smooth compact surface and restrained sheen` produced an even coarser visible knit/texture.

## Current bounded inference
For this exact stack/task, merely adding adjectives such as `ultra-fine`, `high-density`, `compact`, `visually textureless`, or `no visible coarse weave` did not reliably suppress the model's coarse synthetic textile prior once the prompt still invoked broad sports-fabric/knit concepts.

This does **not** prove that wording cannot solve the problem. It narrows the next lexical search toward materially different latent categories/terms rather than stronger repetitions of the same smooth/fine-texture adjectives.

## Next lexical direction
Test category terms that naturally imply continuous filament / very fine-gauge synthetic surfaces rather than generic knit/weave categories. Highest-value candidates:
- `semi-dull polyester filament fabric`;
- `high-density microfilament polyester`;
- optionally `polyester tricot` as a separate sportswear-specific latent category, not as another generic knit wording.

Keep the rest of the generation prompt and inputs fixed.
