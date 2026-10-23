# HIGGSFIELD INSTANT / SOUL — IMAGE REFERENCE & STYLE EXTRACTION

**Date checked:** 2026-10-23
**Type:** fresh external research (vendor primary sources + adjacent published techniques)
**Scope:** Higgsfield Instant browser extension, vendor-described STEAL/Image Reference, Soul 2.0 Moodboards/HEX, and Soul 2 image-to-image API. These are related but NOT the same exact execution surface as Magnific Spaces + Nano Banana Pro.
**Status:** EVIDENCE + UNKNOWN + proposed evaluation; no validated Banan production rule.

## Research question

What visual information does Higgsfield extract from image references; through what mechanism; and which insights can be safely adapted to Banan image analysis, prompting, and authority separation?

## Official-source findings

1. **EXTERNAL_FACT — Higgsfield description of Image Reference/STEAL.** Official 2025-07-22 post states that its Image Reference Tool/extension analyzes *style, lighting, composition*, and reproduces *framing, color, vibe*, using an engine called “Style Trace Extraction & Adaptive Layer” (STEAL). This is a vendor functional/marketing description, **not** a paper, algorithm, network diagram, disclosed features, or a prompt export facility. Source: https://higgsfield.ai/es/blog/Try-the-New-Image-Reference-Tool-Browser-Extension
2. **EXTERNAL_FACT — current extension user-facing scope.** Chrome Web Store describes Soul Recreation and Face Swap, capturing an image from the web and generating an image without writing a prompt. No stand-alone extraction/description output is documented. Source: https://chromewebstore.google.com/detail/higgsfield-instant/oohmjaflbknghbidmaoonmchcodhmkgj
3. **EXTERNAL_FACT — different Soul 2.0 controls.** Vendor help (2026-08-01): personal Moodboards built from coherent images analyze lighting, texture, contrast, color; vendor recommends >=20 relevant images without faces for a strong coherent style. Soul HEX extracts a dominant palette from a reference. Soul ID is a separate trained character identity channel. In Soul 2.0 UI, a reference image disables the manual prompt field. **Do not interpret these separately described products as proof that the Instant extension extracts identical structured features.** Source: https://higgsfield.ai/creator-hub/help-center/ai-models/how-do-i-use-soul-to-generate-images
4. **EXTERNAL_FACT — API evidence.** Soul 2 Image-to-Image API documents image_url + required prompt, optional style_id and custom_reference_id, enhance_prompt; says reference-image prompt processing is always enabled. Described result is a generation request and returned images, **not** a public style description, latent features, or the internal prompt. This API does not establish what the Instant extension itself sends or returns. Source: https://open.higgsfield.ai/models/higgsfield-ai/soul/v2/image-to-image/api-reference
5. **UNKNOWN.** Whether STEAL does a textual image caption, structured scene parse, embeddings, spatial controls, prompt enhancement, hybrid processing, or an alternative; exact weighting between composition and styling; hidden processing stages, reference resolution, style-feature representation, and any prompt export mechanism. No verified vendor technical publication found.

## Mechanistically relevant adjacent research (NOT Higgsfield implementation evidence)

- IP-Adapter uses an image encoder and separate text/image cross-attention conditioning; image conditioning is not reducible to readable text prompts. https://arxiv.org/abs/2308.06721
- InstantStyle disentangles reference style/content in feature space and routes image features to style-related blocks; demonstrates the content-leakage problem. https://arxiv.org/abs/2404.02733 and https://instantstyle.github.io/
- InstantStyle-Plus distinguishes style, spatial structure, and semantic content, with separate preservation mechanisms. https://arxiv.org/abs/2407.00788
- These mechanisms are evidence for **possible architectures** / useful conceptual decompositions only; no transfer of model-specific weights, blocks or latent format to Higgsfield or Nano Banana Pro.

## Banan-relevant interpretation (INFERENCE / proposed analytic representation)

Critical distinction: what an image *depicts* versus *how it is depicted* versus what the **current task authorizes to transfer**. An appealing clothing editorial can mix borrowed subject clothing identity, material, model body, pose, scene, camera and photographic style.

Suggested **offline analysis schema**, not a mandatory new runtime contract:

- Observable scene content / regions and spatial relations (with grounded positions, occlusion and crop if needed).
- Camera/composition cues (viewpoint, scale, perspective; never assert exact focal length from ambiguous visual evidence).
- Lighting cues (direction, softness, relative intensity, local shadow/highlight distribution; avoid inventing exact equipment).
- Palette/tonal characteristics (global look separated from factual SKU color).
- Style/render look (grain, contrast handling, editorial conventions) separated from *physical garment fabric texture*.
- Uncertainty/provenance per attribute (observed / inferred / unknown).
- Transfer selector per current task: preserve / borrow / reconstruct / exclude, respecting PRODUCT, CHARACTER, ENVIRONMENT, SERIES STYLE, shot controls.
- On final execution, translate only task-relevant fields into minimal prompt/ref selection. **Analysis richness is not runtime verbosity.**

Do NOT make a new persistent semantic authority for every observed visual descriptor; SCHEME-002 already separates PRODUCT, CHARACTER, ENVIRONMENT, SERIES STYLE and per-shot POSE, CAMERA, LIGHTING. This is a candidate for improved analysis, not an architecture decision.

## Practical methods to learn more (ordered by evidence value / cost)

A. **Public docs / extension inspection:** inspect installed Chrome extension's manifest/client JS and local DevTools Network while selecting a permitted test image (before any chargeable Generate action). Test whether client sends only image URL/blob and mode/character, any descriptor list, or receives a visible analysis response. Do not expose cookies, access tokens or private photos. Even visible HTTP payloads do not disclose server-side internals. No such inspection has been performed in this research.
B. **Controlled black-box probes** (only if credits/user permission exist): keep target identity, settings, scene and seed if available fixed; change one factor in reference (palette; light direction; crop/composition; physical subject vs style) at a time. Score transferred palette, lighting, layout, pose, incidental clothing / brand leakage. One output does not prove mechanism.
C. **Value-to-Banan comparison:** same authorized reference(s) and Banan target SKU: (1) direct visual style reference; (2) image → explicit, grounded style/composition spec → prompt; (3) both, when exact Magnific Spaces controls permit. Gate first by SKU details/material identity, then camera/light/style fidelity and overall realism. Compare quality and token/image cost; no pre-commitment to a winning method.

## Decision

Potentially high-value approach: style/content/authority disentanglement and selective transfer. **No finding that Higgsfield's internal prompt can be extracted or that equivalent technique has been replicated.** Further study is optional; do not interrupt current production. Do not update PROJECT_CARD, SCHEME-002 or production runtime based solely on this research.
