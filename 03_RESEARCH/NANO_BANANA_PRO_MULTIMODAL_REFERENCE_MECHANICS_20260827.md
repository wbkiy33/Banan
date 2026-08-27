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
