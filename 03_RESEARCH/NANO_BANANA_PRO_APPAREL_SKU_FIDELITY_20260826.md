# Nano Banana Pro apparel SKU fidelity — evidence map

**Original date:** 2026-08-26  
**Updated:** 2026-08-27  
**Status:** current scoped research during P2; not a promoted rule set  
**Exact production surface:** Magnific Spaces  
**Model:** Nano Banana Pro

## Purpose
Establish what current evidence supports about preserving an exact apparel SKU while separating:
- product truth acquisition;
- visual information coverage;
- text-side semantic specification;
- Magnific Spaces mechanics;
- model-level capabilities;
- experiment-required questions.

Current mutable SKU truth is **not owned here**. For the active trousers case use only:
- `cases/FASHION_CASE_001/CASE.md`.

Current physical/text representation policy:
- `DEC-20260827-014`;
- `03_RESEARCH/PRODUCT_MINIMUM_REPRESENTATION_AND_SPEC_INTERFACE_20260827.md`.

---

## 1. High-authority external facts

### EF-APP-001 — Spaces has physical Image References
**Type:** EXTERNAL_FACT  
**Sources:**
- https://www.magnific.com/ai/docs/image-nodes
- https://www.magnific.com/ai/docs/image-models-and-modes

Image Generator has a dedicated multi-image `Reference` input; maximum references/capabilities depend on the selected model.

**Boundary:** this is the documented visual-guidance path, not deterministic role locking.

### EF-APP-002 — Nano Banana Pro supports multi-image professional asset production
**Type:** EXTERNAL_FACT  
**Sources:**
- https://ai.google.dev/gemini-api/docs/image-generation
- https://ai.google.dev/gemini-api/docs/models/gemini-3-pro-image

Gemini 3 Pro Image / Nano Banana Pro supports text+image inputs and professional/high-fidelity product generation. Current model-level documentation supports multiple object images for high-fidelity inclusion within a larger multi-image request budget.

**Boundary:** Google model-level counts do not establish Magnific Spaces cap/order/optimum.

### EF-APP-003 — product/person composition is supported
Google demonstrates fashion/product composition from separate garment and person images.

**Supports:** different semantic authorities can be supplied as separate visual evidence.

**Does not prove:** every same-PRODUCT image requires its own textual role or that isolated garments are always superior.

### EF-APP-004 — critical details can be described explicitly
Google guidance recommends detailed description/preservation of critical features when more control is needed, while current DeepMind guidance also states that short prompts can work and details may be added iteratively.

Sources:
- https://ai.google.dev/gemini-api/docs/image-generation
- https://deepmind.google/models/gemini-image/prompt-guide/

**Supports:** targeted text can complement images.

**Does not prove:** longer invariant lists are always superior.

### EF-APP-005 — cross-surface reference numbers differ
Public Google/Magnific/API/Spaces claims have different scopes. The exact current Nano Banana Pro Spaces Reference maximum must come from the current selected model's feature tag/inspector.

No fixed reference count is promoted.

### EF-APP-006 — prompt language is not English-locked
Google DeepMind documents multilingual/localized prompting; no reviewed source establishes English as required or generally superior.

**Exact-stack Russian-vs-English performance:** `UNKNOWN` unless separately tested.

---

## 2. Garment truth coverage evidence

### Industry / adjacent evidence
Current product-imaging standards/practice support alternate views, worn-state imagery and close-ups as ways to expose otherwise hidden product information.

Peer-reviewed adjacent garment reconstruction/try-on/draping research supports several conceptual distinctions:
- multiple views can carry complementary construction/topology information;
- garment identity/detail fidelity is separable from overall realism;
- fit/drape/folds depend on body/pose/contact and should not all be frozen as immutable SKU geometry.

Relevant sources already registered in `03_RESEARCH/SOURCE_REGISTRY.md`:
- GS1 Product Image Specification;
- ReWeaver (CVPR 2026);
- characteristic-preserving virtual try-on literature;
- DeepDraper.

**Boundary:** none of these establish a fixed Nano Banana Pro reference format/count.

---

## 3. Product truth ontology for QC/reasoning
These are semantic information categories, not mandatory physical nodes.

### Garment identity
Holistic same-SKU determination.

### Construction
Stable components/topology/relationships supported by evidence.

### Proportions / cut
Relative geometry such as length/width/taper/rise relationships while accounting for perspective/pose.

### Fit / worn envelope
Relationship of garment to wearer/body: placement, ease/tension, characteristic space/volume. Fit can vary locally with pose without becoming a different cut/size.

### Material character
Texture/surface/stiffness/weight impression/sheen/pattern/color behavior insofar as evidence supports it.

### Pose-dependent drape / folds
Derived, not exact-copy invariants. Regenerate physically plausibly under new pose/view.

### SKU-defining discrete details
Presence/absence/placement/geometry of features established by current product truth.

## Critical physical-representation boundary
Under `DEC-20260827-014`, these categories are **coverage dimensions**.

Do not automatically instantiate:
- `CONSTRUCTION` node;
- `WEAR` node;
- `MATERIAL` node;
- `DETAIL` node.

Start with the smallest physical representation that carries the necessary coverage; split only when information scale/QC/evidence justifies it.

---

## 4. Candidate visual information sources
Potential sources may include:
- broad on-body product views;
- isolated garment views;
- alternate product angles that expose otherwise unseen truth;
- local detail crops;
- material close-ups;
- neutral on-body fit views.

These are **source information roles**, not required reference slots.

Current simplest exact-stack candidate for PRODUCT preparation uses all relevant same-PRODUCT images jointly, without per-image labels unless ambiguity/conflict requires them.

First qualitative evidence:
- `02_EMPIRICAL/OBS-20260827-015_UNLABELED_PRODUCT_FUSION_FIRST_RUN.md`.

---

## 5. PRODUCT text interface
Current text-side candidate:

`PRODUCT_SPEC`

It may contain:
- product category/name;
- discrete verified SKU facts;
- absences;
- ambiguity resolution;
- targeted correction of observed redesign failures.

It should not become a full verbal serialization of visual evidence.

Permanent `PRODUCT_TARGET + PRODUCT_CLARIFICATIONS` splitting is rejected as default because both have the same semantic owner/lifecycle/consumer.

Current test:
- `04_EXPERIMENTS/EXP-20260827-010_PRODUCT_SPEC_COMPLEMENT_TEST.md`.

---

## 6. Reference count
**Status:** UNKNOWN / experiment-required.

Known:
- Spaces technical maximum is selected-model-specific;
- Google model-level context can accept multiple object/character images;
- different Magnific surfaces expose different caps/guidance.

Unknown:
- exact current account cap;
- task-specific optimum;
- whether conflicts are driven by raw count, contradictory content, redundancy, role ambiguity, visual quality or preprocessing.

Research stance: optimize **marginal authoritative information per added source**, not count.

---

## 7. Reference order / image mentions

### Established
- physical Image Generator Reference is the documented visual-guidance path;
- resolved node mentions exist in Text/Prompt.

### UNKNOWN
- physical Reference ordering as model-visible indexing;
- mention-only equivalence to physical Reference;
- duplication/overweighting when both are used.

These are targeted experiments, not prerequisites for every production step.

---

## 8. Prompt constructions

### Compact vs explicit
No reviewed source establishes one globally superior verbosity level.

### Explicit critical invariants
Evidence-backed as a candidate when an important detail is not reliably preserved.

### Anti-redesign wording
Use targeted correction for measured failures rather than generic negative-list inflation.

### Same-authority per-image role map
Not mandatory. Current first PRODUCT run provides a counterexample to treating role maps as a prerequisite: collective unlabeled inputs produced a broadly promising result.

### Prompt language
No English-by-default rule. Keep language fixed when it is not the experimental variable.

---

## 9. Strongest current synthesis

### I-APP-001 — Truth before representation
Establish current PRODUCT truth and required information coverage before deciding physical nodes/views/references.

### I-APP-002 — Minimum sufficient physical realization
Use the fewest physical controls that carry required truth. Add another only for nonredundant information/control gain.

### I-APP-003 — One text spec per same-authority lifecycle
For current PRODUCT preparation, consolidate textual product identity/corrections into one `PRODUCT_SPEC` unless a real functional split appears.

### I-APP-004 — Stable identity vs derived drape
Construction/cut/material/SKU details persist; exact folds/shadows/perspective should respond to current pose/camera/light.

---

## 10. Current experiment path
Highest-value immediate sequence:
1. `EXP-20260827-010_PRODUCT_SPEC_COMPLEMENT_TEST.md` — minimal vs enriched one `PRODUCT_SPEC` with same visuals/build task;
2. evaluate whether one resulting visual PRODUCT artifact is sufficient downstream;
3. only then test complementary visual coverage if a real information/QC gap remains;
4. later isolate reference count/order/mention mechanics when material.

Older `EXP-20260826-004/006/007` plans remain useful methodological provenance but must be recompiled against current SCHEME-002/PRODUCT_SPEC rather than old MASTER topology.

## 11. Exact-surface characterization — important, not universal blocker
Useful current-account capture still includes:
- exact Reference Images maximum;
- resolutions;
- Seed availability for Nano Banana Pro;
- Smart Prompt / Negative Prompt / Image Prompt Strength / Guidance Scale if exposed;
- generation-count controls.

Generic Magnific documentation lists Seed and other controls as model-dependent. Until the exact selected-model inspector is observed, mark each Nano Banana Pro control `UNKNOWN`.

Do not stop evidence-bearing PRODUCT production merely because an unrelated setting remains unknown.
