# OBS-20260928-019 — WINDSTOPPER lexical material tests produce coarse-texture reinterpretation

**Date:** 2026-09-28  
**Status:** USER-REPORTED PRODUCTION OBSERVATION; informal comparative tests, not a fully controlled experiment  
**Surface/context:** Magnific Spaces + Nano Banana Pro / apparel production  
**Material working label:** `WINDSTOPPER`  

## Working-label boundary
`WINDSTOPPER` is the user's Banan project label for this problematic sportswear material class. It is **not** a verified technical composition, weave, membrane construction, or claim that the garment is an official GORE WINDSTOPPER product.

The supplied reference shows the intended material appearance. Exact chemistry/construction remains UNKNOWN unless separately verified.

## Target appearance reported/observed
For the current WINDSTOPPER example, the desired material reads as:
- dense and substantial sportswear textile;
- smooth at normal photographic distance;
- very fine surface structure / weave not visibly resolved as a coarse pattern;
- moderate, restrained sheen rather than matte behavior;
- broad/soft highlight behavior rather than coarse sparkling yarn-level highlights;
- recognizably polyester-like in appearance according to the user.

## Recurrent failure
Nano Banana Pro repeatedly reinterprets this material with an overly coarse, visibly resolved, often shiny textile/knit/weave structure.

This coarse-texture failure is materially wrong even when overall sheen can be approximately similar.

## Lexical probes reported by the user
The following prompt-side descriptions were tried during the current work.

### `dense smooth scuba knit with a subtle restrained sheen`
Outcome:
- sheen comparatively similar/useful;
- surface structure became too coarse and visibly woven/knitted.

### `dense smooth double-knit performance fabric with soft low-luster reflectivity`
Outcome:
- similar coarse texture;
- less sheen than the scuba wording;
- overall worse match.

### `dense technical stretch knit with a smooth compact surface and restrained sheen`
Outcome:
- even coarser visible textile structure.

### `dense smooth polyester performance fabric with an ultra-fine, tightly packed surface and a subtle restrained sheen. The textile structure is visually uniform at normal viewing distance, with no visible coarse weave or knit pattern.`
Outcome:
- coarse shiny textile structure remained;
- explicit `ultra-fine` / `no visible coarse weave` wording did not solve the failure.

### `smooth high-density polyester sports fabric with a very fine compact surface, almost visually textureless, with a soft controlled sheen.`
Outcome:
- coarse texture remained;
- somewhat less coarse than the preceding variant, but still materially wrong.

### `dense polyester performance textile with an extremely fine uniform surface, no visibly pronounced weave, and a subtle low-gloss sheen.`
Outcome:
- similar to the first polyester variant;
- coarse structure remained.

## Evidence-supported conclusion
For this WINDSTOPPER example, the tested lexical families did **not** provide a reliable material lock.

Supported bounded observations:
- `scuba`, `double-knit`, and `stretch knit` language tends to introduce/retain visibly coarse knit/weave structure;
- replacing those category terms with `polyester performance`, `high-density`, `ultra-fine`, `textureless`, or explicit `no visible coarse weave` wording did not eliminate the coarse-texture reinterpretation;
- one wording can alter sheen magnitude or reduce the failure somewhat, but the dominant microtexture-scale error persists.

## What this does NOT establish
This does not prove:
- that no useful lexical term exists;
- that Nano Banana Pro cannot render the material correctly;
- a universal failure for all polyester, windstopper-like, coated, laminated, woven, or knitted materials;
- the causal mechanism inside the model;
- that the source garment's technical material class has been identified.

## Production consequence accepted by the user
Stop dedicated vocabulary-search testing for now.

Future WINDSTOPPER material experiments should be embedded opportunistically into real production tasks rather than interrupting production with standalone lexical probes.

When a production variant improves or worsens material fidelity materially, record the useful evidence and update the WINDSTOPPER handling knowledge.
