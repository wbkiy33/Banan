# From garment photo to faithful, clean, neutral, scalable fabric swatch — independent research

**Checked:** 2026-10-24. **Scope:** Banan exact-SKU apparel reference-material extraction, NOT Photoshop scripting or changing Banan runtime topology.
**Status:** EXTERNAL_FACT / INFERENCE / HYPOTHESIS / planned controlled trials. **No exact-Banan experiment run.** Does not create an operational rule or replace existing production materials.
**User intent:** Extract a high-quality *neutral*, flat-looking, evenly illuminated, defect-free, plausibly seamless *material specimen* from a photograph of the same garment, to reuse as a trustworthy source for later restoration/transfer. Often source has folds, harsh lighting/highlights, one-off dust/speck and perspective; normal seamless edge-blending or frequency separation inadequate. Evaluate specialized professional software, AI generative models, and GitHub tools; defer scripts until algorithms demonstrate quality.

## Distinctions / physical limitations

1. Correct SKU material: preserve observed weave frequency/orientation, yarn/mesh topology, hue, scale, surface character; an attractive analog is NOT exact.
2. *Flat swatch* is an estimated canonical view, not necessarily physically recovered ground truth. A single image embeds reflectance/illumination/shape/camera/color processing: intrinsic decomposition and highlight removal are ill-posed. Shadows may encode shape and true relief; texture de-lighting can wash out intrinsic dark yarns. Physically shiny anisotropic satin/nylon cannot be fully represented by a flat RGB albedo tile; roughness/normal maps are model estimates.
3. Requirements are independent: donor cleaning (particles), perspective/warp correction, large-scale brightness/chroma equalization, fold reduction, seamless X/Y boundaries, absence of periodic landmarks at 3x3/5x5/10x10, *coverage without hallucinated SKU microgeometry*. A seamless tile can still have strongly repeated specks/bright patches.
4. Distinguish source-faithful **recombination/patch-based synthesis** from model-guided **new generation**. Generative result may be visually convincing yet wrong fiber count/weave, holes, sheen etc.; an unspecific text prompt may not bind true SKU.
5. Most source-material authoring software is built for 3D/PBR. Banan's immediate need is a clean 2D swatch; normal/roughness/height maps are optional estimated information, not proof of material truth. A downstream object transfer is another task.

## Most relevant specialized software — verified capabilities

### Adobe Substance 3D Sampler 6.x
- As of 2026-09-24, release 6.0.4 according to official release history: https://experienceleague.adobe.com/en/docs/substance-3d-sampler/using/release-notes/all-changes
- **Fold Remover** (introduced 5.1 in Aug 2025): remove folds/wrinkles from *fabric materials*; radius, local details, tiled input, custom mask; documentation offers Normal/Height overrides; test effect on base color/photographed sample and microdetail, do not claim it truly geometrically unfolds arbitrary worn garments: https://experienceleague.adobe.com/en/docs/substance-3d-sampler/using/filters/adjustments/fold-remover
- **Equalize** controls large-scale illumination/color contrast, radius, local details, per-channel target and mask; https://experienceleague.adobe.com/en/docs/substance-3d-sampler/using/filters/adjustments/equalize
- **Delight (AI Powered)** automatically removes baked illumination information from basecolor; AI-powered Image to Material already incorporates delight/equalization and derives estimated roughness/height/normal; https://experienceleague.adobe.com/en/docs/substance-3d-sampler/using/filters/tools/delight-ai-powered ; https://experienceleague.adobe.com/en/docs/substance-3d-sampler/using/filters/tools/image-to-material
- **Clone Stamp** corrects local dirt/defects, with controlled mask, source, scale/rotate/flip and blend; https://experienceleague.adobe.com/en/docs/substance-3d-sampler/using/filters/tools/clone-stamp
- **Auto Tiling** dedicated to structured textile pattern, requires >= 3x3 repeat units in input, region of interest can reject areas with defects; completely local filter; https://experienceleague.adobe.com/en/docs/substance-3d-sampler/using/filters/tools/auto-tiling
- **Tiling** and **Make It Tile** are independent more general alternatives for source lacking auto-detectable repeat. Make It Tile has Spots Removal but specifically for seam artifact, *not* general speck removal; https://experienceleague.adobe.com/en/docs/substance-3d-sampler/using/filters/tools/tiling ; https://experienceleague.adobe.com/en/docs/substance-3d-sampler/using/filters/tools/make-it-tile
- **Image-to-Texture (Firefly beta)** from reference produces four proposed tileable square textures. **Generated inspired variation not pixel-preserving de-lighting.** Adobe account / Adobe version only, not Steam; credits beta-free per docs but license/entitlement must be checked. https://experienceleague.adobe.com/en/docs/substance-3d-sampler/using/features-and-workflows/generative-workflows ; https://experienceleague.adobe.com/en/docs/substance-3d-sampler/using/release-notes/version-4-4-substance-3d-sampler
- Adobe tutorial for photographed textile: use Image-to-Material, crop, Equalize, Clone Stamp and inspect tiling: https://www.adobe.com/us/learn/substance-3d-sampler/web/image-to-material
- Separate Adobe tutorial with non-tileable microfiber, prioritizes large/medium/fine detail controls and Equalize: https://www.adobe.com/learn/substance-3d-sampler/web/openpbr-new-features-6-0
- Adobe vendor descriptions are feature confirmation, not Banan performance benchmarks.
- 6.x includes reported color problems in Auto Tiling for red surfaces in 6.0.1 release notes; small risks matter for Banan, test color/ICC.

### PixPlant 5 (FaronStudio)
Official FAQ: https://www.pixplant.com/faq.php/help/index.html (search indexed; direct site may 403).
- **Tiling Synth**, seed wizard for perspective/angle alignment, Equalize Seed: Light & Color, mask out arbitrary donor locations (e.g., dust/speck), generate variants with nonidentical tiling and partial area re-generation, select pattern for grid fabrics or turn tiling off for large non-periodic source.
- Best source has many examples/repeats and limited harsh lighting; software says to exclude damaged areas and equalize light first; it cannot invent trustworthy fine-thread data absent in input.
- Standalone Windows plus 64-bit Photoshop 8bf integration exists; compatibility with user's **CS6 binary** not proven; standalone trial should be evaluated separately from host. Plugin interface can only return edited image at original size, extra exports must be saved to disk, per official FAQ.
- Paid licenses incl. Freelancer allow commercial use for one-person business, internet activation; exact pricing/trial on 2026-10-24 **UNKNOWN** due inaccessible official checkout; don't invent a number. This is specialized texture synthesis, not necessarily generative AI.

### Open/no-install classical algorithms (source-constrained)
- **Image Quilting**, Efros/Freeman 2001: collage of overlapping donor patches plus minimum-error seam. Reproduced in code: https://github.com/kasra-sia/object-removal-and-inpainting (2025 student implementation outputs 2400px; author examples not cloth SKU); https://github.com/AirGuanZ/ImageQuilting (MIT C++ CLI) ; https://github.com/SuyanshKhanna/Texture_Synthesis . Small source can repeat distinguishable landmarks; advanced candidate should support excluded-source mask and brightness normalization. No model/GPU needed. Inpainting and defect removal are separate.
- A GitHub repository is not by itself a ready-for-production Windows EXE; assess install/maintenance/licenses and whether input mask is supported.

### Neural research tailored to textile swatches (not ready desktop tools)
- **TiPGAN** cloth digitization and intrinsic-prior tileable textures, CAD 2025, repo https://github.com/VickyHEHonghong/TiPGAN and DOI https://doi.org/10.1016/j.cad.2025.103866 ; CUDA 11.8 and Python3.10 environment documented, per-source train step and checkpoints; do **not** call a single-upload one-click service. License not clearly provided in root repository, verify model weights/training licensing before commercial production. Author demo is not exact-SKU fidelity evidence.
- **Textile Generation based on Diffusion Models**, Bologna thesis project https://github.com/federicadigiaimo/textile-generation (GPL2; SD1.5 + IP-Adapter, 256x256 -> 1024x1024, toroidal noise rolling/circular padding; runs via Jupyter notebooks, author tested NVIDIA Quadro P4000); source-conditioned generative hypothesis, not proof yarn topology preservation. May produce stronger aesthetics and fewer wallpaper repetition artifacts, but drift risk.
- **FabricTryOn**, contextual tile augmentation for fabric-from-photo and garment retargeting: https://style3d.github.io/fabric_tryon/ . Source of relevant research mechanism but garment transfer is adjacent and not itself a swatch service. Version and release accessibility to check before trying.
- **Material Anything (CVPR 2025)** estimates PBR for 3D meshes/UV using Blender/PyTorch, not a small-photo-to-swatch tool: https://github.com/3DTopia/MaterialAnything ; **MatSwap (2025)** realistic insertion of chosen flat material into image, downstream not source preparation: https://research.adobe.com/publication/matswap-light-aware-material-transfers-in-images/ ; do not deploy for this step.

### Low-overhead web / prompt alternatives
- Existing Magnific Spaces Nano Banana Pro: can test *hypothesis* of image-conditioned rectification/flat neutral relighting and creating seamless tile from one attached source crop. Generated RGB is reconstructed/predicted, not physically measured SKU; keep unchanged input for microdetail QC and do multiple outputs. Do not claim exact repeatable seamless output simply because prompt includes 'seamless'; require pixel-edge checks and tiled preview.
- Adobe Sampler Firefly Image-to-Texture above is a specialized AI reference-conditioned route, materially distinct from generic image edit prompt.
- Web browser tools such as https://www.playtex.ai/image-to-texture-generator advertise perspective + uneven-light correction + tile preview; free allowance says one-time 5 credits and 1k (as checked Oct-2026), privacy/upload/licensing/security/trust is unverified; do not upload confidential client assets before policies validated. Simpler local/browser tilers (https://labs.xo3d.co.uk/texture-tiler/) fix edges but not necessarily source lighting, defects or exact SKU.

## Community evidence (not controlled benchmarks)
- Adobe individual fashion denim cloth advice used Sampler to make denim tile/normal/height, commenter later reported success: https://www.reddit.com/r/Substance3D/comments/1fsa5w4
- Reddit 2026 user asked for tile variation from too-small donor; commenter suggested PixPlant, user appreciated suggestion (not independent output quality proof): https://www.reddit.com/r/archviz/comments/1vbraxc/solution_for_tileable_texture_generation_needed/
- Another user reported Sampler Auto Tiling not recognizing a pattern; recommended ordinary Tiling fallback: https://www.reddit.com/r/Substance3D/comments/1pmdd65/how_do_i_remove_this_seam/
- Separate caution: some professional artists still prefer Photoshop manual repair for difficult source photographs: https://www.reddit.com/r/Substance3D/comments/1fu3f5i

## Suggested controlled comparison — NOT EXECUTED

Select three donor types with source-provenance:
A regular cotton/poly weave with true clear 3x3 repeats;
B dark glossy technical woven nylon, anisotropic/multi-directional highlights;
C mesh or distinctive patterned cloth (pores/rib alignment).

Preserve one original (RAW/JPEG, correct ICC, exact source pixel dimensions and true source scale if known); one independent non-defect source or repeat crop if available; marked donor exclusions; evaluate the *same source* with:
1. Source-only reproducible baseline: minimal source crop + illumination equalization + manual dust correction and Offset/Tile.
2. PixPlant Tiling Synth: exclude dust, Equalize seed light/color, compare repeat preview and large non-tiled option.
3. Sampler: material-aware Equalize/Delight, Fold Remover where compatible, Clone, Auto Tile (only if source has 3x3 pattern), or Tiling/Make It Tile fallback; compare Source vs AI Image-to-Texture *separately* as fidelity-critical variable.
4. Open-source image quilting/patch match on the same cleaned donor; baseline CPU path.
5. Spaces Nano Banana Pro photo-to-flat-swatch output: instructions for no new print/weave, neutral light, no garment folds/seams/logos/dust, and request seamlessly tileable patch; treat as generative variation; never a ground truth.

QC to predeclare: (i) weave/knot count, direction, and spatial frequency vs real donor; (ii) material hue and reflectance under matched ICC/rendering; (iii) low-frequency residual shadows/hotspots; (iv) removed real anomalies vs erasure of valid yarn marks; (v) mismatch at 4 opposing boundaries; (vi) 3x3 and 6x6 repetition 'wallpaper' / conspicuous repeated speck; (vii) edge bleed, blur, hallucinated holes/threads; (viii) hands-on minutes; (ix) output size and availability of non-periodic 2D export. Separate best-looking from best-faithful. Test stills in CS6 only *after* source material cleared QC.

## Interim decision (INFERENCE)

- **Most task-specific ready-looking options:** PixPlant5 for exclusion of dirty donor & large variation, Sampler 6.x for broad source pre-cleaning (Fold Remover/Equalize/Delight/Clone/Auto Tile) at higher software cost.
- **Least install-cost initial control:** minimal same-SKU donor crop + classical leveling/speck removal and open-source patch-quilting. Some high-quality simple textures do not need AI.
- **Best novel research candidates:** TiPGAN and reference-conditioned textile diffusion; they do not yet earn a promise of fidelity/efficiency or Windows quick-start.
- **Reasonably lowest-friction existing AI test:** Nano Banana Pro reference-based neutral swatch, but success only by direct matched textile QC, not prompting alone.
- No license/installation/surface changes until comparative evidence warrants one.
