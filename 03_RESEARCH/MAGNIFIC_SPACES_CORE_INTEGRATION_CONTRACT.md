# MAGNIFIC SPACES CORE INTEGRATION CONTRACT — Text / References / Image Generator

**Status:** current bounded technical contract; not a model-behavior rule  
**Verified:** 2026-08-26  
**Exact surface:** Magnific Spaces  
**Current project model:** Nano Banana Pro, exact account feature tags/settings still partly UNKNOWN  
**Decision:** `00_SYSTEM/DECISIONS/DEC-20260826-002.md`

## Purpose

Define the minimum technically correct workflow topology for evaluating the current MASTER without mixing UI wiring questions with prompt-quality questions.

This contract separates:
- established Magnific Spaces mechanics;
- current user-observed mechanics;
- unresolved model/reference semantics.

---

## 1. Established Magnific Spaces mechanics

### C-001 — Text is a source node

**Type:** EXTERNAL_FACT  
**Official source:** https://www.magnific.com/ai/docs/text-nodes

Text has no input ports and produces one Text output. Its content can be connected to downstream nodes accepting Text.

### C-002 — Text supports dynamic resolved `@mentions`

**Type:** EXTERNAL_FACT + exact-surface EXPERIMENT_RESULT  
**Official source:** https://www.magnific.com/ai/docs/text-nodes  
**Experiment:** `EXP-20260826-001`

Typing `@` and selecting another node creates a dynamic reference to that node's output. Magnific documents that referenced content updates when the source changes.

The user's current UI additionally confirms that a resolved mention appears as a distinct UI token and a visible relation between Text nodes; the token display survives source rename.

### C-003 — Image Generator has distinct Prompt and Reference inputs

**Type:** EXTERNAL_FACT  
**Official source:** https://www.magnific.com/ai/docs/image-nodes

Image Generator accepts:
- `Prompt` — Text;
- `Reference` — Image (multiple);
- `Output` — Image.

Therefore prompt text and visual reference images are distinct data inputs in the Spaces workflow.

### C-004 — Reference input limit is model-specific

**Type:** EXTERNAL_FACT  
**Official source:** https://www.magnific.com/ai/docs/image-models-and-modes

The model selector exposes feature tags. `Reference Images` indicates support and shows the maximum number accepted by that selected model. The list/capabilities are dynamic.

**Consequence:** the current Nano Banana Pro maximum in the user's Spaces account must be read from that actual model tooltip/feature tag; public Magnific Image Generator or API limits are not substitutes.

### C-005 — Reference images are guidance, not documented strict templates

**Type:** EXTERNAL_FACT / vendor guidance  
**Official source:** https://www.magnific.com/ai/docs/image-nodes

Magnific describes connected references as visual guidance/anchors and recommends combining them with a clear prompt. The docs do not claim deterministic source-role locking.

---

## 2. Current technically correct MASTER topology

For the present project, the most defensible workflow topology is:

```text
CURRENT_SHOT Text
        │
        │ actual UI-resolved @mention inside MASTER
        ▼
MASTER Text
        │
        │ Text output
        ▼
Image Generator: Prompt

BASE / outfit-body image source(s) ─┐
MODEL_ID image source(s) ────────────┼──> Image Generator: Reference
LOCATION image source(s) ────────────┘
```

### Meaning

- `CURRENT_SHOT` stays independent as a Text node.
- MASTER contains an actual resolved mention to that Text node.
- MASTER's Text output supplies the generator Prompt input.
- visual sources supply the generator Reference input as images.

This is a **surface/dataflow contract**, not proof that Nano Banana Pro will honor the semantic role hierarchy written in the MASTER.

---

## 3. Node names: bounded conclusion

### C-006 — visible node names are workflow labels, not unique identifiers

**Type:** EXPERIMENT_RESULT / USER_OBSERVATION

Observed in the user's current Magnific Spaces UI:
- resolved mention survives source rename at UI-binding/display level;
- Duplicate gives an automatic `#2` suffix;
- manual rename can create multiple nodes with the same visible name.

**Bounded conclusion:** visible names are not unique identifiers. There is no evidence that merely having the same visible name creates hidden semantic coupling between independent nodes.

**Practical rule for experiments:** use clear names to avoid human picker mistakes, and record actual topology/bindings. Do not treat node names as model semantics unless the node is actually referenced/connected through a supported mechanism.

Cross-Page, cross-Space and duplication relinking edge cases remain UNKNOWN but are no longer general blockers unless those operations are used in the experiment.

---

## 4. What remains UNKNOWN — highest priority

### U-001 — semantic role binding among multiple Reference images

Current Magnific Spaces documentation does not establish how a model such as Nano Banana Pro maps several connected images to semantic roles described in text, for example:
- body/outfit truth;
- face/head identity truth;
- location truth.

Unknowns include:
- whether connection/order of references matters;
- whether prompt wording can reliably distinguish the inputs by role;
- whether an image-node `@mention` adds useful/meaningful binding beyond the physical Reference connection;
- whether Nano Banana Pro internally exposes per-reference roles on this exact Spaces surface;
- whether one reference tends to dominate or conflict with another under this task.

This is the next high-value research/experiment family.

### U-002 — exact Nano Banana Pro Spaces feature set in user's account

Need direct UI capture of the selected Nano Banana Pro model tooltip/inspector, specifically:
- `Reference Images` maximum;
- available resolutions;
- Seed availability;
- Smart Prompt availability/default state;
- Negative Prompt availability;
- Image Prompt Strength, Guidance Scale, or other relevant reference controls if exposed;
- Number of Generations behavior/cost.

The generic Spaces docs list these as model-dependent options; presence for Nano Banana Pro must not be inferred without the current tooltip/inspector.

### U-003 — exact serialized text reaching model

Rich formatting and resolved mention output are supported by Text, but current reviewed docs do not specify the exact serialized prompt string delivered to Nano Banana Pro.

This is lower priority unless formatting or mention boundaries appear to affect results.

---

## 5. Immediate consequence for MASTER v1.1

Do **not** redesign the semantic MASTER merely because Magnific uses `@mentions`.

Current integration change is only:
- replace the historical placeholder for CURRENT_SHOT with an actual resolved mention token to the intended CURRENT_SHOT Text node.

`@BASE`, `@MODEL_ID`, `@LOCATION` remain prompt-language candidates inherited from the working MASTER. Their effectiveness/meaning must be evaluated under the physical Reference topology above rather than assumed from node naming alone.

The separate v1.2 branch that removed these aliases is not the active candidate.

---

## 6. Next execution step

Before generating comparative MASTER outputs, capture the current Nano Banana Pro model tooltip/inspector in Magnific Spaces. This is the smallest remaining UI fact needed to freeze the experimental surface.

After that, run a dedicated reference-role experiment under one fixed shot rather than more namespace tests.