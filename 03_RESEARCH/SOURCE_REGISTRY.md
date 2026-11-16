# SOURCE_REGISTRY

**Status:** active source catalog  
**Updated:** 2026-10-23

## Source classes
- `OM` — official Magnific current source
- `OG` — official Google/Gemini/DeepMind
- `PR` — peer-reviewed adjacent research
- `PS` — professional/industry standard or secondary guidance

## Authority boundary
For current Magnific Spaces behavior, current official Magnific documentation + exact user-account UI evidence outrank adjacent surfaces.

Never transfer a number/control/serialization assumption automatically between:
- Magnific Spaces;
- standalone Magnific Image Generator;
- Magnific API;
- Google/Gemini API/model surface.

Technical maximum, vendor recommendation and task-specific optimum are distinct claims.

---

# Official Magnific

### OM-001 — Text nodes
URL: https://www.magnific.com/ai/docs/text-nodes  
Supports: Text source node; Text output; rich formatting; dynamic `@mentions` to other node outputs.  
Boundary: does not document exact downstream serialization, mention identity implementation or Page/Space binding scope.

### OM-002 — Nodes and connections
URL: https://www.magnific.com/ai/docs/nodes-and-connections  
Supports: typed dataflow; ordinary input normally one connection; some inputs including reference images accept multiple connections.  
Boundary: generic workflow mechanics, not model-specific semantic weighting.

### OM-003 — Image nodes / Image Generator + spatial edit primitives
URL: https://www.magnific.com/ai/docs/image-nodes  
Supports: Text Prompt + optional multiple Image References; prompt may come from Text/Assistant or generator card; model-dependent inspector controls including Seed where supported. References are visual guidance, not strict locks. Also documents Spaces `Expand Image` and `Change Camera Angle`: canvas extension, horizontal/vertical camera rotation, close-up/zoom, and multi-reference input for stronger extreme-angle results.  
Boundary: Image Generator controls and spatial editor capabilities are distinct; listed generic/model-dependent controls are not proof that each is exposed inside Nano Banana Pro generation itself.

### OM-004 — Image models and modes
URL: https://www.magnific.com/ai/docs/image-models-and-modes  
Supports: model list/capabilities are dynamic; feature tags show model-supported functions including `Reference Images` maximum and resolution support.  
Boundary: page does not publish one stable Nano Banana Pro Spaces reference number.

### OM-005 — Pages / collaboration
URL: https://www.magnific.com/ai/docs/collaboration-and-sharing  
Supports: Pages are separate canvases; normal port connections cannot cross Pages.  
Boundary: does not establish `@mention` search scope.

### OM-006 — Media nodes
URL: https://www.magnific.com/ai/docs/media-nodes  
Supports: Upload/Assets/Stock create or expose media/Creation nodes that can feed compatible inputs.  
Boundary: asset-library scope is not workflow binding scope.

### OM-007 — Space/node duplication
URLs:
- https://www.magnific.com/ai/docs/getting-started-with-spaces
- https://www.magnific.com/ai/docs/keyboard-shortcuts
Supports: Space duplication, node duplicate/copy/paste.  
Boundary: does not document mention relinking behavior.

### OM-008 — Public Nano Banana Pro product surface
URLs:
- https://www.magnific.com/ai
- https://www.magnific.com/ai/image-generator
Supports: public Magnific presentation includes Nano Banana Pro generation/editing, up to 4K and up to 14 references on that public surface.  
Boundary: not the exact Spaces cap.

### OM-009 — Magnific API Nano Banana Pro
URL: https://docs.magnific.com/api-reference/text-to-image/post-nano-banana-pro  
Supports: as checked 2026-11-12, API `reference_images` max 14 (previous registry value 3 was outdated); image objects can include associated text; common raster formats; 1K/2K/4K.  
Boundary: API != Spaces.

### OM-010 — Magnific Nano Banana Pro use-case guidance
URL: https://www.magnific.com/blog/nano-banana-pro-use-cases/  
Supports: vendor recommendation on that surface to use no more than 3 image references for best results.  
Boundary: recommendation != hard cap != Banan task optimum.

### OM-011 — Magnific Change Camera
URLs:
- https://www.magnific.com/ai/change-camera
- https://docs.magnific.com/api-reference/image-change-camera/overview
Supports: AI viewpoint transformation by horizontal rotation, vertical tilt and zoom; Magnific explicitly positions it for products, architecture/interiors and scene perspective changes. Public/API controls include 360° horizontal rotation and reproducible seed.  
Boundary: standalone/API ranges differ from Spaces `Change Camera Angle`; do not transfer numeric ranges or implementation claims between surfaces.

### OM-012 — Magnific 3D Scenes
URL: https://www.magnific.com/ai/docs/3d-scenes  
Supports: reconstruct a navigable 3D environment from a user image; use real-world Google Street View as a location base; free camera movement, pan/rotate/zoom, FoV and aspect ratio control; persistent environment across captures; adding subjects/objects; additional references may improve weak single-image reconstructions. Street View people are automatically removed.  
Boundary: `3D Scenes` is an adjacent Magnific tool, not Nano Banana Pro inside Spaces Image Generator. Reconstruction accuracy and apparel/identity fidelity are not guaranteed by these docs.

### OM-013 — Spaces batch Lists and reusable Flows
URLs:
- https://www.magnific.com/ai/docs/utility-nodes
- https://www.magnific.com/ai/docs/flows
Supports: List batches multiple text/image items through generators and may be subject to progressive rollout; Flow packages an existing Spaces workflow as a reusable form, node or connected invocation.
Boundary: batch execution is not a single model inference or proof of cross-shot SKU fidelity.

### OM-014 — Spaces Variations / Angles and rollout
URLs:
- https://www.magnific.com/ai/docs/image-nodes
- https://www.magnific.com/ai/docs/image-models-and-modes
Supports: Variations provides Angles, Custom and Storyboard modes, chosen grid size and optional Split Output; documented single source image; rollout warning.
Boundary: changing viewpoint is not equal to directing independent body poses; exact model/person/SKU fidelity is unvalidated.

### OM-015 — Official/partner apparel Spaces workflow examples
URLs:
- https://www.magnific.com/blog/ai-models-for-fashion-brands/
- https://www.magnific.com/blog/spaces-by-ohneis/
Supports: product/outfit/model reference inputs, branching generators for poses and settings, repeatable visual-asset template.
Boundary: Jan 2026 official example used Seedream 4; partner marketing claims are not controlled Nano Banana Pro apparel evidence.

---

# Official Google / DeepMind

### OG-001 — Gemini image generation guide
URL: https://ai.google.dev/gemini-api/docs/image-generation  
Supports: Nano Banana Pro / Gemini 3 Pro Image multimodal image generation/editing; multi-image composition; up to 14 total images at model/API level; category guidance includes object/character/style limits; garment+person composition example; critical-detail preservation guidance; image-generation Thinking. Editing examples state that added/modified elements should integrate with original style, lighting and perspective.  
Boundary: documentation contains a 5-vs-6 high-fidelity object-image ambiguity; API ordering/limits are not Spaces ordering/limits.

### OG-002 — Gemini 3 Pro Image model page
URL: https://ai.google.dev/gemini-api/docs/models/gemini-3-pro-image  
Supports: `gemini-3-pro-image` = Nano Banana Pro; image+text inputs/outputs; professional asset/product use cases.  
Boundary: capability positioning does not establish Banan fidelity rate or Spaces controls.

### OG-003 — Nano Banana Pro prompting tips
URL: https://blog.google/products-and-platforms/products/gemini/prompting-tips-nano-banana-pro/  
Supports: subject/composition/action/location/style plus camera/lighting controls; explicit reference-role wording when uploaded images serve different intended functions; direct editing instructions and multi-image blending.  
Boundary: does not establish Banan 4+3+1, one-role-one-image, mandatory role maps or a universal prompt length.

### OG-004 — Gemini Image prompt guide
URL: https://deepmind.google/models/gemini-image/prompt-guide/  
Supports: short prompts can work; greater detail can increase control; iterative refinement; multilingual/localized prompting; editing can create new images from different angles while retaining the same subject and setting and synthesize newly visible details.  
Boundary: does not prove geometric correctness of unseen areas, optimal prompt language/length, or exact behavior inside Magnific Spaces.

### OG-005 — Image understanding / visual token budget
URLs:
- https://ai.google.dev/gemini-api/docs/tokens
- https://ai.google.dev/gemini-api/docs/image-understanding
Supports: image inputs consume finite visual/token representation; visual resolution affects ability to inspect details.  
Boundary: does not disclose Nano Banana Pro exact visual tokenizer or Magnific preprocessing.

### OG-006 — Gemini 3 Pro model card
URL: https://deepmind.google/models/model-cards/gemini-3-pro/  
Supports: native multimodal sparse Mixture-of-Experts Transformer.  
Boundary: parent architecture does not disclose Nano Banana Pro reference weighting or image decoder.

### OG-007 — Gemini 3 Pro Image model card
URL: https://deepmind.google/models/model-cards/gemini-3-pro-image/  
Supports: Nano Banana Pro identity, native multimodality, multi-input/product/character image-generation capabilities and limitations.  
Boundary: exact reference-attention/role-binding internals are not public.

### OG-008 — Imagen historical contrast
URL: https://imagen.research.google/  
Supports: earlier Google image models used materially different conditioning/generation architecture.  
Boundary: do not transfer Imagen internals to Nano Banana Pro.

### OG-009 — Google Cloud Nano Banana prompting guide
URL: https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana  
Published: 2026-03-05; verified: 2026-11-16.  
Supports: vendor guidance covering Nano Banana 2 and Pro; distinguishes text-only generation (subject, action, location/context, composition, style) from reference-based generation (reference images, relationship instruction, new scenario) and editing (specify changes and what to keep). Recommends scene description over bare keywords and a leading verb that names the operation.  
Boundary: blog guidance, not required syntax, experimentally optimal order or validated Magnific Spaces behavior. Gemini API prompting guidance (OG-001) separately recommends explaining purpose; neither source establishes a purpose-first ordering requirement or a version-specific advantage for it.

---

# Adjacent garment evidence

### PR-001 — ReWeaver, CVPR 2026
URL: https://openaccess.thecvf.com/content/CVPR2026/html/Li_ReWeaver_Towards_Simulation-Ready_and_Topology-Accurate_Garment_Reconstruction_CVPR_2026_paper.html  
Supports: sparse multi-view RGB can expose complementary garment topology/seam information.  
Boundary: does not set Nano Banana Pro view count.

### PR-002 — Characteristic-preserving virtual try-on
URLs:
- https://openaccess.thecvf.com/content_ECCV_2018/html/Bochao_Wang_Toward_Characteristic-Preserving_Image-based_ECCV_2018_paper.html
- https://openaccess.thecvf.com/content/ICCV2023/html/Li_Virtual_Try-On_with_Pose-Garment_Keypoints_Guided_Inpainting_ICCV_2023_paper.html
Supports: garment identity/detail and shape preservation are distinct from generic realism.  
Boundary: different architectures from Nano Banana Pro.

### PR-003 — DeepDraper
URL: https://openaccess.thecvf.com/content/ICCV2021W/Diff3D/html/Tiwari_DeepDraper_Fast_and_Accurate_3D_Garment_Draping_Over_a_3D_ICCVW_2021_paper.html  
Supports: folds/drape depend on body/pose/garment relationship.  
Boundary: adjacent simulation evidence only.

### PR-004 — Woven-cloth reconstruction
URL: https://onlinelibrary.wiley.com/doi/10.1111/cgf.70243  
Supports: close-up imagery can expose textile microstructure when yarn-level detail is visible.  
Boundary: does not make macro imagery universally mandatory.

### PR-005 — FabricDiffusion
DOI: 10.1145/3680528.3687637  
Supports: useful garment texture/material information can also be recovered from in-the-wild clothing imagery.  
Boundary: not Nano Banana Pro; counters universal claims that material always needs a separate macro reference.

---

# Adjacent environment / novel-view evidence

### PR-006 — MultiDiff, CVPR 2024
URL: https://openaccess.thecvf.com/content/CVPR2024/html/Muller_MultiDiff_Consistent_Novel_View_Synthesis_from_a_Single_Image_CVPR_2024_paper.html  
Supports: single-image novel-view synthesis is explicitly highly ill-posed because unseen areas admit multiple plausible explanations; depth and joint multi-frame generation improve geometric/view consistency.  
Boundary: different model/pipeline; does not establish Nano Banana Pro accuracy.

### PR-007 — Look Outside the Room, CVPR 2022
URL: https://openaccess.thecvf.com/content/CVPR2022/html/Ren_Look_Outside_the_Room_Synthesizing_a_Consistent_Long-Term_3D_Scene_CVPR_2022_paper.html  
Supports: large camera motion from one scene image is harder than small novel-view changes and requires explicit cross-view consistency mechanisms.  
Boundary: adjacent research only.

### PR-008 — Wonderland, CVPR 2025
URL: https://openaccess.thecvf.com/content/CVPR2025/html/Liang_Wonderland_Navigating_3D_Scenes_from_a_Single_Image_CVPR_2025_paper.html  
Supports: wide-scope navigation from a single arbitrary image remains challenging; explicit multi-view/3D reconstruction is used to improve navigability and consistency.  
Boundary: different architecture from Magnific/Nano Banana.

### PR-009 — SAP3D, CVPR 2024
URL: https://openaccess.thecvf.com/content/CVPR2024/html/Han_The_More_You_See_in_2D_the_More_You_Perceive_CVPR_2024_paper.html  
Supports: additional 2D views can improve instance-specific 3D understanding/reconstruction compared with a single image.  
Boundary: object-focused research and different architecture; supports information-value principle, not a fixed environment reference count.

### PR-010 — Style-content separation in reference-based generation
URLs:
- https://arxiv.org/abs/2308.06721 — IP-Adapter
- https://arxiv.org/abs/2404.02733 — InstantStyle
- https://arxiv.org/abs/2407.00788 — InstantStyle-Plus
Supports: distinct visual/text conditioning, style-content disentanglement, separation of style / spatial layout / semantic content, and leakage risks in adjacent architectures.
Boundary: these models are not proof of Higgsfield STEAL internals or Magnific Spaces / Nano Banana Pro internals.

---

# Professional / standards

### PS-001 — GS1 Product Image Specification
URL: https://ref.gs1.org/standards/product-image-specification/  
Supports: multiple facings/states including worn are legitimate product-information views.  
Boundary: product-imaging standard, not generative-model optimum.

### PS-002 — Shopify clothing photography
URL: https://www.shopify.com/blog/clothing-photography  
Supports: alternate views and close-ups expose product information/details.  
Boundary: professional capture guidance, not Nano Banana Pro causal evidence.


### PS-003 — Jodi Jones: primary professional case study
URLs:
- https://www.jodijonesstudio.com/genai
- https://www.skool.com/aicreativestudio/new-color-light-lens-language
- https://www.skool.com/aicreativestudio/new-the-riviera-cut-full-workflow-prompts
Supports: author-reported visual-language extraction, art-direction contrast, role-specific plates/character sheets and edited campaign construction.
Boundary: artist claims and public lesson summaries; not evidence of Nano Banana Pro in Magnific Spaces or of exact SKU fidelity.

### PS-004 — Jodi Jones: hero-image and TWIN process accounts
URLs:
- https://www.linkedin.com/posts/photographerjodijones_luxuryfashion-creativedirection-aivisualstorytelling-activity-7440395639890358272-6qLZ
- https://www.linkedin.com/posts/photographerjodijones_aicreativedirection-aifilm-brandcreative-activity-7452172162322522112-jO0t
Supports: author-reported expansion from hero image into a shot series and task-specific tools for one production.
Boundary: not a verified success rate, prompt, cost, quality or universal staging rule.

### PS-005 — Luma Skills: adjacent vendor workflow documentation
URLs:
- https://lumalabs.ai/learning-center/articles/luma-skills-and-repeatable-workflows
- https://lumalabs.ai/jodijones-skill
Supports: generic Luma Skills packaging, customization/fork mechanisms and public entry to Jodi Jones's House Of Style.
Boundary: Luma is not Magnific Spaces; read-only Jones Skill body, export rights and exact implementation not established.

Research record: `03_RESEARCH/JODI_JONES_AI_FASHION_METHODS_20261023.md`.

### PS-006 — Higgsfield Instant / Soul style reference product disclosures
URLs:
- https://higgsfield.ai/es/blog/Try-the-New-Image-Reference-Tool-Browser-Extension
- https://higgsfield.ai/creator-hub/help-center/ai-models/how-do-i-use-soul-to-generate-images
- https://open.higgsfield.ai/models/higgsfield-ai/soul/v2/image-to-image/api-reference
- https://chromewebstore.google.com/detail/higgsfield-instant/oohmjaflbknghbidmaoonmchcodhmkgj
Supports: vendor descriptions of reference style/light/composition, Moodboard light/texture/contrast/color, Soul HEX palette extraction, and Soul 2 API reference-image processing.
Boundary: STEAL is a vendor-named undisclosed mechanism; API, extension, Moodboard, and Soul are distinct surfaces. No verified accessible hidden style descriptor or prompt export.

Research record: `03_RESEARCH/HIGGSFIELD_INSTANT_STYLE_EXTRACTION_20261023.md`.

---

## Current synthesis records
- `MAGNIFIC_SPACES_CORE_INTEGRATION_CONTRACT.md`
- `NANO_BANANA_PRO_MULTIMODAL_REFERENCE_MECHANICS_20260827.md`
- `NANO_BANANA_PRO_APPAREL_SKU_FIDELITY_20260826.md`
- `PRODUCT_MINIMUM_REPRESENTATION_AND_SPEC_INTERFACE_20260827.md`
- `ALTERNATIVE_NODE_SCHEMES_AUDIT_20260827.md`
- `ENVIRONMENT_SPATIAL_CONTROL_20260828.md`

## Current evidence needs
These are questions to characterize, not automatic blockers:
- exact current Nano Banana Pro Spaces feature tags/reference maximum/settings, including Seed availability;
- direct physical Reference vs image `@mention` propagation;
- stable ordering/serialization of multiple Spaces references;
- actual fidelity of one-pass BODY + PRODUCT/outfit transfer;
- minimum-sufficient ENVIRONMENT representation;
- single- vs multi-view value for preserving one location under camera change;
- distinction in exact stack between canvas expansion, FoV/zoom, camera rotation and true camera translation;
- fidelity/consistency of Spaces Change Camera for architecture/interiors;
- usefulness of Magnific 3D Scenes as a spatial scaffold versus direct reference-native Nano Banana synthesis;
- final integration quality for ENVIRONMENT + accepted dressed person/face without “cutout” appearance;
- conditions/repeatability of sequential degradation.

Current mutable case truth comes only from the active case, not from this registry.