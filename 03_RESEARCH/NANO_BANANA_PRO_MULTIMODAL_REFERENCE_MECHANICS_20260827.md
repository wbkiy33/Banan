# NANO BANANA PRO — MULTIMODAL REFERENCE MECHANICS

**Verified:** 2026-08-27  
**Scope:** Nano Banana Pro = `gemini-3-pro-image`, with special attention to use through Magnific Spaces Image Generator.  
**Purpose:** explain what can be established about the path from text + multiple image references to a generated image, distinguish text from image input mechanically, and mark exact internal/Spaces details that remain unknown.

## Executive conclusion

The strongest current model is **not** “the prompt is converted to a caption and the references are copied into it”, and it is also **not justified** to model Nano Banana Pro as a conventional Stable-Diffusion-style text encoder + diffusion UNet.

What is externally supported is:

1. Magnific Spaces passes **typed Text and Image data** into the Image Generator; its `Reference` port accepts multiple images.
2. Nano Banana Pro is a **natively multimodal reasoning model** based on Gemini 3 Pro.
3. Gemini input is tokenized across modalities: text becomes text tokens; images consume visual/image tokens after visual preprocessing. Current Gemini documentation explicitly counts image inputs as tokens and tiles larger images.
4. Gemini 3 Pro is a sparse **Mixture-of-Experts Transformer** with native multimodal support. The model therefore processes text and visual information inside one multimodal transformer context rather than requiring the image to be reduced to a natural-language description first.
5. Text can assign **semantic roles** to image inputs (for example, one image for pose and another for style). Google explicitly recommends defining the role of each uploaded reference.
6. Gemini 3 image generation uses an enabled-by-default **Thinking** process and may generate up to two interim “thought images” to test composition/logic before the final image.
7. The exact visual tokenizer, image-output decoder/generator, attention topology, role-binding implementation, reference weighting, and Magnific-to-Google request serialization are **not publicly documented** for Nano Banana Pro.

Operationally, an image reference should be treated as a **high-bandwidth visual evidence channel**, while text is a **semantic control / disambiguation channel**. Text tells the model what meaning and authority to assign to portions of the visual evidence; it does not create a hard feature lock.

---

## 1. Magnific Spaces layer: what is actually sent downstream

### EXTERNAL_FACT
Official Magnific Spaces documentation describes typed dataflow:
- Text nodes carry Text;
- image/media nodes carry Image;
- the Image Generator accepts a Text prompt plus optional reference image(s);
- the `Reference` input accepts multiple images, with a model-dependent limit.

Sources:
- https://www.magnific.com/ai/docs/nodes-and-connections
- https://www.magnific.com/ai/docs/image-nodes

### Important boundary
Spaces documentation establishes **workflow dataflow**, not the exact request body sent to Google. It does not disclose:
- whether references are resized/recompressed before model submission;
- the ordering assigned to multiple connected images;
- whether a Text-node `@mention` of an image is serialized as a true image part, metadata, or another internal representation;
- whether Magnific wraps, rewrites, or augments the user's prompt for Nano Banana Pro;
- whether all model-side controls exposed by Google are passed through unchanged.

Therefore these are `UNKNOWN` for the exact Magnific Spaces stack until directly measured or documented.

### Operational consequence
For a reference whose visual content is authoritative, the most defensible current path is to ensure it is supplied through the generator's actual **Image / Reference input**. Text should then describe the reference's semantic role and boundaries. A text mention alone should not be assumed equivalent to a direct image input until exact-stack testing proves equivalence.

---

## 2. Text input and image input are mechanically different

### Text
Text is tokenized into discrete language tokens, mapped into learned internal representations, and processed by the Transformer.

Text is especially efficient for:
- task intent;
- semantic role assignment;
- relations between references;
- priorities and conflict policy;
- allowed vs prohibited changes;
- naming abstract properties that may not be visually unambiguous.

Text is poor at losslessly encoding exact visual microgeometry, texture, proportions, subtle identity cues, or all spatial relationships of a real garment/person/scene.

### Image
Current Gemini documentation states that **all input, including images, is tokenized**. It documents image-token budgeting and visual tiling for larger images; Gemini 3 also exposes `media_resolution`, which controls the token budget allocated to visual inputs.

Sources:
- https://ai.google.dev/gemini-api/docs/tokens
- https://ai.google.dev/gemini-api/docs/image-understanding

This means the model does not receive a photograph as a magical immutable bitmap authority. The image is transformed into an internal visual representation with finite token/compute budget.

### INFERENCE
The practical distinction is therefore:

- **text = low-bandwidth but semantically explicit control**;
- **image = high-bandwidth but semantically ambiguous visual evidence**.

The image contains far more visual detail than a short description, but it does not inherently tell the model **which** visible details must control the result. Text supplies that disambiguation.

This explains why the pair

`reference image + explicit role`

is normally more controllable than either:

`reference image alone`

or

`long textual serialization of everything visible in the reference`.

---

## 3. What happens inside the Gemini/Nano Banana Pro reasoning context

### EXTERNAL_FACT
The Gemini 3 Pro Image model card states:
- Nano Banana Pro is `Gemini 3 Pro Image`;
- it is natively multimodal;
- it accepts text and image inputs;
- it is based on Gemini 3 Pro.

Source:
- https://deepmind.google/models/model-cards/gemini-3-pro-image/

The Gemini 3 Pro model card states that Gemini 3 Pro is a sparse **Mixture-of-Experts Transformer** with native multimodal support for text, vision, and audio. It dynamically routes input tokens to subsets of model parameters (“experts”).

Source:
- https://deepmind.google/models/model-cards/gemini-3-pro/

### INFERENCE — joint multimodal conditioning
The best-supported mechanistic abstraction is:

`text tokens + visual tokens -> shared multimodal transformer computation -> task/scene representation -> image-generation reasoning/output`

This should be understood as **joint conditional inference**, not as independent votes from two image references plus a prompt.

The model's learned attention/routing can connect language concepts such as “the trousers from Image A” with visual features represented by the tokens originating from Image A. Those associations are learned and probabilistic, not hard database pointers to an exact garment mesh or identity vector.

### What role instructions do
Google explicitly recommends: “When using uploaded images, clearly define the role of each.” Example roles include one image for pose, another for style, another for background.

Source:
- https://blog.google/products-and-platforms/products/gemini/prompting-tips-nano-banana-pro/

Thus a statement such as:

`Image A controls garment design and construction; Image B controls person identity and body proportions; do not inherit pose/background from either.`

is best understood as **semantic routing/disambiguation inside the multimodal context**. It increases the probability that the model associates the right visual evidence with the right output dimension. It does **not** create a guaranteed isolated channel, mask, layer, or immutable lock unless the product surface supplies such a dedicated mechanism.

---

## 4. Multiple references: why conflicts and bleed happen

Suppose two references contain overlapping information:
- Reference A shows the correct trousers but also a particular body, pose and location.
- Reference B shows the correct person but also different clothes, pose and lighting.

Both images contribute visual tokens containing **all visible information**, not only the features the user cares about.

### INFERENCE
The model must solve a latent assignment problem:
- which visual evidence identifies the product?
- which identifies the person?
- which details are incidental?
- which properties must remain stable?
- which properties should be regenerated for the requested shot?

Explicit role/boundary text reduces ambiguity in that assignment. This is the mechanistic reason to use semantic authorities such as PRODUCT / CHARACTER / ENVIRONMENT rather than assuming a reference “means” only one thing by itself.

### Important limitation
A role declaration is **soft conditional control**. If references are contradictory, low quality, visually entangled, or the requested transformation is difficult, the model can still blend identities, transfer incidental styling, alter garment details, or hallucinate missing structure. Google itself lists complex image blending, fine-detail fidelity and character consistency as imperfect capabilities.

Sources:
- https://deepmind.google/models/gemini-image/pro/
- https://deepmind.google/models/model-cards/gemini-3-pro-image/

---

## 5. Thinking and image synthesis

### EXTERNAL_FACT
Google's current Gemini image-generation documentation states that Gemini 3 image models use a mandatory Thinking process for complex image prompts. The model can generate up to two interim **thought images** to test composition and logic; the final thought-image stage becomes the final rendered image.

Source:
- https://ai.google.dev/gemini-api/docs/image-generation

### INFERENCE
For multi-reference composition, the model should therefore not be conceptualized as immediately “painting pixels from references”. There is a reasoning/generation trajectory in which it can form and revise an intermediate visual solution before producing the final output.

### UNKNOWN
Google does not publicly specify for Nano Banana Pro:
- exact visual-tokenizer architecture/codebook;
- whether final image generation is autoregressive, diffusion-based, hybrid, or uses another decoder at every stage;
- exact token-to-pixel decoder;
- exact attention maps or reference weighting;
- how the interim thought images are internally conditioned on each reference.

The older Gemini 1 technical report documented native image output through **discrete image tokens**, but that is historical family evidence and must not be promoted to a claim that Gemini 3 Pro Image uses the identical tokenizer/decoder architecture.

Historical source:
- https://deepmind.google/gemini/gemini_1_report.pdf

---

## 6. Nano Banana Pro is not mechanically representative of every image model

The user's broad intuition that text and images become machine-readable representations is directionally correct, but the claim that **all** image-generation neural networks work the same way is false.

### Contrast: classic diffusion text-to-image
Google's original Imagen architecture used:
- a frozen T5 text encoder;
- text embeddings as conditioning;
- a conditional diffusion model to generate a low-resolution image;
- diffusion super-resolution stages.

Source:
- https://imagen.research.google/

Other diffusion control systems may use cross-attention, adapters, ControlNet-like branches, inversion, or dedicated image encoders. In those systems, text and reference images can enter through physically different conditioning paths.

Nano Banana Pro instead belongs to Google's **native multimodal Gemini Image** family. Therefore operational intuitions learned from Stable Diffusion / SDXL / ControlNet / IP-Adapter should not be transferred as statements about Nano Banana Pro internals without evidence.

---

## 7. Practical model for Banan apparel work

For current production reasoning, use this abstraction:

### A. Visual truth channel
References provide direct evidence for things that are expensive or lossy to verbalize:
- exact garment silhouette and proportions;
- construction details;
- face/head/body identity;
- environment geometry/materials;
- photographic appearance.

### B. Semantic authority channel
Text defines:
- which reference owns which dimension;
- which visible properties are critical;
- which incidental properties must not transfer;
- what changes in the current shot;
- what must remain invariant;
- success criteria.

### C. Generative reconstruction
The model does not literally paste the truth channels together. It **reconstructs a new image** conditioned on the joint multimodal context. Pose-dependent cloth folds, occlusion, perspective, lighting interaction and newly visible surfaces are synthesized rather than copied verbatim.

### D. QC implication
Because reference adherence is probabilistic rather than a hard lock, garment/SKU truth, identity truth and photographic plausibility must be evaluated independently after generation.

---

## 8. Current operational implications

1. Do not duplicate all visible reference information into text by default. The image is already a first-class visual channel.
2. Use text where it adds **semantic information the pixels do not specify**: authority, role, priority, exclusions, current task and success criteria.
3. If two references overlap semantically, explicitly state which one wins for each contested dimension.
4. Avoid asking one reference to be simultaneously the authority for unrelated dimensions unless that is actually intended.
5. High-resolution/detail references can matter because visual inputs have finite token/resolution budgets; however the exact Magnific preprocessing and media-resolution policy remain unknown.
6. More references are not automatically better: every extra image adds useful evidence **and** additional incidental/conflicting evidence. Optimal count is task-dependent and remains an experiment question in the exact Spaces stack.
7. Do not infer a hard “reference lock” from wording such as “preserve exactly”. Such wording is useful conditioning, not a cryptographic guarantee.
8. For critical references in Spaces, prefer direct `Reference` input plus textual role assignment. Treat mention-only propagation as experiment-required until exact serialization is established.

---

## 9. High-value unknowns for exact-stack experiments

### EXPERIMENT-REQUIRED
- Direct Reference connection vs Text-node `@mention` only: are outputs and model-visible inputs equivalent?
- Does connection order determine stable reference indexing/ordinal semantics?
- Does Spaces resize/compress references differently depending on source resolution?
- Is there any hidden/reference-strength normalization as reference count grows?
- Does one reference dilute attention to another at fixed task complexity?
- Does explicit role assignment measurably improve garment/identity separation over unlabeled references?
- Does a compact authority contract outperform a full visual restatement when references already carry the visual truth?

These questions should be answered by controlled exact-stack tests, not by extrapolation from the Gemini API.
