# Nano Banana Pro apparel SKU fidelity — evidence map

**Date:** 2026-08-26  
**Status:** scoped fresh research during P2 blocker/product-intake work; not a promoted rule set  
**Exact production surface:** Magnific Spaces  
**Model:** Nano Banana Pro  
**Representative product:** specific trousers/pants; exact SKU details remain UNKNOWN until established from product references  
**Related:** `DEC-20260826-004`, `MAGNIFIC_SPACES_CORE_INTEGRATION_CONTRACT.md`, `EXP-20260826-003_IMAGE_MENTION_VS_REFERENCE_PORT_PLAN.md`

## Purpose

Establish what current evidence does and does not support about preserving a specific apparel SKU while generating a continuous on-location fashion series with fixed product, model and location but changing shot/pose/camera composition.

This file separates:
- visual truth acquisition / completeness;
- Nano Banana Pro model-level capabilities and vendor guidance;
- exact Magnific Spaces mechanics;
- adjacent research that motivates hypotheses but does not prove behavior in our stack;
- controlled experiments still required.

No specific feature of the representative trousers is asserted here.

---

## 1. Current high-authority external facts

### EF-APP-001 — Magnific Spaces uses physical Image Generator `Reference` inputs for visual guidance

**Type:** EXTERNAL_FACT  
**Source:** official Magnific Spaces docs, verified 2026-08-26  
**URLs:**
- https://www.magnific.com/ai/docs/image-nodes
- https://www.magnific.com/ai/docs/image-models-and-modes

The Spaces Image Generator has a dedicated multi-image `Reference` input. Magnific describes reference images as visual guides/anchors and explicitly states that the reference-image limit is model-specific and shown in the selected model's feature tags.

**Boundary:** this establishes the documented visual-input mechanism, not deterministic semantic role locking and not the exact current Nano Banana Pro cap in the user's account.

### EF-APP-002 — Gemini 3 Pro Image / Nano Banana Pro supports multi-image professional asset production

**Type:** EXTERNAL_FACT  
**Source:** official Google Gemini API docs, verified 2026-08-26  
**URLs:**
- https://ai.google.dev/gemini-api/docs/image-generation?hl=en
- https://ai.google.dev/gemini-api/docs/models/gemini-3-pro-image

Google identifies `gemini-3-pro-image` as Nano Banana Pro and positions it for professional asset production / high-fidelity product mockups and complex instructions.

Google's current image-generation guide states that Gemini 3 image models can accept up to 14 reference images. In its category table, Gemini 3 Pro Image is listed with up to 6 object images for high-fidelity inclusion, up to 5 character images for character consistency, and up to 3 style references within the total request.

**Important internal documentation conflict:** the same Google guide's limitations section separately states that `gemini-3-pro-image` “supports 5 images with high fidelity, and up to 14 images in total.” Therefore `5` vs `6 object images` must not be converted into an exact high-fidelity optimum. This conflict is recorded as documentation ambiguity.

**Boundary:** Google API capability is model-level evidence, not proof of Magnific Spaces' exact cap, ordering, serialization or optimum.

### EF-APP-003 — Google documents fashion composition from separate garment and person images

**Type:** EXTERNAL_FACT  
**Source:** official Google Gemini image-generation guide, verified 2026-08-26  
**URL:** https://ai.google.dev/gemini-api/docs/image-generation?hl=en

Google's “advanced composition” example supplies an isolated dress image and a separate full-body person image, then instructs the model to take the dress from the first image and put it on the woman from the second image for a professional e-commerce fashion photograph.

**Supports:** the underlying model family can consume separate product/person visual sources and a prompt that assigns different semantic roles to them.

**Does not prove:** that Magnific Spaces preserves physical Reference connection order as “first/second image,” that an isolated garment source is always superior to an on-body source, or that this transfer preserves every SKU detail.

### EF-APP-004 — Google recommends explicit preservation of critical details

**Type:** EXTERNAL_FACT / vendor prompting guidance  
**Source:** official Google Gemini image-generation guide, verified 2026-08-26  
**URL:** https://ai.google.dev/gemini-api/docs/image-generation?hl=en

Google's “high-fidelity detail preservation” guidance says critical details such as a face or logo should be described in detail together with the edit request. Its template explicitly instructs that protected features remain completely unchanged while the requested element/change is integrated naturally.

The same guide recommends:
- being hyper-specific when control matters;
- providing context/intent;
- making small, explicit changes such as “keep everything the same, but change ...”;
- preferring semantically positive descriptions of the desired state over simple negative-token lists.

**Supports:** preserve/change-only and explicit critical-invariant prompt clauses are evidence-backed candidates.

**Does not prove:** the best verbosity, the best anti-redesign wording, or that a longer invariant list always improves apparel fidelity.

### EF-APP-005 — Magnific's current public Nano Banana Pro claims and recommendation are not a Spaces optimum

**Type:** EXTERNAL_FACT / vendor capability + vendor recommendation  
**Sources:** official Magnific, verified 2026-08-26  
**URLs:**
- https://www.magnific.com/ai/image-generator
- https://www.magnific.com/blog/nano-banana-pro-use-cases/
- https://docs.magnific.com/api-reference/text-to-image/post-nano-banana-pro

Current cross-surface facts differ:
- public standalone Magnific Image Generator presentation: Nano Banana Pro can combine up to 14 reference images;
- Magnific API endpoint: `reference_images` maximum 3;
- Magnific vendor use-case article: recommends no more than 3 image references for best results;
- Magnific Spaces: exact reference maximum is model-specific and must be read from the current model tooltip.

**Conclusion:** `technical cap`, `vendor recommendation`, and `task-specific optimum` are distinct quantities. No fixed optimum is established for our Spaces apparel task.

---

## 2. Evidence about garment truth capture (not Nano Banana Pro causal proof)

### EF-APP-006 — Multiple product views document different visible product faces

**Type:** EXTERNAL_FACT / industry imaging standard  
**Source:** GS1 Product Image Specification Standard, current standard page checked 2026-08-26  
**URL:** https://www.gs1.org/standards/gs1-product-image-specification-standard/current-standard

GS1 explicitly encodes front, left, back, right and other product views and recommends additional side/back views when they contain information relevant to users. It also distinguishes product states including “worn.”

**Use in Banan:** supports treating alternate full views as separate truth-coverage roles when they reveal otherwise unseen product information.

**Boundary:** GS1 is a product-imaging standard, not generative-model evidence.

### EF-APP-007 — Professional clothing photography uses alternate views and close-ups to expose product information

**Type:** EXTERNAL_FACT / professional secondary guidance  
**Source:** Shopify clothing photography guide, checked 2026-08-26  
**URL:** https://www.shopify.com/blog/clothing-photography

The guide recommends front/back/side views for a more complete garment representation and close-ups for details such as pocket design, fabric texture and stitching quality.

**Use in Banan:** supports detail crops and alternate views as candidate truth-documentation inputs.

**Boundary:** does not prove that Nano Banana Pro benefits from every extra view or close-up.

### PR-APP-001 — Sparse multi-view imagery can carry garment topology/seam information

**Type:** EXTERNAL_FACT / peer-reviewed adjacent research  
**Source:** Li et al., “ReWeaver: Towards Simulation-Ready and Topology-Accurate Garment Reconstruction,” CVPR 2026  
**URL:** https://openaccess.thecvf.com/content/CVPR2026/html/Li_ReWeaver_Towards_Simulation-Ready_and_Topology-Accurate_Garment_Reconstruction_CVPR_2026_paper.html

ReWeaver reconstructs garment panels, seams and connectivity from sparse multi-view RGB images and reports topology/seam-panel gains.

**Use in Banan:** supports the general information argument that multiple views can reveal construction/topology unavailable from one view.

**Boundary:** different architecture/task; not evidence that four views are optimal for Nano Banana Pro.

### PR-APP-002 — Garment identity/detail preservation is separable from realism

**Type:** EXTERNAL_FACT / peer-reviewed adjacent research  
**Sources:**
- Wang et al., “Toward Characteristic-Preserving Image-based Virtual Try-On Network,” ECCV 2018: https://openaccess.thecvf.com/content_ECCV_2018/html/Bochao_Wang_Toward_Characteristic-Preserving_Image-based_ECCV_2018_paper.html
- Li et al., “Virtual Try-On with Pose-Garment Keypoints Guided Inpainting,” ICCV 2023: https://openaccess.thecvf.com/content/ICCV2023/html/Li_Virtual_Try-On_with_Pose-Garment_Keypoints_Guided_Inpainting_ICCV_2023_paper.html

These works explicitly identify preservation of garment characteristics such as texture/logo/embroidery and preservation of garment shape/pattern detail under pose transfer as distinct technical objectives.

**Use in Banan:** supports separate QC dimensions for construction/shape and fine product details instead of one aesthetic score.

**Boundary:** not Nano Banana Pro internals.

### PR-APP-003 — Fit/drape and wrinkles are pose/body dependent

**Type:** EXTERNAL_FACT / peer-reviewed adjacent research  
**Source:** Tiwari & Bhowmick, “DeepDraper: Fast and Accurate 3D Garment Draping Over a 3D Human Body,” ICCV Workshops 2021  
**URL:** https://openaccess.thecvf.com/content/ICCV2021W/Diff3D/html/Tiwari_DeepDraper_Fast_and_Accurate_3D_Garment_Draping_Over_a_3D_ICCVW_2021_paper.html

The work models garment deformation as a function of body shape, pose, measurements and garment style, and explicitly targets high-frequency wrinkles/folds.

**Use in Banan:** supports separating stable garment identity/construction from pose-dependent folds/drape and treating fit as a garment-body relation rather than a single immutable silhouette.

**Boundary:** adjacent cloth-simulation research, not a Nano Banana Pro causal model.

---

## 3. Product truth ontology for experiments

The following separation is an **INFERENCE / experimental schema**, not a claim about Nano Banana Pro internals.

### Garment identity
The holistic determination that the output depicts the same SKU, not merely a similar product category/style. Identity is judged from the combined invariant evidence below.

### Garment construction
Stable structural/topological relationships actually visible in evidence: components, panels, seams, pocket structures, waistband/closure/hardware arrangement, etc. Only items established by product truth may enter QC.

### Proportions / cut
Relative geometry of the garment: length relationships, width/taper relationships, rise/waist/leg geometry and silhouette characteristics insofar as they are observable. Perspective and pose must be accounted for.

### Fit
Relationship between the garment and the specific wearer's body: where it sits, degree and distribution of ease/tension, and characteristic body-garment spacing. Fit can change locally with pose but should not become a materially different size/cut.

### Material character
Stable visual identity of the material: texture scale, weave/surface character, weight/stiffness impression, sheen/reflectance and pattern/color behavior insofar as established by evidence. Appearance may vary with light and angle without changing material identity.

### Pose-dependent folds / drape
Not a fixed invariant. Folds, wrinkles and drape should change physically plausibly with pose, gravity, contact and camera viewpoint. Exact fold copying is not required and can be wrong.

### SKU-defining details
Discrete visible details whose presence, absence, geometry or placement distinguishes the SKU. These must be enumerated from actual product references before scoring; none are invented here.

---

## 4. Candidate visual truth roles

These roles describe what information a source can contribute. Their marginal value in Magnific Spaces + Nano Banana Pro remains to be tested.

| Candidate role | Evidence-supported information value | Nano Banana Pro status |
|---|---|---|
| Full overall on-body view (`BASE`-like) | outfit context, body proportions, global cut, fit, styling | current working input; effectiveness observed only qualitatively |
| Isolated/canonical garment full view | product shape/details with reduced person/background entanglement; Google fashion example uses isolated dress input | model-level supported use case; superiority UNKNOWN |
| Alternate full view: back/side/3Q as needed | exposes product faces/construction hidden in main view | truth-coverage supported; model benefit UNKNOWN |
| Detail crop of SKU-defining region | makes small construction/trim/texture evidence more observable | truth-coverage supported; model benefit UNKNOWN |
| Material/texture close-up | isolates texture/surface character if main views do not resolve it | candidate subset of detail crop; benefit UNKNOWN |
| Neutral on-body fit view | directly encodes garment-body relationship | INFERENCE supported by fit/drape literature; benefit UNKNOWN |

Do not add a view merely because it is conventionally named. A reference is useful only if it contributes nonredundant authoritative information or proves helpful empirically.

---

## 5. Reference count: current bounded conclusion

**Status:** UNKNOWN / experiment required.

What is known:
- Spaces has a model-specific technical maximum shown in the current model feature tag.
- Google model-level docs allow a large multi-image context and describe high-fidelity object/character reference categories.
- Magnific standalone marketing advertises up to 14 for Nano Banana Pro.
- Magnific API caps the same named model endpoint at 3.
- Magnific vendor guidance recommends no more than 3 for best results in its standalone use-case article.

What is not known:
- exact current Spaces cap in the user's account;
- the product-specific optimum;
- whether conflict is driven mainly by count, contradictory content, role ambiguity, image quality, redundant views, or another factor;
- whether garment refs should consume a larger share of the available reference budget under product-first QC.

**Research stance:** test marginal information gain and conflict; do not choose `3`, `5`, `6`, `14` or any other count as a rule from documentation alone.

---

## 6. Physical Reference vs resolved image mentions

### Established
- Physical Image Generator `Reference` is the documented Spaces visual-guidance input.
- Resolved image-node mentions in Text exist as Spaces relations.

### UNKNOWN
- whether resolved mentions carry image data to Nano Banana Pro in the same way as physical `Reference`;
- whether using both mechanisms improves role assignment;
- whether both mechanisms duplicate/over-weight a source.

### Experiment
Retain `EXP-20260826-003` as the matched Reference-only vs Reference+resolved-mentions test. Product-first QC from `04_EXPERIMENTS/PRODUCT_FIRST_APPAREL_QC_V0_1.md` should be primary.

---

## 7. Reference order / semantic role binding

### Model-level evidence
Google API examples explicitly refer to “first image” and “second image” while supplying garment and person inputs in a known ordered request. This demonstrates ordinal role assignment is a supported prompting pattern at the Gemini API level.

### Exact Spaces uncertainty
Magnific Spaces docs do not currently document:
- how several physical `Reference` connections are serialized or ordered for Nano Banana Pro;
- whether connection order is stable/user-visible;
- whether the model receives role labels for those connections;
- whether resolved node mentions add a more reliable role binding.

**Status:** UNKNOWN / controlled order test required. Do not assume canvas position or connection chronology equals model input order.

---

## 8. Prompt constructions — evidence map

### Preserve/change-only
**Status:** evidence-backed candidate.  
Google explicitly demonstrates “keep ... unchanged” / “change only ...” patterns for image editing and critical-detail preservation.

### Explicit product priority
**Status:** HYPOTHESIS for our task.  
It is logically consistent with product-first objective and can resolve instruction conflicts, but no reviewed source proves that priority wording alone increases SKU fidelity.

### Enumerated critical invariants
**Status:** evidence-backed candidate, SKU list still UNKNOWN.  
Google recommends detailed descriptions of critical details. Actual invariants must be extracted from the product truth references before use.

### Anti-redesign language
**Status:** HYPOTHESIS.  
A concise no-redesign boundary may help, but Google also recommends semantically positive target-state descriptions rather than relying on negative-token lists. Negative-heavy vs compact positive invariant contracts require matched comparison.

### Compact contract vs long contract
**Status:** UNKNOWN.  
No reviewed source establishes that more text is better. Test matched semantic content with different framing/verbosity only after product truth is explicit.

---

## 9. Strongest current synthesis

### INFERENCE I-APP-001 — Product truth should be decomposed before prompt optimization
A single `BASE` can contain garment, body, fit, face, pose and background information. Because these dimensions can conflict and because product fidelity is priority #1, the product should first receive an explicit truth manifest and independent QC dimensions before deciding whether to split or add references.

This does **not** yet require changing MASTER v1.2.

### INFERENCE I-APP-002 — Reference selection should optimize nonredundant product information, not raw count
Alternate views/detail crops are justified when they reveal otherwise unavailable authoritative product information. More references can also create role/conflict risk. Therefore the test target is marginal SKU-fidelity gain per added source, not maximizing count.

### INFERENCE I-APP-003 — Stable product identity and dynamic drape must not be conflated
Construction/material/cut/SKU details are preservation targets. Exact folds and wrinkles are not; they should respond naturally to pose/body/contact while preserving the underlying garment.

---

## 10. Required controlled experiments

Minimal high-value suite:

1. `EXP-20260826-004_PRODUCT_TRUTH_REFERENCE_PACK_PLAN.md` — which product reference roles add SKU fidelity and where marginal conflict begins.
2. `EXP-20260826-003_IMAGE_MENTION_VS_REFERENCE_PORT_PLAN.md` — physical Reference only vs Reference + resolved image mentions, using the chosen product truth pack.
3. `EXP-20260826-005_REFERENCE_ORDER_SENSITIVITY_PLAN.md` — whether physical Reference order changes product/role fidelity in Spaces.
4. `EXP-20260826-006_PRODUCT_PRESERVATION_PROMPT_CONTRACT_PLAN.md` — compact preserve/change-only contract vs explicit critical-invariant contract; anti-redesign-heavy wording only as a follow-up if needed.

All experiments use `PRODUCT_FIRST_APPAREL_QC_V0_1.md` and record rejects.

---

## 11. Blocking unknown before generation tests

Capture the current user's Nano Banana Pro model tooltip/inspector in Magnific Spaces:
- exact `Reference Images` maximum;
- exact exposed resolutions;
- Seed availability;
- Smart Prompt availability/state;
- Negative Prompt availability;
- Image Prompt Strength / Guidance Scale or related controls if exposed;
- generation-count control.

Until captured, experiment plans are valid but generation settings are not frozen.
