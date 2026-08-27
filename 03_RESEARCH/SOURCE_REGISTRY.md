# SOURCE_REGISTRY

**Status:** active source catalog  
**Updated:** 2026-08-27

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

### OM-003 — Image nodes / Image Generator
URL: https://www.magnific.com/ai/docs/image-nodes  
Supports: Text Prompt + optional multiple Image References; prompt may come from Text/Assistant or generator card; model-dependent inspector controls including Seed where supported. References are visual guidance, not strict locks.  
Boundary: listed generic controls are not proof that each is exposed for Nano Banana Pro in the user's current Space.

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
Supports: API `reference_images` max 3; image objects can include associated text; common raster formats; 1K/2K/4K.  
Boundary: API != Spaces.

### OM-010 — Magnific Nano Banana Pro use-case guidance
URL: https://www.magnific.com/blog/nano-banana-pro-use-cases/  
Supports: vendor recommendation on that surface to use no more than 3 image references for best results.  
Boundary: recommendation != hard cap != Banan task optimum.

---

# Official Google / DeepMind

### OG-001 — Gemini image generation guide
URL: https://ai.google.dev/gemini-api/docs/image-generation  
Supports: Nano Banana Pro / Gemini 3 Pro Image multimodal image generation/editing; multi-image composition; up to 14 total images at model/API level; category guidance includes object/character/style limits; garment+person composition example; critical-detail preservation guidance; image-generation Thinking.  
Boundary: documentation contains a 5-vs-6 high-fidelity object-image ambiguity; API ordering/limits are not Spaces ordering/limits.

### OG-002 — Gemini 3 Pro Image model page
URL: https://ai.google.dev/gemini-api/docs/models/gemini-3-pro-image  
Supports: `gemini-3-pro-image` = Nano Banana Pro; image+text inputs/outputs; professional asset/product use cases.  
Boundary: capability positioning does not establish Banan fidelity rate or Spaces controls.

### OG-003 — Nano Banana Pro prompting tips
URL: https://blog.google/products-and-platforms/products/gemini/prompting-tips-nano-banana-pro/  
Supports: subject/composition/action/location/style plus camera/lighting controls; explicit reference-role wording when uploaded images serve different intended functions.  
Boundary: does not establish Banan 4+3+1, one-role-one-image, mandatory role maps or a universal prompt length.

### OG-004 — Gemini Image prompt guide
URL: https://deepmind.google/models/gemini-image/prompt-guide/  
Supports: short prompts can work; greater detail can increase control; iterative refinement; multilingual/localized prompting examples/guidance.  
Boundary: does not prove an optimal prompt language/length for Magnific Spaces or apparel.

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

### PS-001 — GS1 Product Image Specification
URL: https://ref.gs1.org/standards/product-image-specification/  
Supports: multiple facings/states including worn are legitimate product-information views.  
Boundary: product-imaging standard, not generative-model optimum.

### PS-002 — Shopify clothing photography
URL: https://www.shopify.com/blog/clothing-photography  
Supports: alternate views and close-ups expose product information/details.  
Boundary: professional capture guidance, not Nano Banana Pro causal evidence.

---

## Current synthesis records
- `MAGNIFIC_SPACES_CORE_INTEGRATION_CONTRACT.md`
- `NANO_BANANA_PRO_MULTIMODAL_REFERENCE_MECHANICS_20260827.md`
- `NANO_BANANA_PRO_APPAREL_SKU_FIDELITY_20260826.md`
- `PRODUCT_MINIMUM_REPRESENTATION_AND_SPEC_INTERFACE_20260827.md`
- `ALTERNATIVE_NODE_SCHEMES_AUDIT_20260827.md`

## Current evidence needs
These are questions to characterize, not automatic blockers:
- exact current Nano Banana Pro Spaces feature tags/reference maximum/settings, including Seed availability;
- direct physical Reference vs image `@mention` propagation;
- stable ordering/serialization of multiple Spaces references;
- marginal value of additional same-PRODUCT visual evidence;
- when per-image role/local precedence adds measurable benefit over joint same-authority evidence;
- minimal vs enriched `PRODUCT_SPEC` (`EXP-20260827-010`);
- final minimum sufficient PRODUCT physical representation;
- downstream PRODUCT + CHARACTER synthesis fidelity and sequential degradation behavior.

Current mutable SKU truth comes only from the active case, not from this registry.