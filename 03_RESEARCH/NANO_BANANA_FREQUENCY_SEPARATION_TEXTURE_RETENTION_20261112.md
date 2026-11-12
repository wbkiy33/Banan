# Nano Banana + frequency separation / faithful material texture — scoped external research

**Checked:** 2026-11-12
**Type:** external research / community observations / technical hypothesis
**Status:** research only, NOT an exact-stack validated Banan workflow.
**Scope:** photographic product/material detail preservation during or after generative editing. No SKU-specific findings. No tool installation, no product output, no experiment run.

## Bottom line

1. **Direct evidence that AI relighting + frequency separation works in community workflows:** published ComfyUI IC-Light product-relight workflows, with user-reported examples and a later technical node implementation. This validates *existence of a practical adjacent approach*, not quality/fidelity in Magnific Spaces + Nano Banana Pro.
2. **Direct evidence of a robust, tested Nano Banana Pro + frequency-separation workflow for commercial apparel materials in Magnific Spaces:** NOT FOUND / UNKNOWN; do not interpret search non-discovery as proof of nonexistence.
3. **Structural mismatch is the crucial gating condition:** high-frequency transfer can preserve visible source texture only where the original and generated pixels/geometry correspond; new camera angles, poses, folds, or nonrigid warps require registration, local mapping, or donor synthesis. Frequency separation does NOT extract the true physically invariant fabric material.
4. **Competing simple alternative:** selective original-product compositing with a mask and local color/lighting correction may preserve more actual SKU truth when the subject geometry stays fixed. FS is a test candidate, not necessarily the default.

## Sources and claims

### 2024 ComfyUI IC-Light product relight
- 2024-05-18 r/comfyui "Frequency separation / union workflow" (author's node-graph approach; acknowledged some precision loss): https://www.reddit.com/r/comfyui/comments/1cuuz1u/
- 2024-05-19 r/comfyui "Product Relight with native Frequency Separation to keep the details"; claims user-mask blend of source high frequencies with AI-relit image: https://www.reddit.com/r/comfyui/comments/1cuy3w0/
- 2024-05-20 follow-on with examples + tutorial: https://www.reddit.com/r/comfyui/comments/1cwei72/ ; https://www.youtube.com/watch?v=3N0vvmAoKJA
- Historical OpenArt workflow: https://openart.ai/workflows/risunobushi/product-photography-relight-v3---with-internal-frequency-separation-for-keeping-details/YrTJ0JTwCX2S0btjFeEN — as checked 2026-11-12, public URL redirected to the OpenArt home page. Availability/downloadability of original graph UNKNOWN.
- 2024-06-02 custom node follow-on, mask/HSV/RGB discussion and caveat on harsh relighting contrast: https://www.reddit.com/r/comfyui/comments/1d6iygm/
**Evidence:** author-reported implementation/results and responses, not a controlled benchmark; adjacent model IC-Light, not Nano Banana.

### Code-supported modern implementation
- https://github.com/Nekodificador/ComfyUI-NKD-Basic-Tools
- https://github.com/Nekodificador/ComfyUI-NKD-Basic-Tools/blob/master/docs/frequency-separate-combine.md
- https://github.com/Nekodificador/ComfyUI-NKD-Basic-Tools/blob/master/nkd_frequency.py
Current published Frequency Separate/Combine nodes support Gaussian/Guided/Rolling Guidance/Median split choices, Divide/Subtract frequency representation, linear-light mode, luminance/RGB details, radius, mask, recombination. Node docs describe classic source high-frequency + target relit base pattern. This is source-code/documentation evidence of functionality; NOT a Banan successful test.

### Nano Banana direct community experience
- 2026-10-07 r/nanobanana user reports false "vermicelli" surface textures when placing photographed 8k-TIFF furniture into generated interior; comments propose mask compositing and texture cloning; NOT a solved FS case: https://www.reddit.com/r/nanobanana/comments/1x09ujk/
- 2025-12 r/photoshop users report Nano Banana Pro editing degrading high-resolution photographs; masking result back into the original was suggested; reported partial success, not quantified and Photoshop integration is distinct from Spaces: https://www.reddit.com/r/photoshop/comments/1pcmpc2/
- 2026-09-04 case of generating with Google's Nano Banana (not certified Pro) followed by Photoshop texture/DoF/grain layers, with before/after illustrations; not an FS demo and not SKU-verification: https://note.com/ycs_graphics/n/nca256d52c6ae?hl=en
- 2026-09-14 Astria Photoshop Nano Banana Plugin v2 documents feathered partial edit/compositing and layer separation, NOT frequency decomposition; requires Photoshop 2025 version 26+: https://www.astria.ai/updates/96

### Professional adjacent
- 2026-05-05 Beeble/Foundry Nuke relighting tutorial explicitly includes frequency separation to recover texture, resolution matching, roto, regraining: https://beeble.ai/blog/ai-relighting-in-nuke-with-beeble-switchx-tutorial
- 2024 GitHub IC-Light feature request proposes preserving original HF: https://github.com/lllyasviel/IC-Light/issues/42

### Research
- 2025 arXiv benchmarking Nano Banana Pro on 14 tasks / 40 datasets: subjective visual quality vs poorer reference-based fidelity; do not interpret synthetic HF as source material truth: https://arxiv.org/abs/2512.15110
- 2026-05-28 arXiv proposed "structure-preserving GenAI fusion" addresses alignment, content shifts, texture hallucination and low source-resolution; experiments are reported but code was NOT released in the inspected paper version: https://arxiv.org/abs/2605.30437

## Transfer hypothesis: test in Banan exact stack

**Candidate A (same geometry):** original (O), Nano Banana in Magnific output (G) with stable product silhouette/perspective, align resolution and registration, region-mask the product, blend O high-frequency residual onto G low-frequency/target tonal base. Protect seams/logos and treat dust, digital noise, specular gradients separately. Verify 1:1 and print/export scale. Baselines: (0) G alone, (1) unchanged original product composited against generated background, (2) selective original-HF recombination onto G, (3) small local clone/heal of original material. Keep time and fidelity QC.

**Candidate B (new pose/view):** global HF transfer inappropriate without correspondence. Test local donor weave with scale/direction/warp registration; admit unseen surfaces are reconstruction not recovered original material. Compare directly against G and original-material crop; check fold direction, material grain, highlights, logos, mesh and seam detail. No promise that FS resolves view/pose changes.

**Material caveat:** HF is high spatial frequency, not a pure "material texture" measurement: it may contain dust, sensor/compression noise, stitching, edge contrast and lighting effects. LF is not pure illumination/albedo either. Frequency radius/working color space/masks are experimental factors; no universally optimal fixed opacity or radius.

**Scope boundary:** Can export generated images from Magnific Spaces and perform Photoshop CS6 composites with classic frequency separation; Nano Banana/Spaces does not need an exposed frequency node. Code-supported ComfyUI advanced nodes are separate tools, not functions guaranteed within Magnific Spaces. User's prior Photoshop CS6 material-work research: `03_RESEARCH/PHOTOSHOP_CS6_FABRIC_TEXTURE_REPAIR_SYNTHESIS_20261024.md`.

**No experiment executed; no measured win rates or universal rule.**
