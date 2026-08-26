# Nano Banana Pro product reference presentation — authoritative evidence map

**Date:** 2026-08-26  
**Status:** scoped fresh research during P2; not a promoted rule set  
**Exact production surface:** Magnific Spaces  
**Model:** Nano Banana Pro / Gemini 3 Pro Image  
**Representative product:** trousers/pants; exact SKU details intentionally not described here

## Research question

For product-first apparel generation, what is the most evidence-supported way to present a specific garment to Nano Banana Pro so the model can preserve SKU identity, construction, proportions/cut, fit, material character and small product-defining details across different shots, poses and camera angles?

Specific alternatives considered:
- separate reference images;
- front/back/side/three-quarter views;
- detail crops;
- on-body fit views;
- material/texture close-ups;
- one composite/contact sheet containing multiple views/details;
- visual labels burned into a composite image;
- prompt-side image labels/role definitions.

No specific trouser feature is asserted in this record.

---

## 1. Official model-level evidence

### EF-PR-001 — Nano Banana Pro accepts multiple independent image inputs

**Type:** EXTERNAL_FACT  
**Authority:** Google AI for Developers / Google Cloud  
**Verified:** 2026-08-26  
**Sources:**
- https://ai.google.dev/gemini-api/docs/image-generation
- https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/gemini/3-pro-image

Gemini 3 Pro Image / Nano Banana Pro supports multiple image inputs in one prompt. Current Google documentation states a maximum of 14 images per prompt at the model surface. The current image-generation guide also distinguishes object and character high-fidelity categories; the same page contains an internal inconsistency between a table saying up to 6 high-fidelity object images and a limitations statement saying 5 high-fidelity images.

**Boundary:** this is Google model/API capability, not the current Magnific Spaces `Reference Images` cap.

### EF-PR-002 — Google explicitly demonstrates garment + person composition using separate images

**Type:** EXTERNAL_FACT  
**Authority:** Google AI for Developers  
**Source:** https://ai.google.dev/gemini-api/docs/image-generation  
**Verified:** 2026-08-26

Google's advanced-composition example supplies a garment as one image and a woman/model as another, then instructs the model to take the garment from the first image and put it on the person from the second.

**Supported conclusion:** separate product and person truth inputs are a documented Nano Banana Pro workflow pattern.

**Not supported:** that two images are sufficient for every apparel SKU or that their physical order in Magnific Spaces has the same semantics as Google API ordering.

### EF-PR-003 — Critical details should be explicitly described when fidelity matters

**Type:** EXTERNAL_FACT / official prompting guidance  
**Authority:** Google AI for Developers  
**Source:** https://ai.google.dev/gemini-api/docs/image-generation  
**Verified:** 2026-08-26

Google's `High-fidelity detail preservation` guidance says that when critical details such as a face or logo must survive an edit, those details should be described in detail together with the edit request. The supplied template also explicitly states that protected features should remain completely unchanged.

**Implication for experiments:** a product-preservation contract that names verified critical SKU invariants has official model-level support as a prompting candidate.

**Boundary:** this does not prove that a long exhaustive inventory is better than a compact contract in the current Magnific Spaces workflow.

### EF-PR-004 — Google recommends explicitly defining each uploaded reference's role

**Type:** EXTERNAL_FACT / official Nano Banana Pro prompting guidance  
**Authority:** Google / Google DeepMind product guidance  
**Source:** https://blog.google/products-and-platforms/products/gemini/prompting-tips-nano-banana-pro/  
**Published:** 2025-11-20  
**Verified:** 2026-08-26

Google recommends clearly defining the role of each uploaded image and gives the example pattern: one image controls pose, another art style, another the background environment.

**Supported principle:** multi-reference conditioning should be role-explicit rather than semantically ambiguous.

### EF-PR-005 — For multiple images, Google recommends indexing images in text

**Type:** EXTERNAL_FACT / multimodal prompting guidance  
**Authority:** Google Cloud  
**Source:** https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/capabilities/image-understanding  
**Verified:** 2026-08-26

Google states that when multiple images are supplied and the user/model needs to refer to them later, it can help to give each image an index before the image, such as `Image 1`, `Image 2`, `Image 3`, and then refer to those indices in the prompt.

The same guidance recommends high-resolution, correctly oriented, non-blurry images.

**Implication:** prompt-side role/index labels for separate images have direct official support. There is no equivalent official recommendation found for burning role labels into the pixels of a contact sheet.

### EF-PR-006 — Higher image processing resolution improves small-detail understanding

**Type:** EXTERNAL_FACT  
**Authority:** Google AI for Developers  
**Sources:**
- https://ai.google.dev/gemini-api/docs/media-resolution
- https://ai.google.dev/gemini-api/docs/image-understanding
**Verified:** 2026-08-26

Google states that higher media resolution improves the model's ability to identify small or intricate details. For Gemini 3, per-content-item media-resolution control exists in Google API surfaces.

**Boundary:** Magnific Spaces does not currently document exposing this input-media-resolution control for Nano Banana Pro, so it cannot be treated as an available Spaces setting.

### EF-PR-007 — In Google model specs, each Nano Banana Pro input image is an individual image unit

**Type:** EXTERNAL_FACT  
**Authority:** Google Cloud model documentation  
**Source:** https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/gemini/3-pro-image  
**Verified:** 2026-08-26

Current model specifications state that Gemini 3 Pro Image consumes 560 input image tokens per input image.

**INFERENCE:** a contact sheet containing several garment views/detail crops remains one image input at this model surface; its panels do not become separate image input objects merely because they are visually separated inside the raster. Consequently, several small panels must share one image representation. This creates a plausible salience/detail-resolution risk compared with supplying the same critical views as separate image inputs.

This is an inference, not proof that every contact sheet performs worse.

---

## 2. Exact Magnific Spaces evidence

### EF-PR-008 — Physical `Reference` is the documented Spaces visual-input mechanism

**Type:** EXTERNAL_FACT  
**Authority:** official Magnific Spaces docs  
**Sources:**
- https://www.magnific.com/ai/docs/image-nodes
- https://www.magnific.com/ai/docs/image-models-and-modes
**Verified:** 2026-08-26

The Spaces Image Generator accepts multiple image connections through `Reference`. The model feature tag shows the maximum number supported by the selected model.

Magnific explicitly says that references act as visual guides, not strict templates, and recommends combining references with a clear prompt.

**Boundary:** exact current Nano Banana Pro Spaces cap remains account-UI UNKNOWN until captured from the user's model tooltip.

### EF-PR-009 — Magnific vendor guidance recommends no more than 3 references for best results on its standalone Generator

**Type:** EXTERNAL_FACT / vendor recommendation  
**Authority:** official Magnific blog  
**Source:** https://www.magnific.com/blog/nano-banana-pro-use-cases/  
**Published:** 2025-12-17; updated 2026-04-22  
**Verified:** 2026-08-26

Magnific's Nano Banana Pro use-case article says: use no more than 3 image references for best results.

**Boundary:** this is a recommendation on the Magnific AI Image Generator article, not a hard technical cap and not evidence of the empirical optimum for the user's product-first Spaces task.

### EF-PR-010 — Adjacent Magnific API supports text associated with an individual reference image

**Type:** EXTERNAL_FACT / adjacent-surface evidence  
**Authority:** Magnific API documentation  
**Source:** https://docs.magnific.com/api-reference/text-to-image/post-nano-banana-pro  
**Verified:** 2026-08-26

The Nano Banana Pro API schema exposes each `reference_images` object with an image plus an optional associated `text` field.

**Boundary:** this is not the Magnific Spaces contract. It only shows that role-specific text attached to individual references exists on an adjacent Magnific surface; it must not be assumed to describe Spaces serialization.

---

## 3. Product-truth acquisition evidence outside Nano Banana Pro

### EF-PR-011 — Product-image standards treat multiple views as separate truth-bearing views

**Type:** EXTERNAL_FACT / domain evidence, not model behavior  
**Authority:** GS1 Product Image Specification Standard  
**Source:** https://www.gs1.org/standards/gs1-product-image-specification-standard/current-standard  
**Verified:** 2026-08-26

GS1 separately identifies product front, left, back, right, top and bottom views and states that additional side/back views should be provided when they contain information relevant to users.

**Supported use in Banan:** alternate views are a defensible way to acquire non-redundant product truth.

**Not supported:** that every garment requires all these views as Nano Banana Pro inputs.

---

## 4. Evidence-based answer: separate images vs composite/contact sheet

### Current strongest candidate

**HYPOTHESIS / architecture-to-test:** for fidelity-critical apparel, prefer **separate high-quality reference images for distinct truth roles** over a dense composite sheet when the current Spaces reference cap permits it.

Reasons:
1. Nano Banana Pro natively accepts multiple independent images.
2. Google explicitly demonstrates separate garment/person image composition.
3. Google recommends assigning an explicit semantic role to each uploaded image.
4. Google recommends indexing separate images in multimodal prompts.
5. high-resolution/clear images are recommended for small detail recognition.
6. a contact sheet is still one raster/image input and therefore does not create independent model image slots for its panels.

This is a strong experiment candidate, **not yet an OPERATIONAL_RULE for Magnific Spaces**.

### Contact sheet / composite board

**UNKNOWN:** no current official Google or Magnific source found that recommends a multi-panel garment contact sheet as the preferred way to preserve SKU detail in Nano Banana Pro.

Potential advantages:
- economizes reference slots when the exact Spaces cap is restrictive;
- can keep several product truths visually grouped as one logical artifact.

Potential risks:
- each panel occupies less effective image area;
- small construction/material details may lose salience;
- several semantic roles coexist inside one image without native per-panel input identity;
- visual labels become image content rather than prompt metadata;
- the model may fuse or misassociate panel information.

Therefore contact sheets should be treated as a **cap-pressure fallback candidate**, not the default authority representation, until A/B tested.

### Labels and annotations

**Supported:** prompt-side labels/role definitions for separate references (`Image A`, `Image B`, etc.) are officially recommended by Google multimodal/Nano Banana guidance.

**UNKNOWN:** whether visible captions burned into a product reference image improve generation fidelity.

**Risk:** a visually annotated board mixes garment truth pixels with instructional graphics/text and consumes part of the image area. No official source reviewed establishes that this is preferable.

**Experiment candidate:** if a contact sheet becomes necessary, compare the same board with no embedded labels vs minimal panel identifiers, keeping prompt semantics fixed.

---

## 5. Candidate garment reference roles

These are **truth roles**, not mandatory reference counts.

### R1 — Primary global product view
Purpose:
- overall SKU identity;
- silhouette/cut/proportions;
- major construction relationships;
- broad material appearance.

Preferred evidence form:
- clear, high-resolution, minimally occluded image;
- product occupies substantial image area.

### R2 — Opposite/rear or alternate structural view
Use only when it adds non-redundant construction truth not visible in R1.

Possible information:
- rear construction;
- side geometry;
- panel relationships;
- features hidden in the primary view.

### R3 — Side / three-quarter structural view
Use when needed to resolve thickness, side seam/panel geometry, profile cut, or another genuine ambiguity.

### R4 — Critical detail crop
Use for a verified SKU-defining feature that is too small or ambiguous in global views.

The crop should be large enough for the detail itself to occupy substantial image area.

### R5 — Material / texture close-up
Use only when global views do not reliably establish material character.

Important distinction: material truth should not be confused with pose-specific folds.

### R6 — On-body fit reference
Purpose:
- relation between garment and body;
- rise/waist/hip/leg behavior or analogous category-specific fit properties, only when visible in evidence;
- natural drape under a known pose.

Fit is relational and should not be inferred solely from an isolated product image when authoritative on-body evidence exists.

### R7 — Model identity reference
Separate from garment truth where possible.

### R8 — Location reference
Separate from garment truth where possible.

Because the current optimization target is product-first, garment truth must receive priority in reference allocation, but the exact split among garment/model/location images remains experiment-required.

---

## 6. Proposed reference presentation hierarchy for testing

Not a validated rule. Start with the smallest non-redundant truth set and add information only when it resolves a real ambiguity.

Candidate progression:

1. `PRODUCT_PRIMARY` — strongest global garment truth image.
2. `+ PRODUCT_ALT_STRUCTURAL` — rear/side/3Q only if it adds real construction information.
3. `+ PRODUCT_CRITICAL_DETAIL` — one verified small SKU feature where needed.
4. `+ PRODUCT_FIT` — authoritative on-body view if fit cannot be adequately inferred from the primary product image.
5. `+ PRODUCT_MATERIAL` — only if texture/material remains ambiguous.

At each addition, evaluate incremental SKU-fidelity gain and new cross-reference conflict.

Do **not** automatically include front + back + both sides + several details just because those views exist.

---

## 7. Prompt-role candidate

Official guidance supports a structure conceptually like:

- identify each image/reference;
- state its semantic authority;
- state which properties it controls;
- state what must remain unchanged;
- state what is allowed to change for the new shot.

Example abstract role contract only, not a final production prompt:

```text
PRODUCT_PRIMARY: authoritative for overall garment identity, cut/proportions and major construction.
PRODUCT_DETAIL_1: authoritative only for the verified local product feature shown clearly in this image.
PRODUCT_FIT: authoritative for the garment's fit relationship to the body.
MODEL_ID: authoritative for person identity.
LOCATION: authoritative for the physical environment.

Create the new shot while preserving the same product. Do not redesign, add, remove or relocate verified product-defining features. Pose-dependent folds and drape may change naturally.
```

Whether Magnific Spaces should express these roles through plain prompt text, resolved image mentions, connection order, or another mechanism remains controlled-experiment territory.

---

## 8. Recommended next controlled test

Create a dedicated matched experiment:

A. separate product references with prompt-side role definitions;
B. one composite/contact sheet containing the same visual information;
C. optional composite + minimal embedded panel labels.

Hold fixed:
- same underlying source pixels/content as far as feasible;
- same model/Spaces settings;
- same model identity/location refs;
- same target shot;
- same product invariants/QC;
- same number of outputs / seed handling.

Primary outcome:
- SKU identity and critical-detail preservation.

Secondary:
- construction/cut/material/fit;
- conflict rate;
- model/location/shot compliance;
- photographic realism.

Do not promote a presentation format from one attractive output.

---

## 9. Current bounded conclusion

The most authoritative current evidence favors **separate, clear, high-resolution references with explicit textual role assignment** as the default hypothesis for critical product truth. A dense annotated composite is not currently supported as the preferred Nano Banana Pro representation and should be treated as a constrained alternative when reference-slot pressure requires it.

The exact optimum reference count, exact garment-view pack, value of resolved image mentions, physical Reference order, and contact-sheet performance in Magnific Spaces remain UNKNOWN until controlled testing in the user's exact stack.
