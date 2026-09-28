# WINDSTOPPER MATERIAL HANDLING

**Status:** OPERATIONAL_RULE  
**Scope:** Banan / Magnific Spaces + Nano Banana Pro apparel tasks where the user or current case identifies the garment material as `WINDSTOPPER`  
**Updated:** 2026-09-28  
**Confidence:** medium for production handling; low/UNKNOWN for exact textile taxonomy or composition

## Meaning of `WINDSTOPPER` in Banan
`WINDSTOPPER` is a **project working label** for a recurring problematic sportswear material class.

It does **not** by itself assert:
- exact fiber composition;
- knit vs woven construction;
- membrane/lamination structure;
- a specific commercial fabric;
- official GORE WINDSTOPPER / GORE-TEX INFINIUM product identity.

When the user says a garment is WINDSTOPPER, activate this handling profile and take exact material appearance from current authoritative visual evidence.

## Visual target for the current established class
Typical target cues from the accepted example:
- dense, substantial sportswear material;
- smooth apparent surface at normal fashion-photography distance;
- extremely fine surface structure, without visibly coarse yarn/weave/knit pattern;
- moderate restrained sheen;
- broad soft highlight transitions rather than glittery/coarse yarn-level specular pattern;
- material remains clearly textile and photographic rather than plastic, vinyl, satin or CGI.

These are visual production cues, not a technical textile specification.

## Known Nano Banana Pro failure mode
A recurring exact-stack failure is **coarse-texture reinterpretation**:
- large visible knit/weave/grain appears where the source reads smooth;
- individual yarn-like structure becomes too prominent;
- highlights may attach to that coarse structure and create a shiny woven/knitted look;
- overall sheen can look approximately plausible while microtexture scale is still wrong.

For WINDSTOPPER, a visually wrong texture scale is a gating PRODUCT/material failure even if the image is otherwise attractive.

## Lexical evidence boundary
Do not assume that naming a plausible textile family will lock the material.

Current observed weak/failing families include:
- `scuba knit` — sheen can be relatively close, but coarse visible structure appears;
- `double-knit performance fabric` — similar coarse structure, with reduced sheen in the observed run;
- `technical stretch knit` — coarse structure became stronger;
- `smooth/dense/high-density polyester performance fabric` with `ultra-fine`, `compact`, `textureless`, or `no visible coarse weave` wording — coarse structure persisted, though one high-density wording reduced it somewhat.

Therefore these phrases are **not banned**, but they are not trusted material locks and must not be treated as established fixes.

Evidence: `02_EMPIRICAL/OBS-20260928-019_WINDSTOPPER_LEXICAL_MATERIAL_TESTS.md`.

## Production rule
For WINDSTOPPER work:

1. **Visual evidence remains primary.** Preserve material appearance from the best current source/reference rather than replacing it with a guessed textile category.
2. **Do not infer technical composition from appearance alone.** If composition is required, obtain independent product/source evidence.
3. **Activate material-sensitive QC.** Check texture scale, sheen magnitude, highlight width/softness, color and behavior across curved/folded regions separately from generic photorealism.
4. **Treat coarse visible weave/knit as a known failure.** Do not accept it merely because the image is sharp or glossy.
5. **Allow folds, shadows and highlights to change with pose/camera/light**, but the material identity and characteristic surface response must remain recognizable.
6. **Prefer branching from the best accepted authority/anchor.** Avoid unnecessary output-to-output regeneration chains that can accumulate drift.
7. **Do not stop production for standalone vocabulary hunting.** Try prompt wording, reference packaging, lighting or other controls opportunistically on real tasks where they have production value.
8. **Record materially useful discoveries.** A wording/reference/light setup that repeatedly improves or worsens WINDSTOPPER fidelity should be captured as evidence before becoming a stronger rule.

## Practical prompt posture
Runtime text should remain task-specific and short enough not to compete with visual truth.

Use targeted material wording only when it addresses an observed failure. A useful generic correction concept is:

`preserve the exact material appearance from the reference; keep the surface visually smooth and fine-scaled at normal photographic distance, with restrained sheen and no exaggerated coarse textile grain`

This is a candidate correction, not a guaranteed solution.

Do not serialize a long speculative textile description merely to sound precise.

## QC checklist
When WINDSTOPPER is gating, inspect:
1. exact SKU/construction;
2. material texture scale — coarse weave/knit must not be invented;
3. sheen magnitude — neither flattened nor exaggerated;
4. highlight breadth/softness and roll-off;
5. color stability;
6. material behavior on sleeves, torso, thighs and other curved/folded areas;
7. absence of plastic/vinyl/satin/CGI reinterpretation;
8. overall photographic realism.

## Evidence basis
- `02_EMPIRICAL/OBS-20260926-018_DISTINCTIVE_MATERIAL_FIDELITY_AND_SINGLE_ANCHOR_REQUIREMENT.md`
- `02_EMPIRICAL/OBS-20260928-019_WINDSTOPPER_LEXICAL_MATERIAL_TESTS.md`
- `03_RESEARCH/MATERIAL_APPEARANCE_SINGLE_ANCHOR_STRATEGY_20260926.md`

## Current experimentation policy
Dedicated lexical search is paused by user decision.

Further material experiments are production-embedded: when WINDSTOPPER appears in a real case, use the current best evidence, try justified alternatives when useful, compare against the accepted visual truth, and persist only meaningful observations/results.
