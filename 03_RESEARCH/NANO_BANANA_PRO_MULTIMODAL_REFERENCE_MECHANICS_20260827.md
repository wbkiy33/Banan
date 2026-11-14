# NANO BANANA PRO — MULTIMODAL REFERENCE MECHANICS

**Verified:** 2026-08-27  
**Scope:** Nano Banana Pro = `gemini-3-pro-image`, with special attention to Magnific Spaces Image Generator  
**Status:** current bounded research; not an `OPERATIONAL_RULE`

## Executive conclusion
The strongest current abstraction is:

`text tokens + visual tokens -> joint multimodal model computation -> generated image`

What is externally supported:
1. Magnific Spaces supplies distinct Text Prompt and Image Reference channels to Image Generator.
2. Nano Banana Pro / Gemini 3 Pro Image is natively multimodal and accepts text + image inputs.
3. Gemini documentation treats image inputs as finite visual/tokenized representations, not immutable pixel locks.
4. Google demonstrates multi-image object/person composition and recommends clear reference naming/roles **when role assignment is needed**.
5. Exact Nano Banana Pro visual tokenizer, decoder, reference weighting, role-binding mechanism and Magnific request serialization are not public.

Operationally:
- **image = high-bandwidth but semantically broad visual evidence**;
- **text = semantically explicit task/spec/disambiguation information**.

Crucial correction under current Banan evidence: this does **not** imply that every reference image requires an explicit textual role. Several images may all contribute jointly to one semantic authority when no material source conflict needs to be explained.

---

## 1. Magnific Spaces layer

### EXTERNAL_FACT
Official Magnific Spaces documentation describes:
- Text data from Text/Prompt;
- multiple Image References through Image Generator `Reference`;
- model-specific reference limits and controls.

Sources:
- https://www.magnific.com/ai/docs/nodes-and-connections
- https://www.magnific.com/ai/docs/image-nodes
- https://www.magnific.com/ai/docs/image-models-and-modes

### Exact-surface UNKNOWN
Current docs do not disclose:
- exact ordering/serialization of several Reference connections to Nano Banana Pro;
- hidden resize/recompression;
- whether an image-node `@mention` equals a physical Reference;
- whether Magnific wraps/rewrites prompts;
- exact selected-model Seed/other inspector controls in the user's current account.

For authoritative visual content, direct Image Generator `Reference` remains the best-documented path.

---

## 2. Text and image inputs carry different information

### Text
Efficient for:
- task intent;
- semantic specification;
- relations between different authorities;
- priorities/conflict policy;
- allowed/prohibited changes;
- discrete facts and absences difficult to infer visually.

Text is poor at losslessly serializing exact visual microgeometry, texture, identity or all spatial relations.

### Image
Gemini documentation describes image inputs as tokenized/processed visual input with finite resolution/token budget.

Sources:
- https://ai.google.dev/gemini-api/docs/tokens
- https://ai.google.dev/gemini-api/docs/image-understanding

Images therefore carry much richer visual information, but every visible property is present together: desired product truth plus incidental body/pose/background/light/etc.

### INFERENCE
Use text for semantic information the visual evidence does not make sufficiently explicit. Do not automatically convert every visible property into text.

---

## 3. Role assignment: conditional, not universal

Google/DeepMind guidance supports clearly identifying characters/objects/references when maintaining consistency or composing several distinct subjects/roles.

Sources:
- https://deepmind.google/models/gemini-image/prompt-guide/
- https://ai.google.dev/gemini-api/docs/image-generation

### Case A — different semantic authorities
Example:
- one image supplies PRODUCT;
- another supplies CHARACTER;
- another supplies ENVIRONMENT.

Here role/boundary text can materially reduce assignment ambiguity.

### Case B — several images of one semantic authority
Example:
- several photographs all provide evidence for the same trousers SKU.

Here per-image role text is **not automatically necessary**. The current Banan exact-stack PRODUCT baseline produced a broadly promising qualitative result from heterogeneous unlabeled same-PRODUCT images.

Evidence:
- `02_EMPIRICAL/OBS-20260827-015_UNLABELED_PRODUCT_FUSION_FIRST_RUN.md`.

Current policy:
- start collectively;
- add individual source-role/precedence language only after a demonstrated ambiguity/conflict or measured benefit.

### Why this matters
An unnecessary reference-role map consumes text/graph complexity and can incorrectly promote incidental source differences into artificial authorities.

---

## 4. Multiple references and conflict
If two images carry overlapping but contradictory information, the model must probabilistically resolve which evidence controls which output property.

Role/conflict text can help, but remains soft conditional guidance rather than a hard feature lock.

Google/DeepMind materials acknowledge that image blending, detail fidelity and consistency remain imperfect capabilities.

Therefore:
- distinguish persistent authorities;
- isolate true conflicts;
- do not invent conflicts simply because inputs are multiple.

---

## 5. PRODUCT-specific consequence
For PRODUCT preparation, Banan currently uses this abstraction:

### Visual channel
All relevant product images jointly carry:
- silhouette/proportions;
- construction;
- material appearance;
- supported worn fit/volume;
- local details at whatever scale the sources expose.

### Text channel
One `PRODUCT_SPEC` can carry:
- product identity/category;
- verified discrete SKU facts;
- absence facts;
- ambiguity resolution;
- targeted correction of observed redesign failures.

### Build/runtime channel
`PRODUCT_BUILD` owns the current requested artifact format/output contract.

Current shape:

`ALL PRODUCT VISUAL EVIDENCE + PRODUCT_SPEC -> PRODUCT_BUILD -> artifact`

Do not create permanent `PRODUCT_TARGET + PRODUCT_CLARIFICATIONS` or `CONSTRUCTION + WEAR + DETAIL` physical nodes unless the split passes `DEC-20260827-014`.

---

## 6. Generative reconstruction / derived physics
The model reconstructs a new image conditioned on the multimodal context; it does not literally paste references together.

Pose-dependent:
- folds;
- wrinkles;
- occlusion;
- perspective;
- light/shadow interaction;
- contact relationships

should normally be regenerated while stable underlying product/person/location truth is preserved.

This aligns with current SCHEME-002 semantics.

---

## 7. Prompt language
No reviewed model/surface source establishes English as a required or generally superior language for Nano Banana Pro.

Google DeepMind's prompt guide explicitly supports multilingual/localized prompting. Therefore language is a runtime implementation variable, not a semantic authority or architecture requirement.

Current rule:
- choose the clearest task/operator language;
- keep language fixed within matched comparisons when not testing language;
- test Russian vs English only if the difference becomes materially relevant.

---

## 8. Current operational implications
1. Use direct `Reference` for visual truth images unless testing another propagation mechanism.
2. Use text where it adds semantic/task information not already adequately carried by the images.
3. Explicitly role-map references when distinct semantic authorities or real conflicts require it.
4. For multiple same-authority images, collective unlabeled processing is a valid simplest candidate.
5. More references are not automatically better; evaluate marginal information gain vs conflict/complexity.
6. Do not infer a hard lock from wording such as “preserve exactly”.
7. Do not split one semantic authority physically without a functional/evidence reason.
8. Prompt language is not fixed by architecture.

---

## 9. High-value exact-stack unknowns
- direct Reference vs image-node `@mention` semantics;
- stable Reference ordering/indexing;
- reference resize/recompression;
- reference-strength normalization/dilution as count changes;
- when explicit per-image roles improve same-PRODUCT reconstruction;
- exact current Nano Banana Pro Spaces reference cap;
- exact selected-model Seed/other inspector controls.

These are experiment/characterization questions, not universal blockers.


---

## 10. Exact-surface follow-up: text nodes, @mentions, prompt preprocessing, and ordering (2026-11-13)

**Type:** EXTERNAL_FACT + scoped INFERENCE/UNKNOWN, not a validated execution rule.
**Question:** What happens when one Magnific Spaces Image Generator takes several Text nodes, image References, and dynamic `@mentions` while using Nano Banana Pro?

### 10.1 Documented Spaces dataflow
- Text node is a source that emits one Text output; its `@mention` can dynamically reference another node's output. The content follows the source when it changes. Source: https://www.magnific.com/ai/docs/text-nodes
- Image Generator exposes `Prompt` (Text input) and `Reference` (multiple Image inputs), plus card prompt supporting `@mentions`; model-specific reference limits. Generic port rule is single connection per input, except designated multi-input ports. Therefore physically separate Text nodes are **not** automatically independent native model channels; the final Prompt value needs a connection, a mention composition, or an upstream text-producing node. Sources: https://www.magnific.com/ai/docs/image-nodes ; https://www.magnific.com/ai/docs/nodes-and-connections
- Spaces supports a separate Assistant node which can read Media and Texts and produce text, potentially serving as an explicit prompt-forming stage. Its existence does not imply it runs invisibly for every Image Generator request. Source: https://www.magnific.com/ai/docs/text-nodes
- Generic Spaces documentation describes `Smart Prompt` as AI rewriting/enhancing and marks inspector features as model-dependent. Inspect exact Nano Banana Pro in account to establish actual support/enabled state. Source: https://www.magnific.com/ai/docs/image-models-and-modes

### 10.2 Magnific Nano Banana Pro API request is structured
The public Magnific API endpoint https://docs.magnific.com/api-reference/text-to-image/post-nano-banana-pro exposes a required `prompt` string and `reference_images` array, each item holding `image`, optional `text`, and `mime_type`; the current API documents a 14-image maximum, 1K/2K/4K and output aspect ratios. In other words, text associated with *an individual reference* is expressible in this API surface. This **does not** prove Spaces maps its Text node names to that field, nor that the provider passes it unchanged to Google. The 14-image API cap must not be promoted as a verified Spaces selector cap.

Magnific separately exposes an `Improve Prompt` API for image/video prompt enrichment: https://docs.magnific.com/api-reference/improve-prompt/post-improve-prompt . Existence of this endpoint is **not** evidence of unconditional preprocessing in Nano Banana Pro Spaces.

### 10.3 Google input/order and model architecture
- The Google API image-generation guide describes Nano Banana Pro as `gemini-3-pro-image`, with multimodal text+image input, up to 14 images at the model/API level, and model-side 'Thinking' that may use intermediate thought images. Source: https://ai.google.dev/gemini-api/docs/image-generation
- Google API content can be an **ordered sequence of typed parts** (text/image). The Magnific API representation is also an ordered array of reference objects. Hence 'no visual numbering in Spaces' does **not** imply 'no input sequence/indices'. The *specific* order imposed by multiple Spaces physical connections and how mention-linked inputs are serialized remain UNKNOWN. Source: https://ai.google.dev/api/generate-content
- Google Gemini 3 Pro Image model card identifies the model as natively multimodal, based on Gemini 3 Pro. The parent model card describes a sparse mixture-of-experts transformer with native multimodal support; neither discloses image tokenizer, generator internals, cross-reference binding or Magnific request mapping. Sources: https://deepmind.google/models/model-cards/gemini-3-pro-image/ ; https://deepmind.google/models/model-cards/gemini-3-pro/
- Google documentation states that image inputs consume token/visual processing resources; exact source-image preprocessing and per-image effective detail in Spaces remain UNKNOWN. Source: https://ai.google.dev/gemini-api/docs/tokens
- Google recommends explicitly defining distinct reference roles when input images have different desired semantics, e.g. pose vs style vs background. This is *prompting guidance*, not a hard attribute lock; it does not make per-image role maps mandatory for several complementary images of one SKU. Source: https://blog.google/products-and-platforms/products/gemini/prompting-tips-nano-banana-pro/

### 10.4 Status of practical claims
| Claim | Current status |
|---|---|
| `@mention` is a Magnific dynamic node reference | EXTERNAL_FACT |
| Image Generator has distinct Prompt and multi-Reference inputs | EXTERNAL_FACT |
| Image Reference may carry associated text in **Magnific API** | EXTERNAL_FACT |
| Spaces automatically sends the visible Image node label to Gemini | UNKNOWN |
| Every generation is invisibly rewritten by a dedicated LLM | UNKNOWN; not established |
| Nano Banana Pro itself supports native multimodal reasoning | EXTERNAL_FACT |
| Multiple Gemini image inputs can be serialized in order | EXTERNAL_FACT at API level |
| Ordering/numbering of Spaces references is absent | UNJUSTIFIED; actual mapping UNKNOWN |
| Direct Image Reference and image `@mention` are equivalent | UNKNOWN |
| A reference `@mention` without Reference port truly passes image pixels | UNKNOWN |
| Reference count automatically increases visual fidelity | NOT ESTABLISHED |

### 10.5 Minimal controlled tests for exact Spaces UI (PLAN ONLY)
1. **Actual @ binding vs plain label:** create one image node with a distinctive color/shape; test direct Reference only, selected actual `@mention` only, both, neither. Fix prompt intent/resolution and inspect whether image information is used; multiple repetitions because one sample is inconclusive. Include a separate manually typed `@name` without selection if UI permits. Avoid mistaking mere visually guessable object classes for definitive reference reading.
2. **Order/renaming:** two intentionally contradictory but unmistakable reference images A/B; compare reversed physical connection construction, renamed node labels, and explicit text roles. Distinguish whether identity mapping changes vs ordinary stochastic noise. Inspect actual connected bindings, not merely screen placement.
3. **Text aggregation:** same literal final prompt as one Text node, as a dynamic `@mention` to Text, and as output of an Assistant (note that Assistant may change wording); compare only after verifying the actual text strings are equivalent. Split text by physical nodes is not proven to create different model channels.
4. **Optional preprocessing:** if the selected Nano Banana Pro inspector shows Smart Prompt, compare on/off with identical prompt, images and settings; keep output QC and original/revised prompt visibility separate from inferences about internal mechanism.
5. **Reference scaling:** compare native/cropped/detail input at controlled artifact targets; record dimensions, exact connections and loss of high-frequency SKU information. Do not claim a specific tokenizer or normalization implementation from visual outcome alone.

**Boundary:** These are tests/proposals, not evidence of successful model control. Keep exact-input/output/run observations with the actual workspace or experiment result before promotion.


## 11. Initial noise, seed and supplied image grain (2026-11-14)

Research only; no exact-stack run. Seed is a random-generator initializer, not a noise tensor. Pixel-space DDPM and latent diffusion are documented distinct examples (https://proceedings.nips.cc/paper/2020/hash/4c5bcfec8584af0d967f1ab10179ca4b-Abstract.html ; https://openaccess.thecvf.com/content/CVPR2022/html/Rombach_High-Resolution_Image_Synthesis_With_Latent_Diffusion_Models_CVPR_2022_paper.html). Autoregressive image token sampling is a documented counterexample to universal pixel-noise initialization (https://openai.com/research/dall-e/). SDEdit deliberately corrupts its input before denoising; this is adjacent research, not evidence for Nano Banana Pro (https://arxiv.org/abs/2108.01073).

Google's Gemini 3 Pro Image model card establishes the Gemini 3 Pro basis but does not disclose the image-generation initialization or reference-noising path (https://deepmind.google/models/model-cards/gemini-3-pro-image/). General Gemini GenerationConfig exposes a decoding seed; its relationship to image synthesis randomness is not established (https://ai.google.dev/api/generate-content). Magnific public Nano Banana Pro API request schema does not document seed (https://docs.magnific.com/api-reference/text-to-image/post-nano-banana-pro); Spaces Image Generator lists model-dependent Seed (https://www.magnific.com/ai/docs/image-nodes), not proof of availability in the specific account/model inspector. If available, compare identical requests with repeated fixed seeds vs changed seeds; output similarity characterizes reproducibility, not architecture. Deliberately adding visible noise to a reference is a separate input intervention, not seed control. Pose/no-pose comparison can test effect on detail/retention, not demonstrate an internal redraw switch or denoising mechanism.
