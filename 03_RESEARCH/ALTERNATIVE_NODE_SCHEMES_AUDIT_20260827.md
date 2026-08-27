# Alternative node-schemes document audit — 2026-08-27

**Status:** research audit; not an `OPERATIONAL_RULE`
**Scope:** uploaded document `Нод-схемы нейрофотосессии.mhtml` vs current official Magnific / Google sources and adjacent apparel evidence.

## Bottom line
The document is useful as an engineering memo and source index, but it is **not reliable as a fact sheet without reclassification**. It mixes exact-surface facts, underlying-model facts, vendor recommendations, industry practice, inference and unvalidated heuristics. Several items labelled `✓ fact` or presented as strong rules are broader than their sources support.

Use it as **candidate/provenance**, not as current truth. Current Banan canonical owners and exact-stack evidence retain precedence.

## Confirmed / well-supported

### Magnific Spaces
Official Magnific docs support:
- Spaces as a typed node canvas;
- one connection per ordinary input, while Image Generator `Reference` accepts multiple images;
- `List` for batch processing;
- `Group` as a container with dynamic output ports based on children;
- Image Generator supports prompt + reference images; model-specific reference limit varies by model.

Important boundary: Group docs do **not** establish semantic fusion of all child references into one combined reference. Banan's current caution remains correct.

Sources:
- https://www.magnific.com/ai/docs/getting-started-with-spaces
- https://www.magnific.com/ai/docs/image-nodes
- https://www.magnific.com/ai/docs/utility-nodes
- https://www.magnific.com/blog/ai-workflow-automation-with-list-node-in-spaces/

### Nano Banana Pro / Gemini 3 Pro Image
Official Google sources support:
- Nano Banana Pro = Gemini 3 Pro Image;
- 1K / 2K / 4K output;
- supported common aspect ratios including 1:1, 3:2, 2:3, 3:4, 4:3, 4:5, 5:4, 9:16, 16:9, 21:9;
- multi-image composition and reference-conditioned generation;
- up to 14 total input reference images for Gemini 3 image workflows, with category guidance for Gemini 3 Pro Image of up to 6 object images, 5 character images and 3 style references;
- official examples explicitly assign relationships between multiple references (e.g. product + model) and ask to preserve critical details;
- Google DeepMind recommends clear reference images and distinct names/roles for subjects/objects when consistency matters.

Sources:
- https://ai.google.dev/gemini-api/docs/image-generation
- https://ai.google.dev/gemini-api/docs/models/gemini-3-pro-image
- https://deepmind.google/models/gemini-image/pro/
- https://deepmind.google/models/gemini-image/prompt-guide/
- https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana

## Exact-surface correction: 14 references
The alternative document presents `up to 14` too broadly as a platform fact for the workflow.

Current evidence:
- Google Gemini API/model family documents up to 14 total references.
- Magnific public product copy also advertises combining up to 14 references for Nano Banana Pro.
- Magnific standalone API currently exposes **maximum 3** reference images.
- Magnific Spaces docs say the `Reference` maximum varies by selected model and do not publish a stable exact Nano Banana Pro Spaces number.

Therefore for **Magnific Spaces exact surface**, the numeric maximum remains `UNKNOWN` until captured from the current model tooltip/UI. Do not transfer Google API or Magnific standalone API limits automatically.

Sources:
- https://www.magnific.com/ai/docs/image-nodes
- https://www.magnific.com/ai
- https://docs.magnific.com/api-reference/text-to-image/post-nano-banana-pro

## Claims that are plausible but not established facts

### `2–6 references are recommended; quality degrades above 6–7`
Not established by official Google/Magnific documentation as a general curve.
- Magnific vendor guidance for its standalone Image Generator says **no more than 3 image references for best results** in one use-case article.
- Google documentation states high-fidelity/category capacities, but does not publish a universal degradation threshold at 6–7.

Classification: **vendor recommendation / secondary heuristic**, not fact.

### `First 2–3 reference slots have maximum fidelity`
No official Google or Magnific source found documenting positional weighting of input images.

Classification: **HYPOTHESIS / UNKNOWN**.

### `Each image must have exactly one role; otherwise the model averages features`
Official Google guidance supports explicit relationship/role instructions and distinct subject names. It does **not** establish the causal rule that every image must have exactly one role or that failure to do so necessarily causes averaging.

Classification: role disambiguation = supported practice; one-role-only + averaging mechanism = **unsupported inference**.

### `Synonym variation is the main cause of identity drift`
No authoritative source found establishing this causal ranking. Stable wording may be a useful control variable in experiments, but `main cause` is unsupported.

Classification: **HYPOTHESIS**.

### `4-element lock` as standard series method
Fixing persistent photographic variables while changing intended shot state is sound workflow design and aligns with Banan's stable-truth / shot-state separation. The exact four-element formula is not an official Nano Banana Pro rule and is not validated as optimal in Banan.

Classification: **engineering candidate**.

### `No seed => bitwise repetition impossible in principle`
No documented user-facing seed control was found for Gemini 3 Pro Image generation. Thus the user cannot request deterministic reproduction through a documented seed parameter on this model/surface.

However, absence of a public seed control does not prove a metaphysical/internal impossibility of identical outputs. The document's wording `impossible in principle` is stronger than the evidence.

Classification: documented reproducibility control unavailable; stronger causal claim = **overstatement**.

## PRODUCT / apparel module audit

### Strong part
The document correctly rejects a universal fixed artifact count for clothing and treats apparel coverage as item-dependent. This is consistent with Banan's current minimum-sufficient physical-representation doctrine.

It is also reasonable to distinguish:
- whole-garment geometry/silhouette coverage;
- optional side/volumetric coverage when front/back is insufficient;
- close-up evidence for details/material when those details are not legible at whole-item scale;
- validation before freezing the package.

Industry product-imaging standards/practice support multiple facings/states and detail imagery as useful product-truth capture. Current GS1 Product Image Standard includes front/left/back/right facings and a `worn` state; this supports multi-view and worn-state evidence as product-information channels, not as a Nano Banana-specific optimum.

Source:
- https://ref.gs1.org/standards/product-image-specification/

### Overstated part: `front + back are mandatory for every garment`
Professional/industry photography commonly uses front/back and adds side/detail views as needed, but this does not prove that Nano Banana Pro requires front+back for every SKU or that those views are minimum-sufficient.

Classification: **capture convention / candidate**, not model rule.

### Overstated part: macro is physically required for fabric truth
Adjacent research demonstrates that close-up imagery can recover woven microstructure when yarns are distinctly visible. But it does **not** prove that Nano Banana Pro requires a separate macro reference for every material.

Moreover FabricDiffusion demonstrates recovery of useful garment texture/material information from a single in-the-wild clothing image, so the absolute statement that general views `physically do not contain` usable fabric information is too strong. Resolution, scale, pattern frequency and target fidelity matter.

Sources:
- Wu et al., *Automatic Reconstruction of Woven Cloth from a Single Close-up Image*, Computer Graphics Forum 2025, https://onlinelibrary.wiley.com/doi/10.1111/cgf.70243
- Zhang et al., *FabricDiffusion: High-Fidelity Texture Transfer for 3D Garments Generation from In-The-Wild Clothing Images*, SIGGRAPH Asia 2024, DOI 10.1145/3680528.3687637

Classification: close-up may be necessary for microstructure below the whole-garment image's effective spatial resolution; separate macro slot is **conditional**, not universal.

### Reference-budget formula `1–2 base slots + 0–3 macro slots`
No Google/Magnific evidence supports this exact formula. It is a reasonable engineering proposal but must be tested against SKU fidelity and total downstream reference budget.

Classification: **HYPOTHESIS / experiment candidate**.

## Claims that conflict with Banan's current evidence discipline
The following should not overwrite current project state:
- fixed two-artifact CHARACTER contract with a mandated 0°/90°/180° body triptych;
- large trait-lock MASTER as the default downstream runtime prompt;
- fixed front/back garment base as a universal PRODUCT requirement;
- presumed slot-order weighting;
- presumed universal quality degradation above 6–7 references;
- using Change Camera-generated unseen views as factual SKU truth without QC/source evidence.

Banan's accepted CHARACTER interface and current PRODUCT-open state remain owned by `cases/FASHION_CASE_001/CASE.md` and active contracts.

## Implication for current PRODUCT work
The alternative document adds one useful refinement to the PRODUCT question but does not overturn the current direction:

1. Treat **coverage** as the primitive, not artifact count or canonical view names.
2. Whole-garment construction/silhouette evidence and detail/material evidence may require different spatial scales.
3. Add a separate detail/material artifact **only when required information is not legible in the base construction evidence or fails downstream QC**.
4. Worn-state evidence is a legitimate product-information channel for fit/drape, but must be separated semantically from person/pose/camera packaging.
5. Do not fix front/back/profile/triptych until the representative SKU shows that those views are the minimum coverage needed.

This leaves the current leading PRODUCT candidate as a hypothesis rather than a rule: complementary construction + worn/fit evidence + minimal semantic binding, with detail channels added only on demonstrated information need.
