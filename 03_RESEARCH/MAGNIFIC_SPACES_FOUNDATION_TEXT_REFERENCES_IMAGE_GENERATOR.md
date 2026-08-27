# MAGNIFIC SPACES FOUNDATION — Text, References, Image Generator

**Status:** foundational current-surface research; architecture-neutral  
**Verified:** 2026-08-27  
**Exact surface:** Magnific Spaces (`magnific.com`)  
**Current project model:** Nano Banana Pro; model/account-specific settings partly UNKNOWN

## Purpose
Record only Magnific Spaces mechanics that are needed to interpret Banan workflows. Historical MASTER/CURRENT_SHOT topology exploration has been removed from the current file because it could be mistaken for active architecture; it remains recoverable through Git history.

Current Banan architecture is owned elsewhere:
- `runtime/PROJECT_CARD.md`;
- `06_PATTERNS/active/`;
- `00_SYSTEM/DECISIONS/INDEX.md`.

---

## 1. Text node

### F-001 — Text is a source node
**Type:** EXTERNAL_FACT  
**Source:** https://www.magnific.com/ai/docs/text-nodes

A Text node holds text content, has no ordinary input ports and exposes a Text output to compatible downstream nodes.

A single Text node can hold a complete combined semantic specification. There is no documented Spaces requirement to split one semantic authority across several Text nodes.

### F-002 — dynamic `@mentions`
**Type:** EXTERNAL_FACT

Text and supported prompt surfaces can dynamically reference other node outputs via resolved `@mentions`.

Important distinctions:
1. visible node name;
2. resolved dynamic mention/binding;
3. physical Image Generator Reference connection.

Do not collapse these concepts.

### Existing local binding evidence
Banan's current UI tests established that:
- a resolved Text mention is a distinct relation/token;
- its displayed label follows source rename;
- manually duplicated visible node names are possible.

These observations do not expose the internal binding implementation or model-side serialization.

---

## 2. Image Generator dataflow

### F-003 — Prompt + Reference are distinct inputs
**Type:** EXTERNAL_FACT  
**Sources:**
- https://www.magnific.com/ai/docs/image-nodes
- https://www.magnific.com/ai/docs/nodes-and-connections

Image Generator accepts:
- Text Prompt;
- optional Image Reference inputs (multiple);
- Image output.

A prompt can be typed directly or supplied from a Text/Assistant node.

### F-004 — Reference limit is model-specific
**Type:** EXTERNAL_FACT  
**Source:** https://www.magnific.com/ai/docs/image-models-and-modes

The current selected model's feature tags/selector expose supported capabilities including Reference Images limits. The model list/capabilities are dynamic.

Consequently, Google API, public Magnific Image Generator and Magnific API limits must not be transferred directly to Spaces.

### F-005 — references are guidance
**Type:** EXTERNAL_FACT / vendor guidance

Magnific describes Reference images as visual guidance/anchors used together with a clear prompt; it does not document deterministic role locks.

---

## 3. Generic model-dependent controls

### F-006 — Image Generator inspector controls vary by model
**Type:** EXTERNAL_FACT  
**Source:** https://www.magnific.com/ai/docs/image-nodes  
**Verified:** 2026-08-27

The generic Image Generator documentation lists model-dependent settings including:
- Seed;
- Smart Prompt;
- Negative Prompt;
- Color Palette;
- Guidance Scale;
- Image Prompt Strength;
- other model-specific controls.

Therefore exact availability for Nano Banana Pro must be read from the current selected-model inspector.

In particular:
- Spaces generically documents Seed for supported models;
- exact Nano Banana Pro Seed availability in the user's current Space is `UNKNOWN` until observed.

---

## 4. Page / connection boundaries

### F-007 — ports are typed dataflow
**Type:** EXTERNAL_FACT

Connections carry typed data such as Text/Image/Video. Ordinary inputs generally accept one connection; some inputs such as Reference accept multiple.

### F-008 — normal port connections do not cross Pages
**Type:** EXTERNAL_FACT  
**Source:** https://www.magnific.com/ai/docs/collaboration-and-sharing

This proves a boundary for ordinary port connections. It does not by itself prove the scope of mention lookup.

### F-009 — duplication exists
**Type:** EXTERNAL_FACT

Node Duplicate/Copy/Paste and whole-Space duplication are documented. Exact relinking of mentions after complex duplication remains evidence-dependent.

---

## 5. Current safe interpretation for Banan

### Visual authority path
Use Image Generator `Reference` for images intended to guide the model visually.

### Semantic/task path
Use Text/Prompt to state only the semantic/task information needed for the current execution.

### Same-authority text consolidation
Under `DEC-20260827-014`, several facts belonging to the same semantic owner/lifecycle do not need separate Text nodes.

Current PRODUCT text-side candidate:
- one `PRODUCT_SPEC`.

### Same-PRODUCT multi-image evidence
Several product images can be supplied jointly as evidence for one PRODUCT authority. Per-image role mapping is conditional, not mandatory.

Use explicit source roles only when sources represent different authorities, conflict, need local precedence, or measured exact-stack evidence shows a benefit.

---

## 6. Current UNKNOWNs
- exact image-node `@mention` serialization;
- equivalence or non-equivalence of image mention vs physical Reference;
- stable ordering/indexing of multiple References;
- exact current Nano Banana Pro Spaces reference maximum;
- exact model-specific Seed/Smart Prompt/etc. controls in the user's account;
- hidden resize/recompression/reference weighting;
- mention lookup scope across Pages/Spaces beyond tested behavior.

These are targeted characterization questions. They are not prerequisites for every useful production run.

---

## 7. Superseded historical material
Earlier versions of this research file contained candidate `MASTER + CURRENT_SHOT`, `BASE / MODEL_ID / LOCATION` and binding-first workflow topologies.

Those were useful foundational investigations under earlier decisions but are no longer current architecture after:
- `DEC-20260827-011` — representation/runtime boundary;
- `DEC-20260827-012` — semantic control architecture;
- `DEC-20260827-013` — CHARACTER interface;
- `DEC-20260827-014` — minimum-sufficient physical split / PRODUCT_SPEC policy.

Do not reconstruct those historical topology proposals as current from Git history.

## 8. Current minimal surface model

```text
TEXT/PROMPT  -> semantic/task information
IMAGE REFERENCES -> visual evidence
IMAGE GENERATOR -> model-specific generation
```

Banan's semantic authority model and physical-split policy operate above this surface model.
