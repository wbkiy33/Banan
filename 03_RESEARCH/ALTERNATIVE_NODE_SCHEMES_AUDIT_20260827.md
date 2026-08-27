# Alternative node-schemes document audit — 2026-08-27

**Status:** research audit; not an `OPERATIONAL_RULE`  
**Scope:** uploaded document `Нод-схемы нейрофотосессии.mhtml` vs current official Magnific / Google sources and adjacent apparel evidence  
**Updated after PRODUCT architecture clarification:** 2026-08-27

## Bottom line
The alternative document is useful as an engineering memo/source index, but **not reliable as a fact sheet without reclassification**. It mixes exact-surface facts, underlying-model facts, vendor recommendations, industry practice, inference and unvalidated heuristics.

Use it as candidate/provenance, not current truth. Current canonical owners and exact-stack evidence retain precedence.

---

## Confirmed / well-supported

### Magnific Spaces
Official Magnific docs support:
- typed node/dataflow model;
- Text as a source node;
- Image Generator Prompt + multiple Image References;
- model-specific Reference limits/capabilities;
- generic model-dependent inspector controls such as Seed/Smart Prompt/etc.;
- references as visual guidance rather than strict deterministic templates.

Sources:
- https://www.magnific.com/ai/docs/text-nodes
- https://www.magnific.com/ai/docs/image-nodes
- https://www.magnific.com/ai/docs/nodes-and-connections
- https://www.magnific.com/ai/docs/image-models-and-modes

Group/List existence does not prove semantic fusion of grouped child references.

### Nano Banana Pro / Gemini 3 Pro Image
Official Google sources support:
- Nano Banana Pro = Gemini 3 Pro Image;
- image + text conditioned generation/editing;
- high-resolution professional asset production;
- multi-image composition;
- current model-level total/reference category capacities;
- explicit subject/reference identification when useful for consistency/composition;
- detailed critical-feature descriptions when more control is needed;
- short prompts can still work and detail can be added iteratively.

Sources:
- https://ai.google.dev/gemini-api/docs/image-generation
- https://ai.google.dev/gemini-api/docs/models/gemini-3-pro-image
- https://deepmind.google/models/gemini-image/prompt-guide/

---

## Exact-surface correction: reference count
The document presents model/public-surface reference numbers too broadly.

Current evidence:
- Google model-level documentation supports up to 14 total reference images, with Gemini 3 Pro Image listing up to 6 object images for high-fidelity inclusion and up to 5 character images;
- public Magnific material may advertise larger multi-reference capability;
- Magnific API and Spaces are separate surfaces;
- Spaces docs explicitly make the selected model's Reference maximum dynamic/model-specific.

Therefore exact Nano Banana Pro **Spaces** reference maximum remains dependent on the current model selector/feature tag in the user's account. No public cross-surface number becomes a Banan rule.

---

## Claims not established as facts

### `2–6 references are optimal; quality degrades above 6–7`
No reviewed official source establishes this universal curve.

Classification: `HYPOTHESIS / vendor-context heuristic`, not fact.

### `First 2–3 slots have maximum fidelity`
No official Google/Magnific source found documenting positional weighting.

Classification: `UNKNOWN / HYPOTHESIS`.

### `Every image must have exactly one role; otherwise features average`
Official guidance supports clear role/subject identification **when needed**. It does not establish a one-role-per-image law or an obligatory averaging mechanism.

Current Banan evidence additionally shows a broadly promising first run using many **unlabeled same-PRODUCT** images jointly.

Classification:
- role disambiguation for different authorities/conflicts = supported practice;
- one-role-only rule = unsupported;
- same-authority collective evidence = viable current candidate.

### `Synonym variation is the main cause of identity drift`
No authoritative causal ranking supports this.

Classification: `HYPOTHESIS`.

### `4-element lock` as official standard
Separating stable vs variable photographic controls is sound engineering and aligns with Banan SCHEME-002, but any specific four-element formula is not an official Nano Banana Pro rule.

Classification: engineering candidate.

### Seed / determinism claim
The old audit wording was too strong.

Current exact scope:
- Google Gemini API documentation reviewed for Nano Banana Pro does not establish a user-specified seed parameter for that API image-generation interface;
- **Magnific Spaces generic Image Generator documentation explicitly lists Seed as a model-dependent inspector control for supported models**;
- therefore exact Seed availability for Nano Banana Pro in the user's current Spaces inspector is `UNKNOWN` until observed.

Absence of a documented seed on one surface never proves “bitwise repetition is impossible in principle”.

Classification: surface/model-specific control question; stronger metaphysical claim rejected.

---

## Prompt language correction
No reviewed Google/Magnific source establishes English as required or generally superior for Nano Banana Pro.

Google DeepMind explicitly discusses multilingual/localized prompting.

Therefore:
- English-by-default is **not** a Banan quality rule;
- Russian-vs-English output quality in exact Magnific Spaces remains `UNKNOWN` unless matched testing is needed;
- operator/task clarity controls language by default.

---

## PRODUCT / apparel module audit

### Strong part
The document correctly rejects a universal fixed artifact count and recognizes that apparel truth may require different view/detail scales depending on the SKU.

Industry product-imaging practice supports alternate views, worn states and detail imagery as useful truth-coverage channels. This supports **coverage thinking**, not Nano Banana-specific mandatory view counts.

### Overstated: `front + back mandatory for every garment`
Not established for Nano Banana Pro or as minimum-sufficient for every SKU.

Classification: capture convention / candidate.

### Overstated: macro physically required for material truth
Close-up imagery may be necessary when required microstructure is below the effective resolution of broader product images. It is not universally necessary.

Classification: conditional information-resolution requirement.

### Exact reference-budget formulas
Formulas such as `1–2 base + 0–3 macro` are not supported by Google/Magnific as universal rules.

Classification: experiment candidate only.

---

## Current Banan PRODUCT implication after DEC-20260827-014
The strongest current conclusion is **simpler** than the earlier audit's `construction + worn/fit + binding` physical package proposal.

1. Start from the **information the PRODUCT authority must carry**.
2. Use all relevant same-PRODUCT visual evidence jointly when no role conflict must be explained.
3. Use one `PRODUCT_SPEC` for the text-side product identity + verified semantic facts that add real value.
4. Use one narrow `PRODUCT_BUILD` task for current artifact/output packaging.
5. Do **not** split into `CONSTRUCTION`, `WEAR`, `DETAIL`, `MATERIAL` physical nodes merely because these are useful conceptual categories.
6. Add a complementary visual artifact only when coverage/resolution/downstream QC demonstrates a real information gain.
7. Keep triptych/view/reference counts experimental until evidence supports them.

Current candidate:

`ALL RELEVANT PRODUCT VISUAL EVIDENCE + PRODUCT_SPEC -> ONE NARROW PRODUCT_BUILD TASK -> FIXED OUTPUT CONTRACT`

Current evidence/test:
- `02_EMPIRICAL/OBS-20260827-015_UNLABELED_PRODUCT_FUSION_FIRST_RUN.md`;
- `04_EXPERIMENTS/EXP-20260827-010_PRODUCT_SPEC_COMPLEMENT_TEST.md`.

## Claims that must not overwrite current state
- fixed CHARACTER formats different from accepted current interface;
- large MASTER as default runtime;
- fixed front/back PRODUCT base;
- mandatory per-image role mapping;
- presumed slot weighting;
- universal count-degradation curves;
- generated unseen views treated automatically as factual SKU truth;
- English-by-default prompt policy;
- surface-inappropriate seed claims.

Current owners remain `PROJECT_CARD.md`, `CASE.md`, active contracts and current decision lineage.
