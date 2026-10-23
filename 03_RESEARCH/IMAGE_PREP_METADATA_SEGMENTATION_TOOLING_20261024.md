# IMAGE PREP / METADATA / SEGMENTATION TOOLING — research assessment

**Checked:** 2026-10-24
**Scope:** Banan apparel high-fidelity; Photoshop / Windows Hermes / Magnific Spaces references; five candidate tooling directions.
**Status:** EXTERNAL_FACT + INFERENCE + HYPOTHESIS / PROPOSED EXPERIMENT; **not validated Banan operational rules**.
**Non-actions:** No installation, no Photoshop/Hermes/Magnific setting changes, no production scheme promotion.

## Outcome (INFERENCE)

Rank expected near-term *operational* value: (1) automation in already-owned Photoshop; (2) ImageMagick for contact sheets, normalized previews, batch exports, image-difference diagnostics; (3) ExifTool for source provenance/metadata audit; (4) AnyLabeling as a candidate alternative interface for segmentation; (5) direct local SAM 3/3.1 deployment only after representative matched evaluation. Different objective (new mask technology) may favor testing AnyLabeling earlier than broad automation. No rank is a measured Banan result.

Do not conflate extraction of a pixel mask with recovering unobserved fabric/underlayer geometry, SKU correctness, or garment material truth. None of the investigated tools alone verifies pockets/seams/zips/labels or concealed topology.

## Adobe Photoshop Automation

**EXTERNAL_FACT** Adobe supports Actions; legacy JavaScript/ExtendScript .jsx; UXP one-shot scripts and manifest-bearing persistent UXP plugins; BatchPlay/actionJSON for operations not covered by Photoshop DOM; action recording / Copy as JavaScript; executeAsModal for document mutation; scripting on Windows can be orchestrated via COM-aware languages, but exact installed version/config must be checked. UXP scripts have restricted modules, no network/IPC/launchProcess as documented on the Photoshop UXP Scripting page; must not extrapolate InDesign UXP permissions to Photoshop. UXP script 'headless' refers to UI-less invocation in host Photoshop, not a guaranteed externally addressable Photoshop server. External execution via Windows scripting or GUI requires actual Photoshop process/version/access, tested commands and permission scope.

**Workflows observed**: Photoshop JSX smart-object replacement and mockup export; layer/group export; crop/trim transparent bounds; recursive image inventory and CSV; recorded action + script for repetitive masks. Sources:
- https://helpx.adobe.com/photoshop/desktop/automate-tasks/automation-settings-and-presets/automate-photoshop-with-scripts.html
- https://developer.adobe.com/photoshop/uxp/2022/scripting/
- https://developer.adobe.com/photoshop/uxp/2022/scripting/how-it-works/
- https://developer.adobe.com/photoshop/uxp/2022/ps-reference/media/batchplay
- https://github.com/gamezuv/photoshop-batch-tools
- https://github.com/szymonkozlowski/PS-Scripts
- https://github.com/blazardsky/photoshop-scripts
- https://github.com/CyanTang/smart-layer-export

**Banan applicability**: reusable PSD reference templates, named layers, crop/export with retained profiles, same framing, batch generation of zoom crops; maintain manual QC for exact edge/texture. Photoshop license remains required. Blind UI driving and BatchPlay descriptors are potentially brittle.

## ImageMagick

**EXTERNAL_FACT** v7.1.2-34 shown as latest stable 2026-10-14; command `magick` supports resize/crop, colorspace/channel operations, compositing, image montage with filename annotations, differential maps and numerical metrics RMSE/PSNR through compare. Free under ImageMagick License; Windows binaries available. Specific coder capabilities vary by delegates/build; RAW rendering and ICC conversion need inspection.

**Workflows observed**: montage contact sheets labeled by filename; thumbnail and deliverable batch resizes; difference map/metric between registered revisions; alpha-channel mask compositing; CLI organizer combining ExifTool + ImageMagick (independent GitHub implementation).
- https://imagemagick.org/changelog/
- https://imagemagick.org/montage/
- https://usage.imagemagick.org/montage/
- https://imagemagick.org/compare/
- https://usage.imagemagick.org/masking/
- https://github.com/scimbe/CADS-DEMO-phototools
- https://imagemagick.org/license/

**Boundary**: RMSE/PSNR compare pixels of properly aligned, color-managed comparable images. Changes in pose, framing, folds, lights and geometry are strong confounders. Neither a low difference nor perceptual similarity establishes same SKU/physical fabric. Must retain original images, track profile/bit depth/orientation and avoid inadvertent conversion as QC prerequisite.

## ExifTool

**EXTERNAL_FACT** Phil Harvey Perl CLI reads/writes EXIF, IPTC, XMP, ICC, maker notes and many other tags across JPEG/TIFF/RAW/PNG etc; supports JSON/CSV/reporting, sidecars and safe batch metadata extraction. Windows executable available; permissive Perl Artistic/GPL licensing. At check, available exiftool.org indexed history is stale relative to Oct-2026 (latest indexed was May-2026 version 13.59, production 13.55); **current Oct-2026 version UNKNOWN**.
- https://exiftool.org/index.html
- https://exiftool.org/history.html
- https://exiftool.org/exiftool_pod2.html
- https://exiftool.org/metafiles.html
- https://exiftool.org/faq.html

**Workflows observed**: catalog camera settings by batch export, rename photo dates with timezone safeguards; transfer metadata into XMP sidecars, audit missing ICC/EXIF; merge and organize photography collections. Independent examples:
- https://github.com/JeremyToler/auto_photo_org
- https://github.com/mliradelc/photo-organizer
- https://www.reddit.com/r/Python/comments/1ro6m1h/building_a_deterministic_photo_renaming_workflow/
- https://www.reddit.com/r/ChatGPT/comments/1qqxvsf/organized_47000_photos_20_years_using_exiftool/

**Boundary**: EXIF can be absent, edited or wrong. Metadata says what a file declares, not independently validated physical camera, authenticity, full retouch history, or recoverable RAW latitude. No raw detail recovery with ExifTool.

## AnyLabeling

**EXTERNAL_FACT** Original project https://github.com/vietanhdev/anylabeling ; version 0.4.43 on 2026-08-30 (PyPI and project docs); GPLv3. Python>=3.11, Windows x64 CPU and NVIDIA GPU binaries with SHA256 release checks; CPU/GPU providers vary. Qt annotation front-end for points/rectangles/polygons and AI annotation; ONNX runtime-based SAM, MobileSAM, SAM2/2.1 and SAM3 ViT-H with text/point/box prompts, YOLO. Model weights first run download, nonzero maintenance; COCO/YOLO/Pascal VOC/CreateML annotation export documented.

**Workflows observed**: human labels object polygons, YOLO detector prelabels objects then user corrects, SAM point/box-based shape refinement, SAM3 text to find all matching objects then inspect, COCO/YOLO export to dataset. These are chiefly *vendor-documented workflows*; independent finished Photoshop apparel extraction studies could not be established from consulted sources. One reported Windows SAM3 EXE error in issue #226; an issue is not prevalence evidence.
- https://anylabeling.nrl.ai/docs
- https://anylabeling.nrl.ai/docs/sam
- https://anylabeling.nrl.ai/docs/data-exporting
- https://anylabeling.nrl.ai/docs/installation
- https://github.com/vietanhdev/anylabeling/issues/226

**Boundary**: polygon annotation export is NOT equivalent to demonstrated lossless grayscale Photoshop alpha/matte output. Format-conversion and edge handling require confirmation in test; do not conflate with distinct fork CVHub520/X-AnyLabeling.

## SAM 2/3/3.1

**EXTERNAL_FACT** Meta SAM2.1 Apache 2.0 in facebookresearch/sam2, point/box/mask segmentation + video tracking. Meta SAM3 announced 2025-11-19, open-vocabulary short noun phrase, exemplar, box, point prompts; returns masks/boxes/scores; Python and sample notebook/API routes. SAM 3.1 released 2026-03-27 with improved multiobject video tracking; **not a demonstrated high-fidelity clothing still-image improvement over SAM3**. Official repository Python>=3.12, PyTorch>=2.7, CUDA>=12.6 GPU; gated HuggingFace checkpoint access. Official SAM License is distinct from Apache2.0; read terms for deployment. GPU VRAM requirement on *Banan's actual machine* UNKNOWN and model/mode-dependent. AnyLabeling's SAM3 ONNX adaptation is not identical to official Meta Python runtime and should not be assumed to contain SAM3.1.
- https://github.com/facebookresearch/sam2
- https://github.com/facebookresearch/sam3
- https://github.com/facebookresearch/sam3/blob/main/RELEASE_SAM3p1.md
- https://github.com/facebookresearch/sam3/blob/main/LICENSE
- https://ai.meta.com/research/publications/sam-3-segment-anything-with-concepts/
- https://ai.meta.com/blog/segment-anything-model-3/
- https://dev.meta.ai/docs/sam/overview

**Observed workflow families**: text segment all matching instances in photos; box/points isolate a chosen object; click/points refine missed area; tracker follows masked object throughout video; batch-inference notebook; in third-party garment pipelines SAM gives segmentation mask before inpainting. Meta demo and example notebooks are demonstrations, third-party pipeline examples not garment-SKU validation.

**Risks**: pixel-to-object semantic mask can omit semi-transparent mesh/fur fibers, blend adjacent people/garments, and fails to reveal hidden side. Complex textile boundaries need alpha matting/refinement/manual Photoshop QC; benchmarks are not a SKU-fidelity score.

## Adjacent baseline and alternatives

Photoshop's current on-device/cloud Select Subject/Remove Background and Select and Mask are real competing baselines; do not install AnyLabeling assuming a quality gain: https://helpx.adobe.com/photoshop/desktop/make-selections/automatic-color-based-selections/improved-select-subject-and-remove-background-results.html.

BRIA RMBG 2.0 creates image alpha matte targeting general foreground/background instead of prompt-specific garment pieces; self-hosted published weights CC BY-NC 4.0, commercial usage requires separate agreement; not an immediate cost-free production solution: https://github.com/Bria-AI/RMBG-2.0.

## Hermes / ChatGPT boundary

Hermes on Windows can in principle shell out to installed `magick`, `exiftool`, approved Python scripts and create UXP/JSX payloads. For Photoshop editing must confirm installed version + presence of host app + COM/script/GUI route. AnyLabeling is predominantly interactive GUI, and headless batch use of its internals is *engineering*, not equivalent to a supported stable automation API. Native Python SAM offers best automation potential but greatest environment/GPU dependency.

Ordinary ChatGPT can inspect **uploaded** sources, design scripts, QC outputs and call only actually connected computer tools. No unconditional direct local Photoshop control should be asserted. Read-only Desktop Commander connection was listed online during research, but a read-only machine interrogation timed out: Photoshop version, GPU model/VRAM and actual installed executables NOT VERIFIED. No software was installed or changed.

## Proposed controlled trials (NOT RESULTS)

1. **Metadata audit:** 6-10 JPEG/RAW originals + generated exports: ExifTool JSON with group IDs; reconcile camera profile, date, bit depth, capture settings, missing tags and invalid assumptions; original files immutable.
2. **Batch contact sheet:** 30-50 generation outputs in named order: ImageMagick montage with standardized thumbnail cell and no silent color change. Compare human labor vs Photoshop manual, name correctness and reproducibility.
3. **Photoshop automation:** one copy PSD with repeatable layers + masking/export: script/Action vs manual; verify outputs pixels, crop, ICC, layer state, non-destructive changes, elapsed hands-on time.
4. **Segmentation A/B:** 3 representative sources (light edge, dark-on-dark jacket, mesh/fur/occlusion). Baseline Photoshop device/cloud Select Subject + Select & Mask against AnyLabeling SAM2.1 / SAM3 when technically available. Same native original resolution, same requested foreground, compare false additions/omissions, boundary halos, fine-fiber retention, correction minutes, transparent PNG mask and PSD compositing; independent blind QC. AnyLabeling win required to warrant its installation.
5. **Direct SAM3/3.1:** only after AnyLabeling or baseline underperforms and exact GPU/version/licensing verified. Test a controlled still-image task; do not extrapolate speed benefits from SAM3.1's multi-object video benchmark.

**Decision rule:** Favor observable gains per unit of ongoing burden; no candidate 'validated operational rule' without exact-stack trials across material classes, and do not modify production schemes from these publications.


## Focused follow-up — Photoshop CS6 selection capabilities (2026-10-24)

**User environment correction:** Photoshop is **CS6**, not a modern UXP host. Do not propose UXP scripts, UXP plugins, modern Select Subject, Object Selection or the new Select and Mask workspace as CS6 capabilities.

**EXTERNAL_FACT (version-specific):**
- Photoshop CS6 includes the legacy ExtendScript/JSX DOM, Actions, Action Manager and recordable Photoshop commands through the ScriptingListener plug-in; officially documented selection methods include selection.select, grow/contract, invert, feather, smooth, store/load via alpha channel. VBScript with COM and `Application.DoJavaScriptFile` is documented as an external Windows execution route, not yet tested on user's installation. No obligation to install ScriptListener for standard JSX scripts.
- CS6 GUI includes Quick Selection (auto-enhance), Color Range (sampled colors, localized color clusters, skin tones and Detect Faces), Refine Edge (Smart Radius, Refine Radius Brush, Shift Edge, Decontaminate Colors, output as layer mask), channels and Calculations/Apply Image; these are 2012 features. UXP Scripts min version 23.5, UXP Plugins min 22; CS6 lacks these APIs.
- A scripting/action replay is NOT novel image-understanding logic. Quick Selection manual adaptive strokes, mask error correction and hidden garment geometry remain human/model tasks. Action Manager only accesses recordable actions; do not assume fully unattended Refine Edge fine-brush control.
- Pixel decontamination in Refine Edge modifies boundary RGB values (not only alpha); maintain original SKU reference unchanged and evaluate risk of color/product material distortion.

**Candidate experimental routes:**
1. Fast existing-CS6 assistant: draft localized Color Range selection on an ROI; channel contrast tests using copies of RGB/Lab channels + Calculations; save several named alpha candidates, inspect on black/white/midgray backgrounds; avoid blanket feather/shift. Test reproducibility first.
2. External semantic mask + CS6 QC: produce full-canvas grayscale mask (white kept, black removed, intermediate gray semi-transparent) at the *exact* orientation, crop, dimensions and pixel registration of the original. Restore image RGB from source, not a generated/recolored extracted PNG. Use CS6 script or Action Manager to import mask into alpha channel and attach a layer mask on a duplicate; retain original pixels, use manual Refine Edge/brush on transitions.
3. Low-overhead alternatives to direct SAM3 deployment: OpenCV GrabCut with user-supplied ROI + foreground/background hints is a documented CPU-capable pixel-contrast segmentation; no learned SKU understanding. `danielgatis/rembg` offers CLI / Python / ONNX with CPU backend and dedicated `u2net_cloth_seg` that separates upper/lower/full garment classes, in addition to `birefnet-general`, `isnet-general-use` and SAM ONNX. Inspect individual weights' licenses: rembg wrapper MIT does NOT grant rights for all checkpoints (BRIA needs commercial agreement). Cloth segmentation predicts broad classes, not independently accurate seams/occluded geometry. The 2026 upstream `levindabhi/cloth-segmentation` is archived read-only; four-class mask was trained on a reduced set of labels from 45k iMaterialist Fashion images and 768px-resized input; original repo MIT, but check exact model rights in production. rembg's `Unet2ClothSession` predicts at 768x768, argmax, upscales to original size; do **not** claim original-pixel edge precision or accurate semitransparent matte from that class mask alone.

**Primary sources:**
- Original CS6 scripting: https://www.songtham.ac.th/managefiles/file/ponlaphatmod/Photoshop-CS6-Scripting-Guide.pdf
- Original CS6 help: https://helpx.adobe.com/pdf/cs6/photoshop_reference.pdf
- Adobe API version table: https://developer.adobe.com/photoshop/
- CS6-oriented ScriptListener: https://helpx.adobe.com/photoshop/desktop/app-integrations/install-scriptinglistener-plug-in.html
- OpenCV GrabCut: https://docs.opencv.org/4.12.0/d8/d83/tutorial_py_grabcut.html
- rembg documentation/source: https://github.com/danielgatis/rembg ; https://github.com/danielgatis/rembg/blob/main/rembg/sessions/u2net_cloth_seg.py
- clothing checkpoint upstream: https://github.com/levindabhi/cloth-segmentation

**Proposed trial, NOT a result:** one same original CS6 source and fixed crop, compare (A) Quick Selection + Refine Edge, (B) channel/Color Range assistance, (C) semantic class mask from cloth U2NET with final CS6 manual refinement. Measure elapsed active work minutes, localized mask false positives/negatives, seams/mesh/hood, residual person, boundary fringing on black/white/midgray and preservation of original garment RGB/material. Hardware, installed versions, COM and GPU state unverified; do not install or change software during research.
