# PRODUCT minimum representation + PRODUCT_SPEC interface — 2026-08-27

**Status:** evidence-backed synthesis / architecture basis; not an `OPERATIONAL_RULE`  
**Scope:** Magnific Spaces + Nano Banana Pro + apparel high-fidelity  
**Question:** how should Banan represent one PRODUCT semantic authority with the fewest physical/text controls that still maximize exact SKU fidelity and controllability?

## Executive conclusion
Banan should optimize **information sufficiency**, not node count, view count or prompt length.

For PRODUCT preparation, the current strongest interface candidate is:

`ALL RELEVANT PRODUCT VISUAL EVIDENCE + PRODUCT_SPEC -> ONE NARROW PRODUCT_BUILD TASK -> FIXED OUTPUT CONTRACT`

`PRODUCT_SPEC` is one text source for the PRODUCT authority. It may contain only a category/name in a minimal test, or category/name plus product-specific facts that materially complement/disambiguate the visual evidence. `PRODUCT_TARGET + PRODUCT_CLARIFICATIONS` is therefore not the default production architecture; that split is useful only when deliberately isolating an experimental variable or when the two texts acquire genuinely different lifecycle/authority behavior.

This does **not** preselect one final visual PRODUCT artifact, a triptych, a fixed number of views or a fixed number of references.

---

## 1. Official surface facts

### EF-PMS-001 — one Text node can carry one complete text source
**Authority:** official Magnific Spaces documentation  
**Source:** https://www.magnific.com/ai/docs/text-nodes  
**Verified:** 2026-08-27

A Spaces Text node is a source node with a Text output that can feed compatible downstream nodes. Nothing in the documented topology requires product category naming and product clarifications to occupy separate Text nodes.

**Boundary:** this is a surface/dataflow fact, not proof that one combined wording is always model-optimal.

### EF-PMS-002 — Prompt and visual Reference are separate channels
**Authority:** official Magnific Spaces documentation  
**Sources:**
- https://www.magnific.com/ai/docs/image-nodes
- https://www.magnific.com/ai/docs/nodes-and-connections
**Verified:** 2026-08-27

Image Generator accepts Text Prompt plus optional multiple Image References. Magnific describes references as visual guidance and recommends combining them with a clear prompt. The reference limit is model-dependent.

**Implication:** Banan can use images for high-bandwidth product evidence and text for semantic/task information without forcing a one-node-per-detail topology.

### EF-PMS-003 — detailed text can increase control, but short prompts also work
**Authority:** official Google DeepMind Gemini Image prompt guide  
**Source:** https://deepmind.google/models/gemini-image/prompt-guide/  
**Verified:** 2026-08-27

Google states that detailed prompts provide more control while even short prompts can produce high-quality results; it recommends adding detail iteratively as needed.

**Boundary:** this does not establish an optimal length for Magnific Spaces or apparel.

### EF-PMS-004 — multiple images can carry object/product evidence
**Authority:** official Google AI for Developers  
**Sources:**
- https://ai.google.dev/gemini-api/docs/image-generation
- https://ai.google.dev/gemini-api/docs/models/gemini-3-pro-image
**Verified:** 2026-08-27

Gemini 3 Pro Image / Nano Banana Pro supports text+image conditioned generation and multi-image composition; current model-level documentation lists up to six object images for high-fidelity inclusion within the broader request budget. Google also demonstrates separate product/person composition and recommends detailed preservation of critical features when needed.

**Boundary:** model-level limits/ordering do not establish the exact Magnific Spaces reference cap or an optimal apparel count.

### EF-PMS-005 — no English-only prompting requirement
**Authority:** official Google DeepMind Gemini Image prompt guide  
**Source:** https://deepmind.google/models/gemini-image/prompt-guide/  
**Verified:** 2026-08-27

The guide explicitly discusses writing/localizing across languages. No reviewed Google or Magnific source establishes English as a required or generally superior language for Nano Banana Pro prompting.

**Current classification:** prompt-language superiority for Russian vs English in the exact Magnific Spaces stack is `UNKNOWN`. Language must not become a hidden architecture constraint without matched evidence.

---

## 2. Current exact-stack evidence

### USER_OBSERVATION basis
The first current PRODUCT preparation run used many heterogeneous **unlabeled** product images jointly, a minimal product naming cue, and one result-first standardized triptych task. The user assessed the output as broadly good / usable enough to justify continuing this minimal approach before adding per-reference maps.

Durable record:
- `02_EMPIRICAL/OBS-20260827-015_UNLABELED_PRODUCT_FUSION_FIRST_RUN.md`

This does not prove that unlabeled references are universally sufficient, but it means Banan currently has no evidence-based reason to require per-image role serialization for this same-PRODUCT build task.

---

## 3. Semantic vs physical decomposition

### INFERENCE I-PMS-001 — split only on functional boundaries
A semantic authority should be physically split only when the split has a concrete function. Valid reasons include at least one of:
1. different semantic authority/conflict rule;
2. different information scale or medium that cannot be represented adequately together;
3. different lifecycle/reuse/update cadence;
4. independent optionality needed in actual production;
5. a platform/dataflow requirement;
6. measured quality/control benefit from the split.

If two candidate blocks have the same owner, same authority, same lifecycle and same downstream consumer, the default is to **merge them**.

### INFERENCE I-PMS-002 — PRODUCT_TARGET and PRODUCT_CLARIFICATIONS are one semantic object
Both answer the same question: **what exact PRODUCT is this?**

Unless a controlled experiment intentionally toggles them independently, they should be represented as one `PRODUCT_SPEC`.

### INFERENCE I-PMS-003 — PRODUCT_SPEC is not a verbal duplicate of the images
`PRODUCT_SPEC` should add semantic information that has high value relative to its text cost, especially:
- product category/name when useful for target selection;
- discrete facts that are visually ambiguous;
- absences/negative product facts that images encode weakly;
- exact distinctions that prevent a known redesign;
- conflict resolution where visual evidence genuinely disagrees;
- critical product facts not reliably legible at the current visual scale.

It should not automatically enumerate every visible fold, seam, color nuance or source-image role.

### INFERENCE I-PMS-004 — PRODUCT_BUILD owns the requested representation
The build task and output packaging belong to the execution layer, not `PRODUCT_SPEC`.

Examples of PRODUCT_BUILD concerns:
- make exactly three views for the current test;
- front / 3Q / side;
- white background;
- identical scale/framing;
- no person/mannequin/labels.

Those facts describe **what to produce now**, not intrinsic SKU identity.

---

## 4. PRODUCT information model
The PRODUCT authority may need information across several scales:
- construction/topology and discrete components;
- proportions/cut;
- stable worn silhouette/fit envelope supported by evidence;
- material character;
- SKU-defining fine details.

A single visual artifact may carry several of these successfully. Do **not** pre-split them into `CONSTRUCTION`, `WEAR`, `DETAIL`, `MATERIAL` nodes merely because the conceptual categories exist.

Add a complementary visual artifact only when the current artifact/evidence cannot expose required truth at sufficient coverage/resolution or downstream QC demonstrates a loss.

`coverage -> representation` is the design direction; `named views/nodes -> assumed coverage` is not.

---

## 5. Prompt language policy

### Current reusable policy
- Runtime prompt language is **operator/task chosen**, not architecture-fixed.
- Use the language that expresses the requirement most clearly and with least translation risk for the current operator/workflow.
- Keep stable node/authority identifiers such as `PRODUCT_SPEC`, `PRODUCT_BUILD`, `CHARACTER_FACE_ANCHOR` language-neutral/technical when useful for workflow continuity.
- Do not translate an already accepted exact-stack prompt merely for stylistic consistency during a matched experiment; language is then another variable.
- If Russian-vs-English performance becomes material, test it separately under matched inputs/settings/QC.

No current evidence supports an English-by-default quality rule.

---

## 6. Current PRODUCT preparation candidate

### Inputs
1. all relevant current PRODUCT visual evidence connected as visual References;
2. one `PRODUCT_SPEC` Text source.

### PRODUCT_SPEC minimal condition
May contain only the object identity/category, e.g. `брюки`.

### PRODUCT_SPEC enriched condition
May include the current case's verified SKU facts required to resolve missing/ambiguous visual truth.

### PRODUCT_BUILD
One result-first task with a directly QC-checkable output contract.

For same-PRODUCT source images, individual image-role descriptions are optional and should be added only after a demonstrated source-fusion ambiguity/failure or when sources actually have conflicting authority.

---

## 7. Non-claims / UNKNOWN
This synthesis does not establish:
- that one text node is always model-optimal for every PRODUCT;
- that one visual PRODUCT artifact will always be sufficient;
- a universal triptych/view format;
- an optimal reference count/order;
- Russian superiority or equivalence to English in output quality;
- that unlabeled references are always as controllable as explicitly role-labelled references;
- exact Nano Banana Pro Seed availability in the user's current Spaces inspector.

These remain experiment/exact-surface questions.

## 8. Architecture consequence
This synthesis supports `DEC-20260827-014`:
- semantic authority first;
- physical splits require functional justification;
- PRODUCT text consolidates to `PRODUCT_SPEC` by default;
- output/task text remains separate as `PRODUCT_BUILD`/runtime execution;
- no English-by-default runtime policy;
- current PRODUCT physical representation remains open and evidence-driven.
