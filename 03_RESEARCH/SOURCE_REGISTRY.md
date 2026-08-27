# SOURCE_REGISTRY

**Status:** active; foundational current-surface, apparel-SKU and multimodal-reference sources populated through 2026-08-27

## Source classes

- `OM` — Official Magnific current source
- `OF` — Official Freepik historical/pre-rebrand source
- `OG` — Official Google/Gemini
- `PR` — Peer-reviewed research
- `PS` — Professional / industry secondary or standards source
- `CM` — Community/anecdotal
- `LS` — Legacy project source

## Authority note

For current Magnific Spaces behavior, prefer current official Magnific sources plus exact user-account UI evidence. Do not transfer standalone Magnific Image Generator, Magnific API or Google API limits/serialization directly to Spaces without exact-surface evidence.

---

## Current records

### OM-20260826-001 — Freepik is now Magnific
- Authority: official Magnific documentation
- URL: https://www.magnific.com/ai/docs/freepik-is-now-magnific
- Verified: 2026-08-26
- Surface/scope: platform identity/rebrand
- Supports: Freepik is now Magnific; same company/team/account/platform; existing projects/history preserved; current domain is magnific.com.
- Limitation: does not imply that old Freepik-era UI facts remain current.
- Freshness: re-check only if branding/platform structure changes materially.

### OM-20260826-002 — Text nodes in Spaces
- Authority: official Magnific documentation
- URL: https://www.magnific.com/ai/docs/text-nodes
- Verified: 2026-08-26
- Surface/scope: Magnific Spaces / Text node
- Supports: Text is a source node with no input ports and one Text output; rich formatting; dynamic `@mentions` can reference another node's output by node name and update when source changes; Text can feed compatible downstream generators.
- Limitation: does not document node-name uniqueness, binding implementation, rename/delete/copy semantics, Page/Space mention scope, or downstream rich-text serialization.
- Freshness: high; UI/workflow semantics may change.

### OM-20260826-003 — Nodes & connections in Spaces
- Authority: official Magnific documentation
- URL: https://www.magnific.com/ai/docs/nodes-and-connections
- Verified: 2026-08-26
- Surface/scope: Magnific Spaces dataflow
- Supports: typed ports/dataflow; default one connection per input; some inputs such as reference images accept multiple connections; unlimited output fan-out; Image Generator accepts Text prompt + optional reference image(s); execution dependency logic.
- Limitation: generic node behavior; exact model-specific controls/limits remain separate.
- Freshness: high.

### OM-20260826-004 — Image nodes in Spaces
- Authority: official Magnific documentation
- URL: https://www.magnific.com/ai/docs/image-nodes
- Verified: 2026-08-26
- Surface/scope: Magnific Spaces / Image Generator and image nodes
- Supports: prompt can be typed on generator card or supplied from Text/Assistant; Prompt supports `@mentions`; dedicated multi-image `Reference` input; generic model-dependent controls; generic 1–10 generations.
- Limitation: not all listed controls apply to Nano Banana Pro; reference maximum varies by model; docs describe references as visual guidance, not strict templates or role locks.
- Freshness: high.

### OM-20260826-005 — Image models & modes in Spaces
- Authority: official Magnific documentation
- URL: https://www.magnific.com/ai/docs/image-models-and-modes
- Verified: 2026-08-26
- Surface/scope: Magnific Spaces model selector
- Supports: model list is dynamic; feature tags identify capabilities; `Reference Images` tag shows maximum references accepted by selected model; resolution/support shown in selector/tooltips.
- Limitation: page does not provide a stable Nano Banana Pro Spaces max-ref number; exact current account tooltip must be captured.
- Freshness: very high.

### OM-20260826-006 — Collaboration & sharing / Pages in Spaces
- Authority: official Magnific documentation
- URL: https://www.magnific.com/ai/docs/collaboration-and-sharing
- Verified: 2026-08-26
- Surface/scope: Magnific Spaces Pages
- Supports: Pages are separate canvases/workspaces; nodes on different Pages cannot be connected by normal port connections; nodes can be moved between Pages.
- Limitation: does not state whether dynamic `@mention` lookup can cross Pages.
- Freshness: high.

### OM-20260826-007 — Media nodes in Spaces
- Authority: official Magnific documentation
- URL: https://www.magnific.com/ai/docs/media-nodes
- Verified: 2026-08-26
- Surface/scope: Magnific Spaces media/reference intake
- Supports: Upload, Assets and Stock bring content into a Space; Upload is a one-time action; selected media lands as Creation nodes; image Creation output can feed Image Generator Reference input; Assets spans the user's Magnific media library.
- Limitation: global asset-library availability is not evidence of cross-Space node-binding scope.
- Freshness: high.

### OM-20260826-008 — Spaces getting started / duplication
- Authority: official Magnific documentation
- URL: https://www.magnific.com/ai/docs/getting-started-with-spaces
- Verified: 2026-08-26
- Surface/scope: Magnific Spaces workflow management
- Supports: Spaces auto-save; whole Spaces can be duplicated; standard Text→Image Generator wiring; current canvas concepts.
- Limitation: does not document how dynamic node mentions relink on duplication.
- Freshness: high.

### OM-20260826-009 — Spaces keyboard shortcuts / node duplicate-copy-paste
- Authority: official Magnific documentation
- URL: https://www.magnific.com/ai/docs/keyboard-shortcuts
- Verified: 2026-08-26
- Surface/scope: Magnific Spaces node manipulation
- Supports: node Duplicate, Copy and Paste actions exist.
- Limitation: does not document binding/relink semantics for duplicated nodes.
- Freshness: high.

### OM-20260826-010 — Public Magnific Nano Banana Pro capability page
- Authority: official Magnific product surface
- URLs: https://www.magnific.com/ai ; https://www.magnific.com/ai/image-generator
- Verified: 2026-08-26
- Surface/scope: public Magnific platform / standalone Image Generator presentation, not exact Spaces node contract
- Supports: current public description of Nano Banana Pro includes generation/editing, up to 4K and combining up to 14 reference images in a request.
- Limitation: `14` must not be assumed to be the current Magnific Spaces reference maximum or optimum.
- Freshness: high.

### OM-20260826-011 — Magnific API Nano Banana Pro
- Authority: official Magnific API documentation
- URL: https://docs.magnific.com/api-reference/text-to-image/post-nano-banana-pro
- Verified: 2026-08-26
- Surface/scope: API, not Spaces
- Supports: API `reference_images` array maximum 3; each image object can include associated text; PNG/JPEG/WebP; 1K/2K/4K options.
- Limitation: API implementation is a separate surface and does not set the Spaces UI cap or prove Spaces role metadata.
- Freshness: high.

### OM-20260826-012 — Nano Banana Pro use cases / reference recommendation
- Authority: official Magnific blog/vendor guidance
- URL: https://www.magnific.com/blog/nano-banana-pro-use-cases/
- Published: 2025-12-17; updated 2026-04-22
- Verified: 2026-08-26
- Surface/scope: Magnific AI Image Generator use-case guidance, not exact Spaces technical cap
- Supports: vendor recommendation to use no more than 3 image references for best results; examples use textual image mentions such as `@img1` in that surface.
- Limitation: recommendation ≠ hard limit ≠ task-specific optimum; standalone Generator mention/reference syntax must not be assumed identical to Spaces node semantics.
- Freshness: medium/high; refresh when model guidance changes.

### OG-20260826-001 — Gemini image generation / Nano Banana Pro multi-image and prompting guide
- Authority: official Google AI for Developers documentation
- URL: https://ai.google.dev/gemini-api/docs/image-generation?hl=en
- Verified: 2026-08-26; mechanics re-checked 2026-08-27
- Surface/scope: Gemini API / underlying model family, not Magnific Spaces serialization
- Supports: Gemini 3 Pro Image is a professional image-generation/editing model; up to 14 reference images total; category table lists up to 6 object images for high-fidelity inclusion, up to 5 character images for character consistency, and up to 3 style references; advanced-composition example combines an isolated dress image with a separate person image using ordinal “first/second image” role wording; high-fidelity-detail guidance recommends describing critical features in detail and keeping protected features unchanged; best practices include hyper-specific descriptions, small change-only iterations and semantically positive desired-state descriptions. Current documentation also describes mandatory image-generation Thinking and possible interim thought images for Gemini 3 image models.
- Limitation: same page's limitations section says `gemini-3-pro-image` supports 5 images with high fidelity and up to 14 total, creating an internal `5` vs `6 object images` ambiguity; API input order/role semantics are not proof of Magnific Spaces Reference ordering; public docs do not expose internal reference weighting or image-output decoder architecture.
- Freshness: very high.

### OG-20260826-002 — Gemini 3 Pro Image model page
- Authority: official Google AI for Developers documentation
- URL: https://ai.google.dev/gemini-api/docs/models/gemini-3-pro-image
- Verified: 2026-08-26
- Surface/scope: model identity/capability
- Supports: `gemini-3-pro-image` = Nano Banana Pro; positioned for professional-grade editing/generation, high-fidelity product mockups and complex visual tasks; supports Image+Text inputs and Image+Text outputs; stable model code.
- Limitation: capability positioning does not establish Magnific Spaces controls or product-SKU accuracy rate.
- Freshness: high.

### OG-20260827-003 — Nano Banana Pro prompting tips / control separation
- Authority: official Google product guidance
- URL: https://blog.google/products-and-platforms/products/gemini/prompting-tips-nano-banana-pro/
- Verified: 2026-08-27
- Surface/scope: Nano Banana Pro prompting guidance / underlying model family; not Magnific Spaces implementation semantics
- Supports: Google separately frames subject, composition, action, location, style and editing instructions; advanced control guidance additionally addresses composition/aspect ratio, camera/lighting details and explicit roles for uploaded reference images. This supports treating independently variable scene/control dimensions separately and assigning explicit semantic roles to references.
- Limitation: does not prescribe Banan's 4+3+1 architecture, does not prove that any specific node/reference topology is optimal in Magnific Spaces, and does not establish a causal quality gain for Banan's exact stack.
- Freshness: high.

### OG-20260827-004 — Gemini image input tokenization / visual budget
- Authority: official Google AI for Developers documentation
- URLs:
  - https://ai.google.dev/gemini-api/docs/tokens
  - https://ai.google.dev/gemini-api/docs/image-understanding
- Verified: 2026-08-27
- Surface/scope: Gemini API multimodal input mechanics; underlying family evidence, not Magnific Spaces preprocessing
- Supports: image inputs consume model tokens after visual preprocessing; Google documents image-token accounting/tiling behavior and visual-resolution/token-budget controls for current Gemini models. This establishes that an input image is transformed into a finite internal visual representation rather than functioning as an immutable pixel-level lock.
- Limitation: public documentation does not reveal Nano Banana Pro's exact visual tokenizer, token semantics, feature binding, or how Magnific may resize/recompress images before submission.
- Freshness: high.

### OG-20260827-005 — Gemini 3 Pro architecture
- Authority: official Google DeepMind model card
- URL: https://deepmind.google/models/model-cards/gemini-3-pro/
- Verified: 2026-08-27
- Surface/scope: parent Gemini 3 Pro architecture
- Supports: Gemini 3 Pro is a sparse Mixture-of-Experts Transformer with native multimodal support; input tokens are dynamically routed to subsets of parameters/experts.
- Limitation: parent-model architecture does not expose Nano Banana Pro-specific visual tokenizer, image decoder, reference-attention topology or output-generation algorithm.
- Freshness: medium/high.

### OG-20260827-006 — Gemini 3 Pro Image / Nano Banana Pro model card
- Authority: official Google DeepMind model card
- URL: https://deepmind.google/models/model-cards/gemini-3-pro-image/
- Verified: 2026-08-27
- Surface/scope: Nano Banana Pro model identity, capabilities and limitations
- Supports: Gemini 3 Pro Image is Nano Banana Pro, based on Gemini 3 Pro, natively multimodal and designed for text+image conditioned image generation/editing; evaluation/capability material covers multi-input use, product recontextualization, virtual try-on and character consistency.
- Limitation: does not disclose exact visual-tokenizer/decoder architecture, reference weighting, role-binding mechanism or Magnific integration details.
- Freshness: high.

### OG-20260827-007 — Imagen architecture as historical contrast
- Authority: official Google Research material
- URL: https://imagen.research.google/
- Verified: 2026-08-27
- Surface/scope: earlier Google text-to-image architecture; comparison only, not Nano Banana Pro
- Supports: original Imagen used a frozen T5 text encoder, conditional diffusion image generation and diffusion super-resolution stages, demonstrating that image-generation systems can have materially different conditioning/generation mechanics.
- Limitation: no claim about Nano Banana Pro internals may be inferred from Imagen architecture.
- Freshness: low; historical architecture is stable.

### PR-20260826-001 — ReWeaver: topology-accurate garment reconstruction
- Authority: peer-reviewed CVPR 2026
- URL: https://openaccess.thecvf.com/content/CVPR2026/html/Li_ReWeaver_Towards_Simulation-Ready_and_Topology-Accurate_Garment_Reconstruction_CVPR_2026_paper.html
- Verified: 2026-08-26
- Scope: adjacent garment reconstruction, not Nano Banana Pro
- Supports: sparse multi-view RGB can provide complementary information for garment panels, seams, connectivity/topology; reported reconstruction from as few as four views.
- Limitation: does not imply four views are optimal references for a generative image model.
- Freshness: low/medium; methodological evidence is stable.

### PR-20260826-002 — Characteristic/detail-preserving virtual try-on evidence
- Authority: peer-reviewed ECCV 2018 + ICCV 2023
- URLs:
  - https://openaccess.thecvf.com/content_ECCV_2018/html/Bochao_Wang_Toward_Characteristic-Preserving_Image-based_ECCV_2018_paper.html
  - https://openaccess.thecvf.com/content/ICCV2023/html/Li_Virtual_Try-On_with_Pose-Garment_Keypoints_Guided_Inpainting_ICCV_2023_paper.html
- Verified: 2026-08-26
- Scope: adjacent VTON methods
- Supports: garment identity/detail preservation (including texture/logo/embroidery) is a distinct objective from realism; garment shape and pattern details can fail under pose transfer and should be evaluated separately.
- Limitation: architectures differ from Nano Banana Pro; does not establish prompt/reference rules for our stack.
- Freshness: low; conceptual evidence is stable.

### PR-20260826-003 — DeepDraper fit/drape dependence
- Authority: peer-reviewed ICCV Workshops 2021
- URL: https://openaccess.thecvf.com/content/ICCV2021W/Diff3D/html/Tiwari_DeepDraper_Fast_and_Accurate_3D_Garment_Draping_Over_a_3D_ICCVW_2021_paper.html
- Verified: 2026-08-26
- Scope: adjacent garment draping/simulation
- Supports: garment deformation/folds depend on body shape, pose, measurements and garment style; high-frequency wrinkles are a separate deformation target.
- Limitation: not Nano Banana Pro; used only to justify separating stable garment invariants from pose-dependent folds/drape.
- Freshness: low.

### PS-20260826-001 — GS1 Product Image Specification Standard
- Authority: industry standard
- URL: https://www.gs1.org/standards/gs1-product-image-specification-standard/current-standard
- Verified: 2026-08-26
- Scope: product-image truth capture, not generative model behavior
- Supports: explicit front/left/back/right product views; additional side/back views when relevant; product states include “worn”; controlled imaging is used to expose product information.
- Limitation: does not establish which references help Nano Banana Pro.
- Freshness: medium.

### PS-20260826-002 — Clothing photography alternate views and close-ups
- Authority: professional secondary source (Shopify)
- URL: https://www.shopify.com/blog/clothing-photography
- Verified: 2026-08-26
- Scope: apparel product photography
- Supports: front/back/side views for fuller product representation and close-ups for details such as pockets, fabric texture and stitching.
- Limitation: professional capture guidance, not causal generative-model evidence.
- Freshness: medium.

---

## Current synthesis records

- `03_RESEARCH/MAGNIFIC_SPACES_CORE_INTEGRATION_CONTRACT.md`
- `03_RESEARCH/NANO_BANANA_PRO_APPAREL_SKU_FIDELITY_20260826.md`
- `03_RESEARCH/NANO_BANANA_PRO_FASHION_CONTROL_ARCHITECTURE_20260827.md`
- `03_RESEARCH/NANO_BANANA_PRO_MULTIMODAL_REFERENCE_MECHANICS_20260827.md`

---

## Required next current-surface evidence

### Magnific Spaces exact account capture
- Nano Banana Pro model-selector tooltip/feature tags;
- exact max Reference Images tag;
- actual exposed resolutions/settings;
- Seed availability;
- Smart Prompt / Negative Prompt availability and state;
- Image Prompt Strength / Guidance Scale or equivalent if exposed;
- generation-count control.

### Controlled product evidence
- actual authoritative trousers/SKU references;
- product truth manifest and critical invariants;
- current successful/failed output cases;
- reference role/count behavior under product-first QC;
- sequential degradation cases/counterexamples.

### Multimodal-reference mechanics — exact-stack tests
- direct Reference connection vs Text-node `@mention` only;
- stable ordering/index semantics of multiple Spaces references;
- Spaces reference resize/recompression behavior;
- any reference-strength normalization or dilution as count grows;
- explicit role assignment vs unlabeled references for PRODUCT/CHARACTER separation;
- compact authority contract vs full visual restatement when references already carry visual truth.

### Later P3/P5 research/testing
- exact-stack reference-conditioned generation behavior;
- subject identity preservation;
- image editing drift / repeated resynthesis;
- instruction framing / target-state description;
- broader apparel/product visual fidelity validation.