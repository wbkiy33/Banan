# MAGNIFIC SPACES CORE INTEGRATION CONTRACT — Text / References / Image Generator

**Status:** current bounded technical contract; not a model-behavior rule  
**Verified:** 2026-08-26  
**Exact surface:** Magnific Spaces  
**Current project model:** Nano Banana Pro, exact account feature tags/settings still partly UNKNOWN  
**Decisions:** `DEC-20260826-002`, `DEC-20260826-003`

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

### C-002 — Text and generator prompt surfaces support dynamic resolved `@mentions`

**Type:** EXTERNAL_FACT + exact-surface EXPERIMENT_RESULT  
**Official sources:**
- https://www.magnific.com/ai/docs/text-nodes
- https://www.magnific.com/ai/docs/image-nodes
**Experiment:** `EXP-20260826-001`

Typing `@` and selecting another node creates a dynamic reference to that node's output. Magnific documents that referenced content updates when the source changes. The Image Generator's own Prompt field also supports `@mentions`.

The user's current UI additionally confirms that a resolved mention appears as a distinct UI token/relation and that the displayed token follows source rename.

### C-003 — Image Generator has distinct Prompt and Reference inputs

**Type:** EXTERNAL_FACT  
**Official source:** https://www.magnific.com/ai/docs/image-nodes

Image Generator accepts:
- `Prompt` — Text;
- `Reference` — Image (multiple);
- `Output` — Image.

Therefore prompt text/dynamic mentions and visual reference images are distinct documented data mechanisms in Spaces.

### C-004 — Reference input limit is model-specific

**Type:** EXTERNAL_FACT  
**Official source:** https://www.magnific.com/ai/docs/image-models-and-modes

The model selector exposes feature tags. `Reference Images` indicates support and shows the maximum number accepted by that selected model. The list/capabilities are dynamic.

**Consequence:** the current Nano Banana Pro maximum in the user's Spaces account must be read from that actual model tooltip/feature tag; public Magnific Image Generator or API limits are not substitutes.

### C-005 — Reference images are documented visual guidance

**Type:** EXTERNAL_FACT / vendor guidance  
**Official source:** https://www.magnific.com/ai/docs/image-nodes

Magnific instructs users to connect reference images to the Image Generator `Reference` input to guide style/composition and describes them as visual guidance/anchors combined with a clear prompt. The docs do not claim deterministic source-role locking.

### C-006 — visible node names are workflow labels, not unique identifiers

**Type:** EXPERIMENT_RESULT / USER_OBSERVATION

Observed in the user's current Magnific Spaces UI:
- resolved mention survives source rename at UI-binding/display level;
- Duplicate gives an automatic `#2` suffix;
- manual rename can create multiple nodes with the same visible name.

**Bounded conclusion:** visible names are not unique identifiers. There is no evidence that merely having the same visible name creates hidden semantic coupling between independent nodes.

### C-007 — resolved image mentions create a relation, but are not documented as equivalent to Reference input

**Type:** USER_OBSERVATION + EXTERNAL_FACT boundary  
**Observation:** `OBS-20260826-006`  
**Official sources:**
- https://www.magnific.com/ai/docs/text-nodes
- https://www.magnific.com/ai/docs/image-nodes

The user reports that when a visual reference is selected/referred to by node name while manually authoring MASTER, Magnific establishes a relation to that visual node. This is consistent with the documented `@mention` mechanism.

However, current official documentation separately defines Image Generator `Reference` as the Image input for visual guidance and does **not** state that an image-node `@mention` inside Text is equivalent to connecting that image to `Reference`.

**Current bounded stance:**
- physical visual references should be connected to the Image Generator `Reference` input when they are intended to guide Nano Banana Pro;
- resolved image mentions inside MASTER may be retained as a prompt-side role-binding candidate;
- do not assume that a mention replaces `Reference`, duplicates it, or improves role assignment until tested.

---

## 2. Current accepted MASTER + shot topology

Per `DEC-20260826-003`, ordinary one-generator production uses:

```text
MASTER Text
      │
      │ one actual UI-resolved @mention inside Image Generator local Prompt
      ▼
Image Generator local Prompt:

@MASTER

КАДР
<current shot text written directly here>

BASE / outfit-body image source(s) ─┐
MODEL_ID image source(s) ────────────┼──> Image Generator: Reference
LOCATION image source(s) ────────────┘
```

### Meaning

- MASTER contains stable series/reference/continuity rules only.
- A separate CURRENT_SHOT Text node is not required in the active one-generator architecture.
- The Image Generator local Prompt contains one resolved mention to MASTER plus the changing shot request.
- visual sources are connected as images to the generator `Reference` input.
- resolved image mentions such as `@BASE`, `@MODEL_ID`, `@LOCATION` inside MASTER remain an experimental prompt-side role-binding mechanism, not a substitute for Reference input.

This is a **surface/dataflow architecture-to-test**, not proof that Nano Banana Pro will honor the semantic role hierarchy.

---

## 3. Highest-priority UNKNOWNs

### U-001 — semantic role binding among multiple Reference images

Current Magnific Spaces documentation does not establish how Nano Banana Pro maps several connected images to semantic roles such as:
- body/outfit truth;
- face/head identity truth;
- location truth.

Unknowns include:
- whether reference connection/order matters;
- whether prompt wording can reliably distinguish the inputs by role;
- whether a resolved image-node `@mention` adds useful role binding beyond the physical Reference connection;
- whether using both mechanisms causes duplication/overweighting or is merely two views of one underlying object;
- whether one reference tends to dominate or conflict with another under this task.

### U-002 — exact Nano Banana Pro Spaces feature set in user's account

Need direct UI capture of the selected Nano Banana Pro model tooltip/inspector, specifically:
- `Reference Images` maximum;
- available resolutions;
- Seed availability;
- Smart Prompt availability/default state;
- Negative Prompt availability;
- Image Prompt Strength, Guidance Scale, or other relevant reference controls if exposed;
- Number of Generations behavior/cost.

### U-003 — exact serialized prompt/multimodal representation

Current reviewed docs do not expose the exact serialized request delivered to Nano Banana Pro when a Text/prompt contains a resolved mention to an Image node.

Therefore we cannot currently say whether the model receives:
- textual metadata/placeholder only;
- the image as multimodal prompt content;
- an internal object/reference token;
- or another representation.

This question matters only insofar as it changes reference-role fidelity or duplicates the physical Reference input; test outcome is more valuable than guessing implementation.

---

## 4. Practical rule during P2

Until `EXP-20260826-003` or equivalent evidence resolves the distinction:

1. **Always use the Image Generator `Reference` input for visual truth images.** This is the documented image-guidance mechanism.
2. `@BASE`, `@MODEL_ID`, `@LOCATION` inside MASTER may remain as resolved image mentions if that matches the current working workflow, but classify their added value as HYPOTHESIS.
3. Do not remove them from the working candidate merely on theory if successful historical/current cases used them; doing so would change another variable before comparison.
4. Do not claim they are required.
5. Compare Reference-only vs Reference+resolved-mentions under matched conditions before promotion.

---

## 5. Next execution step

Freeze current Nano Banana Pro model tooltip/inspector settings, then run the planned reference-role comparison `EXP-20260826-003` under one fixed shot and identical visual refs.
