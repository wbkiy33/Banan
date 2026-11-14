# Nano Banana Pro — control beyond textual wording
Checked 2026-11-14. Research only; no exact-stack validation or new production rules.

## Documented surfaces
- [Google Pro guide](https://blog.google/products-and-platforms/products/gemini/prompting-tips-nano-banana-pro/): multiple image inputs with distinct roles; up to 14 varies by surface. [Google Cloud examples](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana): sketch for geometry, fabric sample for texture; conversational refinement and semantic localization. [Gemini API](https://ai.google.dev/gemini-api/docs/image-generation): multi-turn editing and output configuration. Do not infer dialogue state in Spaces.
- [Spaces Image nodes](https://www.magnific.com/ai/docs/image-nodes): multiple references via Image port, model-dependent settings, separate editors including Change Camera Angle. Generic Seed/Guidance/Strength listings do not establish Nano Banana Pro exposure. [Spaces Text nodes](https://www.magnific.com/ai/docs/text-nodes): dynamic UI mentions; a literal @name is not proven image binding.
- [Magnific API Pro](https://docs.magnific.com/api-reference/text-to-image/post-nano-banana-pro): reference_images can carry text per image. No seed field found on the documented endpoint; does not establish anything about hidden internals or other surfaces.
- [Magnific Image Editor](https://www.magnific.com/ai/docs/image-editor): separate Visual drawing mode and selection masks. Not proof of a native mask port or exact backend on Spaces Pro.

## Independent evidence
[VIBE paper](https://arxiv.org/abs/2602.01851) and [examples/results](https://vibe-benchmark.github.io/): annotated raster inputs with boxes, arrows, sketches; Pro tested on selection, morphology and causal edits. Aggregate scores differ across task classes (84.83 deictic; 65.46 morphological; 45.17 causal); benchmark scores, not production success probabilities. Demonstrates visual instruction following, not strict geometry or pixel preservation.

## Candidate use and limits
Separate visual truth (approved product/identity/texture), visual instruction (target region, direction, silhouette), and spatial proposal (photobash, rough 3D render, perspective guides). Pose skeleton/depth map as raster is not native ControlNet. Clean input plus aligned annotated copy vs annotated-only is a test, not a rule. Pixel-noise input is visible image data, not a seed or a documented sampler-noise injection. Native Pro controls for pose/depth/edges, image weights and pixel-exact locked regions in Spaces not established in reviewed docs. No published exact Pro sampling/noise initialization established here.

## First candidate comparison
Same clean product anchor, same task text, settings and repeated draws: A anchor only vs B anchor + aligned annotated copy, testing localization on a visible seam/label region. QC: intended change, unchanged SKU/material and non-target areas, no markup copied. Separately test rough 3D proxy for new composition or camera rather than mixing with the localization experiment.
