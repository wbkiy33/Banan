# MAGNIFIC SPACES CORE INTEGRATION CONTRACT — Text / References / Image Generator

**Status:** current bounded technical surface contract; not a workflow-architecture or model-behavior rule  
**Verified:** 2026-08-27  
**Exact surface:** Magnific Spaces  
**Current project model:** Nano Banana Pro; exact account/model-specific feature tags still partly UNKNOWN

## Purpose
Define only the currently supported Magnific Spaces dataflow facts that Banan may safely rely on. This file must **not** own Banan's semantic architecture, MASTER topology, PRODUCT representation or current case truth.

Current Banan architecture is owned by:
- `runtime/PROJECT_CARD.md`;
- `06_PATTERNS/active/`;
- current decision lineage in `00_SYSTEM/DECISIONS/INDEX.md`.

---

## 1. Established Spaces mechanics

### C-001 — Text is a source node
**Type:** EXTERNAL_FACT  
**Source:** https://www.magnific.com/ai/docs/text-nodes  
**Verified:** 2026-08-27

Text holds static text and exposes a Text output that can feed compatible downstream nodes. A single Text node can contain one combined product specification; Spaces does not require category naming and product clarifications to be separate nodes.

### C-002 — dynamic `@mentions` exist
**Type:** EXTERNAL_FACT + bounded exact-surface evidence  
**Sources:**
- https://www.magnific.com/ai/docs/text-nodes
- https://www.magnific.com/ai/docs/image-nodes

Text and Image Generator Prompt support dynamic `@mentions` to reference other node outputs. Existing local binding observations remain evidence about UI behavior, not proof of model-side serialization.

### C-003 — Image Generator has distinct Prompt and Reference inputs
**Type:** EXTERNAL_FACT  
**Source:** https://www.magnific.com/ai/docs/image-nodes

Image Generator accepts:
- `Prompt` — Text;
- `Reference` — Image (multiple);
- `Output` — Image.

Therefore semantic/task text and visual references are distinct documented channels.

### C-004 — Reference limit is model-specific
**Type:** EXTERNAL_FACT  
**Source:** https://www.magnific.com/ai/docs/image-models-and-modes

The model selector/feature tags are the documented current place to see a selected model's maximum references and supported capabilities. Public Magnific standalone/API/Google API limits are not substitutes for the exact Spaces model state.

### C-005 — References are visual guidance, not strict locks
**Type:** EXTERNAL_FACT / vendor guidance  
**Source:** https://www.magnific.com/ai/docs/image-nodes

Magnific describes reference images as visual guides/anchors used with a clear prompt. The docs do not promise deterministic role locking or exact pixel preservation.

### C-006 — generic Image Generator controls are model-dependent
**Type:** EXTERNAL_FACT  
**Source:** https://www.magnific.com/ai/docs/image-nodes  
**Verified:** 2026-08-27

Generic Spaces documentation lists controls including Seed, Smart Prompt, Negative Prompt, Guidance Scale and others as **depending on the selected model**.

Therefore:
- generic Spaces supports a Seed concept for models that expose it;
- exact Seed availability for Nano Banana Pro in the user's current Spaces inspector is `UNKNOWN` until observed;
- do not state globally that Nano Banana Pro in Spaces has no seed based only on Google API documentation.

### C-007 — visible node names are not unique identifiers
**Type:** USER_OBSERVATION / EXPERIMENT_RESULT boundary

Existing Banan tests found that duplicated Text nodes receive an automatic suffix and can later be manually renamed to duplicate visible names. Existing mentions remained bound to the original after duplication.

Bounded conclusion: visible names are human/workflow labels and must not be treated as unique model identifiers.

---

## 2. Current safe Banan use of these mechanics

### Visual truth
If an image must guide generation visually, connect it through Image Generator `Reference`. This is the documented visual-guidance channel.

### Text truth / task text
Use Text/Prompt for:
- task intent;
- semantic specifications such as `PRODUCT_SPEC`;
- authority/conflict disambiguation when actually needed;
- success/output criteria.

### Same-authority consolidation
Spaces has no technical requirement to create several Text nodes for facts that belong to the same semantic authority and lifecycle.

Under `DEC-20260827-014`, one PRODUCT text source is currently preferred:
- `PRODUCT_SPEC`.

Permanent `PRODUCT_TARGET + PRODUCT_CLARIFICATIONS` splitting has no current platform justification.

### Multiple same-PRODUCT images
Several Reference images may all contribute to one PRODUCT authority. Do not require a textual role label for every image merely because there are multiple inputs.

Use explicit per-image role/precedence text when:
- images represent different semantic authorities;
- sources materially conflict;
- a local detail source must override ambiguous broader evidence;
- or exact-stack evidence demonstrates a real benefit.

This is Banan architecture policy, not a Magnific product guarantee.

---

## 3. Important UNKNOWNs
Current official documentation does not establish:
- exact ordering/serialization of several physical Reference connections to Nano Banana Pro;
- whether image-node `@mention` inside Text is equivalent to a physical Reference input;
- whether using both mechanisms duplicates/overweights one source;
- exact current Nano Banana Pro Spaces reference maximum in the user's account;
- exact current Nano Banana Pro Seed/Smart Prompt/Negative Prompt/etc. availability in that inspector;
- hidden resize/recompression/reference normalization;
- model-internal role weighting.

These are characterization/test questions, not universal blockers. Run production when they are not material to the current question.

---

## 4. Superseded topology warning
Older versions of this file described a “current accepted MASTER + generator-local shot topology” tied to `DEC-20260826-003` and aliases such as `BASE / MODEL_ID / LOCATION`.

That architecture is **superseded**. Do not reconstruct it from Git history as current.

Current semantic/runtime architecture is governed by:
- `DEC-20260827-011`;
- `DEC-20260827-012`;
- `DEC-20260827-013`;
- `DEC-20260827-014`;
- `06_PATTERNS/active/`.

## 5. Current operational summary

```text
Text/Prompt = semantic/task channel
Reference = visual evidence channel
```

Then Banan applies semantic authorities and minimum-sufficient physical realization above that surface.

For current PRODUCT preparation:

`ALL RELEVANT PRODUCT REFERENCES + PRODUCT_SPEC -> PRODUCT_BUILD -> generated artifact`

No physical node/reference count, language or per-image role map is implied by Spaces mechanics alone.
