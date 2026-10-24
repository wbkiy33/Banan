# Photoshop CS6 fabric texture repair, synthesis, transfer — scoped research

**Checked:** 2026-10-24
**Scope:** Banan / apparel photo and AI-generation artifact repair, user's Photoshop CS6, Windows/Hermes potentially external file execution.
**Knowledge status:** EXTERNAL_FACT (cited sources), INFERENCE, HYPOTHESIS and proposed experiments; NO CS6 exact-install test, NO Banan experiment completed, NO production rule.
**Non-actions:** Nothing installed or modified in user's Photoshop/Hermes/Magnific; no active production schemes changed.

## Problem decomposition and vocabulary

- **Texture repair**: eliminate local defect while retaining original surrounding product/material truth.
- **Texture synthesis**: grow new plausibly similar texture from a small representative sample (not necessarily periodic tiling).
- **Seamless tile**: opposite edges of a bounded patch match; *does not imply absence of detectable repetition in a large fill*.
- **Texture/material transfer**: position and deform sampled fabric appearance onto existing garment surface, retaining shape/folds and matching photograph illumination.
- **Inpainting**: estimate missing pixels from context. Unlike true SKU recovery, output is plausible rather than necessarily physically correct.
- **Retouch-frequency decomposition**: spatial frequency layers separate *scales of pixel variation*, not independently measured textile albedo/BRDF/lighting. High-frequency data includes threads + noise + seams + highlights + AI artifacts; moving it can corrupt original SKU/material.

**Critical model (INFERENCE):** final visible textile appearance conflates microstructure, weave direction/perspective, surface geometry/folds, diffuse color, specular reflection, lighting, shadows, camera/compression/noise. A small flat-looking crop can be an effective source for uniform fabric; glossy anisotropic/sheer/mesh/fur/knit materials and folds demand more information and localized mapping. Material texture, larger folds, highlights, details and background must not be overwritten indiscriminately.

## Verified Photoshop CS6 functionality (original 2012 documentation)

- Pattern Stamp with selected user pattern, configurable brush, opacity/mode and **Aligned** (continuity between strokes); Define Pattern; fill selection/pattern.
- Filter > Other > Offset with Wrap Around, Repair center seams with Clone Stamp / Healing / CS6 Content-Aware Patch/Fill. Inspect at least a 3x3 tiling preview: avoid obvious repeated defects.
- Clone Source panel: **five sources**, scale, rotate, flip and overlay; these capabilities are present in CS6, not a current-only feature.
- CS6 Content-Aware Patch and Move with options to preserve pattern structure. CS6 also has Content-Aware Fill; do NOT conflate this with the later dedicated CC Content-Aware Fill workspace or Generative Fill.
- Filter > Distort > Displace from grayscale PSD map; use low displacement to make patterned layer follow coarse fold luminance structure. This is pixel displacement, **not** physically correct texture/reflectance reconstruction or a promise to solve fine-grain directions.
- CS6 ExtendScript JSX / Actions / Action Manager are available for **repeatable setup, layers, duplicates, masks, exports, offset/fill/filter action replay**; interactive retouch, brush strokes and judgement are not fully automated. CS6 does NOT support UXP Script/Plugin, Pattern Preview CC, or Generative Fill.

Primary:
- CS6 original user guide https://help.adobe.com/archive/en/photoshop/cs6/photoshop_reference.pdf (painting with pattern, source clone, repair, offsets, displacement).
- Adobe version scope for CS6 Content-Aware Patch https://helpx.adobe.com/photoshop/using/content-aware-patch-move.html
- Adobe Pattern Stamp current description, cross-checked against original CS6 guide https://helpx.adobe.com/photoshop/desktop/apply-painting-techniques/create-fill-with-patterns/use-pattern-stamp-tool-for-hand-painted-look.html
- Adobe displacement explanation https://helpx.adobe.com/photoshop/desktop/effects-filters/artistic-stylize-filters/apply-distortion-and-stylize-filters.html
- Concrete seamless workflow example https://www.rendernode.com/creating-seamless-tileable-textures-in-photoshop/ (secondary technique; not a benchmark)

## Example professional/research workflows

1. **Tile repair**: texture crop -> level/correct color gradient -> Offset half-tile -> heal displaced center seams -> tiled 3x3/5x5 preview -> Define Pattern/Pattern Stamp masked layer. Sources: CS6 guide and https://support.expressa.studio/tutorial/generating-material-maps-a-guide-to-seamless-tile-textures/ .
2. **Retouch with multiple donor patches**: CS6 Clone Source 1-5, samples from same image or reference doc; align scale/angle/weave, overlay; localized Clone/Healing; nondestructive duplicate. Source original CS6 user guide, section Clone Source.
3. **Image quilting**: use small donor sample; choose multiple overlapping source patches; minimum-error seam blending and variations -> large synthetic texture; external algorithm and Python CLI; output imported as texture layer in CS6. Original research https://people.eecs.berkeley.edu/~efros/research/quilting.html ; independent implementation https://github.com/rohitrango/Image-Quilting-for-Texture-Synthesis ; second independent app https://github.com/kasra-sia/object-removal-and-inpainting .
4. **Fabric pattern transfer/displacement**: after tile/synthesis, map chosen scale/direction and lightly displace using grayscale fold map; color/blend/mask integrate original shading, test no print-like flatness. Applied industry example https://www.brentgalloway.me/blog/how-to-use-displacement-maps-to-mockup-your-t-shirt-designs . Limitation: mockup graphics are not evidence of high-fidelity material reconstruction.
5. **Multiscale/frequency retouch**: protect original shadows/folds, edit contaminated local frequency bands in areas of realistic donor weave, avoid smoothing grain or moving seam geometry. Professional examples https://www.lisacarney.com/basic-frequency-sep and https://learn.proedu.com/programs/advanced-texture-cleanup-retouching-with-fs-2-0 . This is retouch methodology, not automatic correct-material inference.
6. **Contextual inpainting/texture transfer** GIMP Resynthesizer's Heal Selection uses surrounding source 'corpus'; synthesizes from source pixels, not necessarily true reconstruction. Source code https://github.com/bootchk/resynthesizer/blob/master/PluginScripts/plugin-heal-selection.py ; algorithm https://github.com/bootchk/resynthesizer/wiki/About-the-algorithm ; independent Windows support uncertain / not bundled upstream.
7. **Advanced material tiling reference, not CS6 native:** Adobe Substance 3D Sampler's Auto Tiling is described as particularly useful for textiles and **requires minimum 3x3 repeats** in input; Make it Tile & Tiling alternatives with seam controls; Image to Material AI generates estimated Normal/Height/Roughness from one photo, not true measured PBR or inherently an improvement to 2D clothes. Sources https://experienceleague.adobe.com/en/docs/substance-3d-sampler/using/filters/tools/auto-tiling ; https://experienceleague.adobe.com/en/docs/substance-3d-sampler/using/filters/tools/tiling ; https://experienceleague.adobe.com/en/docs/substance-3d-sampler/using/filters/tools/image-to-material .

## One notable adjacent candidate: G'MIC in CS6

Official G'MIC distribution has **Windows CLI / stand-alone / Python and Photoshop 8bf plug-in**; installation guide explicitly covers Photoshop CS6 folders. Current G'MIC stable shown 4.0.6 (2026-10-14). Host plug-in release may differ from engine version, **actual success with user's CS6 architecture and exact build UNKNOWN**; no installation attempted. Requires separate filter-by-filter testing; do not claim a specific inpainting/quilting filter handles Banan fabric without empirical comparison.
- https://gmic.eu/download
- https://gmic.eu/reference/installing_the_g_mic_qt_plug_in_for_8bf_hosts.html
- https://github.com/0xC0000054/gmic-8bf

## Suggested segmentation/repair boundary and representation

- Distinguish [A] clean microtexture donor, [B] garment outline and exact construction, [C] visible shadows/folds, [D] highlights/specular, [E] mask of damaged area.
- Use **same SKU donor** ideally same photoshoot/material and appropriately matching viewing scale; sample from a different garment/color only as a clearly marked approximation, never promote material truth.
- For uniform woven technical nylon: small clean donor -> check tile periodicity / quilting -> aligned pattern layer -> restrict to damage -> preserve original coarse lighting and seams.
- For a dark glossy jacket: flat repeated texture risks plasticized or uniform print appearance; donor must account for highlight roughness and weave direction. Treat dark-on-dark defect with hand control of specular/contrast.
- For perforated mesh, knit, directional ribs, embroidery, fur: simple seamless repeats/overlay have higher false structure risk; use geometry-aware sampling and preserve holes or strands.
- Do not use frequency separation as a synonym of reflectance decomposition; no PBR map is a physical truth from a single fashion image.

## Candidate scoped scripts for CS6 (not yet built)

1. **Material donor preparation**: duplicate selected ROI, perspective normalization as needed, lighting-gradient check, run Offset with Wrap Around and store editable PSD; keep captured source and source SKU noted.
2. **Tile validation**: create 3x3/5x5 repeat on separate doc and export overview; highlight repeating landmarks and contrast seams. Technical QC can run via external ImageMagick but pixel metric alone not visual material fidelity.
3. **Texture painting setup**: prepare named source/pattern layer, grouped damage mask, simple blending candidates (Normal / Luminosity / Soft Light etc.; avoid assumption of universal winner), black/white/normal zoom QC.
4. **Donor comparison**: existing CS6 Clone Source transform and source overlays; script/Action for setup only.
5. **Selective frequency restoration**: create multiple source-frequency candidates on copied layers for inspection, avoiding unqualified 'one-action fix'.

## Controlled test proposal (NOT RESULTS)

One Banan photographic original with clean same-material source plus one AI output with localized material defects. Lock geometry/composition/lighting/target size, compare:
A: manually Clone/Healing and preexisting frequency separation.
B: small seamless tile + Pattern Stamp/masked pattern fill + fine clone correction.
C: image quilting / patch-based synthesis generated externally then CS6 blending.
D: if needed, weak Displace based on folds/soft map; evaluate B vs B+D on exactly same tile.

Gating QC: (i) same SKU color/material character (ii) thread size/orientation continuity (iii) no repeated seams/landmarks (iv) folds and highlights remain real (v) seams/zips/pockets protected (vi) no posterization/ringing/blur (vii) hands-on edit minutes and repeatability. Save rejects. Try dark reflective woven nylon and a more regular matte fabric as two different evidence classes before any transferable production recommendation.

**Near-term decision:** Use native CS6 features + a controlled proof on one real damaged fabric. Treat G'MIC, quilting, Substance Sampler as next-tier hypotheses, not required new installations. Git research only; current production untouched.
