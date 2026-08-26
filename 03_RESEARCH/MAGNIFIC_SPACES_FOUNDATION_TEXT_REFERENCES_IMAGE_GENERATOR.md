# MAGNIFIC SPACES FOUNDATION — Text, references, Image Generator

**Status:** foundational current-surface research; active P2 blocker-resolution record, not P3 completion  
**Verification date:** 2026-08-26  
**Exact production surface:** Magnific Spaces (`magnific.com`)  
**Current image model:** Nano Banana Pro in Spaces, exact account-level feature tags/settings still partly UNKNOWN  
**Deep scope in this pass:** Text nodes, dynamic `@mentions`, node naming/binding questions, visual references, Image Generator  
**Orientation-only scope:** Assistant, Image Upscaler, Video Generator, List and other nodes  
**Decision:** `00_SYSTEM/DECISIONS/DEC-20260826-001.md`

## 0. Why this research is foundational

Prompt experiments are not methodologically clean if the workflow surface can change the effective prompt or reference set through node bindings that we have not characterized.

The immediate risk is not merely naming style. Magnific Spaces officially supports dynamic `@mentions` of node outputs inside text. Therefore strings that look like aliases may participate in a real workflow mechanism rather than functioning as inert prose labels.

Until namespace/binding semantics are characterized, do not infer prompt effectiveness from experiments that change names, duplicate nodes/Spaces, or mix literal aliases with actual `@mention` tokens.

---

# 1. Exact-surface identity

## F-001 — Freepik is now Magnific

**Type:** EXTERNAL_FACT  
**Surface:** platform identity / rebrand  
**Source:** official Magnific documentation, verified 2026-08-26  
**URL:** https://www.magnific.com/ai/docs/freepik-is-now-magnific

Magnific states that Freepik is now Magnific and describes this as the same company, team, account, and platform rather than a replacement/shutdown. Existing projects and history are preserved.

**Consequence for Banan:** use `Magnific Spaces` for the current surface. `Freepik Spaces` remains valid historical terminology in legacy/provenance records.

**Limit:** a rebrand does not prove every current UI behavior is identical to an older Freepik-era description. Current Magnific docs/UI take precedence for exact-surface facts.

---

# 2. Text node — established current facts

## F-002 — Text is a source node with no input ports

**Type:** EXTERNAL_FACT  
**Source:** https://www.magnific.com/ai/docs/text-nodes  
**Verified:** 2026-08-26

Current Magnific documentation states:
- a Text node holds text content;
- its content flows from a single Text output port to compatible downstream nodes;
- Text is a source node;
- Text has no input ports.

**Consequence:** two independent Text nodes cannot be composed by wiring one Text node into another Text node through normal ports. Any independent MASTER + CURRENT_SHOT composition must therefore use another supported composition mechanism, most importantly dynamic `@mentions`, or occur inside a downstream prompt surface.

## F-003 — Text supports dynamic `@mentions` of other node outputs

**Type:** EXTERNAL_FACT  
**Source:** https://www.magnific.com/ai/docs/text-nodes  
**Verified:** 2026-08-26

Official wording says to type `@` followed by a node name to dynamically reference another node's output in Text; referenced content updates automatically when the source changes.

### Direct answer to the current MASTER question

A Text node named `CURRENT_SHOT` is **intended by the documented feature model to be referenceable from another Text node via an actual `@mention` to that node**.

Candidate topology:

```text
Text: CURRENT_SHOT  ── dynamic @mention ──>  Text: MASTER
                                                │
                                                └── Text output → Image Generator / Prompt
```

However, this is only safe if `@CURRENT_SHOT` is an actual UI-resolved mention/binding. We must **not** assume that typing plain literal characters `@CURRENT_SHOT` without Magnific resolving the node produces the same mechanism.

**Status of literal-string equivalence:** UNKNOWN.

## F-004 — Text supports rich formatting

**Type:** EXTERNAL_FACT  
**Source:** https://www.magnific.com/ai/docs/text-nodes

Documented formatting includes paragraph/headings, bold/italic, lists and horizontal rules.

**UNKNOWN:** how rich formatting is serialized into the exact downstream Image Generator prompt seen by Nano Banana Pro. No current official documentation located in this pass specifies whether formatting metadata is stripped, converted to plain text/Markdown-like markers, or otherwise serialized.

**Methodological consequence:** do not compare heavily formatted vs plain MASTER prompts until this serialization question is either inspected or experimentally isolated.

---

# 3. `@mention` naming/binding semantics — critical unknowns

The current official docs establish dynamic reference by node name, but the following implementation semantics were **not found documented** in the current Magnific help sources reviewed on 2026-08-26:

1. Are node display names unique within a Page?
2. Can two nodes have exactly the same visible name?
3. Does an `@mention` store a visible string name, an internal node ID, or another object reference?
4. What happens to an existing mention when the source node is renamed?
5. What happens when the source node is deleted?
6. If a deleted source is recreated with the same visible name, does the old mention rebind?
7. What happens when a linked group of nodes is duplicated with `Cmd/Ctrl+D`?
8. What happens when nodes are copied/pasted?
9. When a whole Space is duplicated, do mentions in the duplicate point to duplicated local nodes or original-Space nodes?
10. Can the `@mention` picker see nodes on another Page in the same Space?
11. Can it see nodes in another Space?
12. Is there any account-wide node namespace?
13. How are same-name candidates disambiguated in the mention picker?

These remain **UNKNOWN**, not inferred facts.

## Relevant established boundaries

### F-005 — normal port connections cannot cross Pages

**Type:** EXTERNAL_FACT  
**Source:** https://www.magnific.com/ai/docs/collaboration-and-sharing  
**Verified:** 2026-08-26

Magnific explicitly says nodes on different Pages cannot be connected and each Page is a separate workspace.

**Important limitation:** this proves a boundary for normal port connections. It does **not** by itself prove the visibility scope of `@mentions`.

### F-006 — node duplication/copy/paste and Space duplication exist

**Type:** EXTERNAL_FACT  
**Sources:**
- https://www.magnific.com/ai/docs/keyboard-shortcuts
- https://www.magnific.com/ai/docs/getting-started-with-spaces

Spaces documents node Duplicate / Copy / Paste actions and whole-Space duplication.

**Consequence:** duplicate/relink behavior is not a theoretical edge case; it must be characterized because production workflows are likely to use these operations.

---

# 4. Dataflow and prompt composition

## F-007 — ports are typed dataflow connections

**Type:** EXTERNAL_FACT  
**Source:** https://www.magnific.com/ai/docs/nodes-and-connections

Current Spaces uses typed ports carrying Text, Image, Video, Audio, etc. Connections run output → input and incompatible types do not connect.

## F-008 — input ports normally accept one connection; some inputs accept multiple

**Type:** EXTERNAL_FACT  
**Source:** https://www.magnific.com/ai/docs/nodes-and-connections

By default an input port accepts one connection; connecting a new source replaces the prior source. Some inputs explicitly accept multiple connections, with reference-image inputs given as an example.

**Consequence for MASTER + CURRENT_SHOT:** treating MASTER and CURRENT_SHOT as two independent Text nodes and attempting to wire both directly into one normal Image Generator Prompt input is not the documented topology. The clean documented candidate is a composed Text source (MASTER containing dynamic mention of CURRENT_SHOT) feeding the single Prompt input.

## F-009 — Image Generator prompt has two supported authoring routes

**Type:** EXTERNAL_FACT  
**Source:** https://www.magnific.com/ai/docs/image-nodes

The current Image Generator documentation says the prompt can be:
- typed directly on the generator card; or
- supplied through the Prompt input from Text/Assistant.

The generator's Prompt field itself also supports `@mentions`.

### Candidate architectures to test later

A. **Text-composed prompt**
```text
CURRENT_SHOT Text ──@mention──> MASTER Text ──port──> Image Generator Prompt
```

B. **Generator-composed prompt**
```text
MASTER Text ─┐
CURRENT_SHOT Text ─┼─ actual @mentions inside Image Generator's own Prompt field
                   └─> Image Generator
```

Architecture A is currently the more direct continuation of the user's MASTER/SHOT concept because MASTER remains a reusable text artifact. Neither is yet proven superior.

**UNKNOWN:** exact behavior if a connected Prompt source and nonempty direct Prompt-card text coexist. Do not rely on additive/merge behavior unless tested.

---

# 5. Visual references — separate mechanism from textual mention

## F-010 — Image Generator has a dedicated `Reference` image input

**Type:** EXTERNAL_FACT  
**Source:** https://www.magnific.com/ai/docs/image-nodes

Current docs specify:
- Prompt input: Text;
- Reference input: Image, multiple;
- Output: Image.

References are connected as image data to the `Reference` port. The maximum depends on the selected model.

## Critical distinction

A prompt label such as `@BASE` and a physical image connected to `Reference` are not established as the same thing.

There are at least three different concepts that must not be collapsed:
1. **node display name** — human/UI label;
2. **dynamic text `@mention`** — inclusion/reference of another node's output inside text;
3. **Image Generator Reference connection** — multimodal image input supplied to the model.

### Current safe interpretation

Until an exact test proves equivalence, visual truth sources (`BASE`, `MODEL_ID`, `LOCATION`) should be supplied through the generator's **Reference image input**. Text can describe their intended roles, but Banan must not assume that a literal textual alias alone binds an image as a model reference.

## Research question — image-node `@mentions`

Current generic docs say prompts can `@mention` other node content, but the reviewed sources do not explicitly specify whether mentioning an image/Creation node inside prompt text automatically attaches that image to the model as a multimodal reference, merely inserts a representational token, or is restricted/handled differently by node type.

**Status:** UNKNOWN; requires exact-surface test.

---

# 6. Media/reference source nodes

## F-011 — Upload / Assets / Stock create or expose Creation nodes

**Type:** EXTERNAL_FACT  
**Source:** https://www.magnific.com/ai/docs/media-nodes

Current official docs describe:
- `Upload` — one-time import action; selected files appear as Creation nodes;
- `Assets` — browse/reuse media from the user's Magnific library;
- `Stock` — search stock content; selected items become Creation nodes.

Creation nodes expose outputs matching their media type; an image Creation can feed Image Generator's Reference input.

## Important non-inference

`Assets` can access media created/uploaded across Magnific tools, but this is **asset availability**, not evidence for cross-Space node-link or node-name namespaces. Do not confuse global media-library scope with workflow-binding scope.

---

# 7. Image Generator — current general Spaces facts

## F-012 — current generic Image Generator options

**Type:** EXTERNAL_FACT  
**Source:** https://www.magnific.com/ai/docs/image-nodes  
**Scope:** generic Spaces Image Generator; individual availability is model-dependent

Documented generic controls include:
- Model;
- Aspect Ratio;
- Resolution (examples 1K/2K/4K; model-dependent);
- Number of Generations (generic range 1–10);
- model-dependent inspector controls such as Seed, Smart Prompt, Negative Prompt, Color Palette, Guidance Scale, Modifiers, Image Prompt Strength, Unlimited Mode.

**Do not infer** that every control is present for Nano Banana Pro in the user's current Space.

## F-013 — model selector feature tags are the current exact-Space capability surface

**Type:** EXTERNAL_FACT  
**Source:** https://www.magnific.com/ai/docs/image-models-and-modes

Magnific states:
- the model list is dynamic and frequently updated;
- feature tags in the model selector indicate support;
- the `Reference Images` tag shows the maximum number of references accepted by that model;
- Resolution and other capability tags are visible there.

**Operational research consequence:** for Nano Banana Pro in Spaces, the user's current model selector/tooltip is the highest-value missing exact-surface evidence for reference cap and exposed features.

---

# 8. Nano Banana Pro reference-count conflict across Magnific surfaces

This is a concrete example of why surface discipline matters.

## E-014 — public Magnific product/Image Generator surface says up to 14 references

**Type:** EXTERNAL_FACT, adjacent surface  
**Sources:**
- https://www.magnific.com/ai
- https://www.magnific.com/ai/image-generator

Current public Magnific pages describe Nano Banana Pro as able to combine up to **14 reference images** in one request.

**Not proven for:** Magnific Spaces Image Generator node in the user's account.

## E-015 — Magnific API docs cap Nano Banana Pro references at 3

**Type:** EXTERNAL_FACT, API surface  
**Source:** https://docs.magnific.com/api-reference/text-to-image/post-nano-banana-pro

The API schema lists `reference_images` with maximum array length **3**.

**Not transferable to Spaces.**

## E-016 — official Magnific use-case article recommends no more than 3 for best results

**Type:** vendor recommendation, not technical limit  
**Source:** https://www.magnific.com/blog/nano-banana-pro-use-cases/  
**Updated:** 2026-04-22

The article gives the operational tip: use no more than three image references for best results.

This is not a hard cap and is not exact evidence of the task-specific optimum for our apparel workflow.

## Conclusion

`14` (public product capability), `3` (API technical cap), and `≤3` (vendor quality recommendation) are three distinct claims with different surfaces and meanings.

Therefore **the exact Magnific Spaces Nano Banana Pro reference limit remains UNKNOWN until the current Spaces feature tag/tooltip is captured.**

No fixed reference count is promoted.

---

# 9. High-priority zero/low-cost experiment suite

These tests must precede image-quality experiments because they identify workflow contamination mechanisms.

## MS-BIND-001 — Basic dynamic Text binding

**Question:** does a resolved mention update with source Text content?

Setup:
1. Create Text node named `CURRENT_SHOT_TEST` with unique content `SHOT_A_7319`.
2. Create Text node `MASTER_TEST`.
3. In MASTER_TEST type `@` and select the actual `CURRENT_SHOT_TEST` node from the UI mention picker; do not merely leave raw characters.
4. Surround it with fixed markers: `BEGIN | [mention] | END`.
5. Change source to `SHOT_B_4821`.
6. Observe whether resolved MASTER content updates.

Expected evidence: UI behavior only; zero image generation required.

## MS-BIND-002 — Rename persistence

With a working binding:
1. rename source node;
2. observe mention display and resolved content;
3. rename back.

Interpretation discipline:
- persistent link after rename is evidence that binding is not *solely* naive string lookup, but does not by itself reveal the internal implementation.

## MS-BIND-003 — Duplicate-name behavior

1. Duplicate source node.
2. Observe auto-generated duplicate name.
3. Attempt exact same visible name if UI allows.
4. Create fresh `@` mention and inspect candidate/disambiguation behavior.

Record whether duplicate names are prohibited, auto-disambiguated, or allowed.

## MS-BIND-004 — Delete/recreate same name

1. Bind MASTER_TEST to source.
2. Delete source.
3. Observe broken-state behavior.
4. Create a new Text node with the same visible name.
5. Observe whether old mention remains broken or rebinds.

This is a strong differentiator between object-linked vs name-resolution behavior, though implementation conclusions remain INFERENCE.

## MS-BIND-005 — Copy/paste and group duplication

1. Select linked MASTER_TEST + CURRENT_SHOT_TEST.
2. Duplicate or copy/paste together.
3. Edit only duplicated CURRENT_SHOT.
4. Observe whether duplicated MASTER resolves duplicated source or original source.

This is high priority because production templates are likely to be duplicated.

## MS-BIND-006 — Page boundary

1. Create Page B in same Space.
2. Add same-named test Text there.
3. From Page A open mention picker and search its name.
4. Determine whether Page-B node is visible/selectable.

Known fact: normal port connections cannot cross Pages. Mention scope is the variable under test.

## MS-BIND-007 — Cross-Space boundary

1. Create temporary Space B with same test node names.
2. In Space A inspect mention picker for B's node.
3. Change B content and verify whether anything in A changes.

This directly tests the user's global-name concern.

## MS-BIND-008 — Whole-Space duplication relinking

1. Duplicate the test Space using the documented Space duplicate action.
2. In duplicate, change local CURRENT_SHOT_TEST.
3. Verify whether duplicated MASTER resolves the duplicated local source or the original Space's source.

This is the highest-value test for template safety.

## MS-BIND-009 — Text formatting serialization

After binding semantics are known, compare a minimal plain Text and equivalent richly formatted Text at the downstream prompt boundary if the UI exposes resolved prompt text/history. Avoid image-quality conclusions until exact serialized payload can be observed or isolated.

## MS-REF-001 — Physical Reference vs text-only image mention

Later, with generation cost accepted:
- A: image physically connected to `Reference`, role described in text;
- B: same image not physically connected, only actual image-node `@mention` in prompt if UI permits;
- same model/settings/seed where available.

Goal: establish whether text mention supplies equivalent multimodal input. Do not assume equivalence beforehand.

---

# 10. Provisional topology for the current MASTER pattern

This is a **candidate engineering topology**, not yet an OPERATIONAL_RULE:

```text
Creation: BASE ───────────────┐
Creation: MODEL_ID ───────────┼──> Image Generator / Reference (multiple image input)
Creation: LOCATION ───────────┘

Text: CURRENT_SHOT ── actual dynamic @mention ──> Text: MASTER
                                                    │
                                                    └──> Image Generator / Prompt
```

Why this topology is currently best-grounded:
- Text is a source node and cannot take a normal Text input;
- dynamic `@mentions` are explicitly documented for composition;
- Prompt normally receives one Text connection;
- Reference is a separate multi-image input.

What remains unvalidated:
- the exact name/binding scope of the mention;
- whether `BASE/MODEL_ID/LOCATION` node names have any useful model-visible role beyond UI organization;
- exact order/identity mapping of multiple Reference connections as perceived by Nano Banana Pro;
- whether the prompt can robustly map textual role names to physically connected refs without a surface-provided identifier;
- exact Nano Banana Pro reference cap and settings in the user's Space.

---

# 11. Naming policy — current status

## Suspended assumptions

Do not currently enforce:
- mandatory `@BASE`, `@MODEL_ID`, `@LOCATION`, `@CURRENT_SHOT` syntax as a project-wide technical standard;
- assumption that node display name equals model-visible reference identifier;
- assumption that same names are isolated per Space;
- assumption that copied workflows rebind locally;
- assumption that raw literal `@NAME` equals an actual Spaces mention token.

## Safe temporary practice for experiments

Until MS-BIND tests are complete:
- use unique test names with random suffixes (`CURRENT_SHOT_T7319`) to avoid accidental collisions;
- record Page and Space identity in experiment notes;
- record whether a mention was selected/resolved in the UI, not merely typed;
- avoid copying production workflows as part of an experiment unless copy behavior itself is the variable;
- keep physical reference connections explicit and visible.

---

# 12. Orientation-only node inventory — deliberately shallow

The user explicitly requested that these nodes not be deeply researched yet.

## Assistant
- **Established:** exists in current Spaces; accepts instructions/text and optional media/video, produces Text; supports `@mentions` in its instructions according to current docs.
- **Status for Banan:** DEFERRED for deep research.

## Image Upscaler
- **Established:** exists in current Spaces; current docs distinguish Creative and Precision families/modes.
- **Status for Banan:** DEFERRED. Do not yet build production rules around mode choice.

## Video Generator
- **Established:** exists in current Spaces; generically accepts text and model-dependent image/audio inputs according to current node overview.
- **Status:** DEFERRED.

## List
- **Established:** exists in current Spaces; generic workflow docs describe List-driven batch processing.
- **Status:** DEFERRED.

## Current user UI screenshot
Visible picker items observed on 2026-08-26 include:
- Text;
- Image Generator;
- Video Generator;
- Assistant;
- Image Upscaler;
- List;
- Add Creation;
- Upload;
- Assets;
- Stock.

This screenshot is account/current-UI evidence, not an exhaustive list of all available nodes.

---

# 13. Immediate blockers / user evidence needed

Most foundational questions can be resolved with zero-cost UI tests. One exact-surface capture is additionally needed before defining Nano Banana Pro generator/reference experiments:

1. current Image Generator node with **Nano Banana Pro selected**;
2. model-selector tooltip/feature tags showing the `Reference Images` maximum and resolution/support tags;
3. visible node ports (`Prompt`, `Reference`, output);
4. inspector/settings actually exposed for Nano Banana Pro in this account.

Do not substitute standalone Magnific Image Generator or API values for this capture.

---

# 14. Current conclusions

### Established
- Magnific Spaces is the current renamed production surface.
- Text nodes are independent source nodes with no inputs.
- Text and Image Generator prompt surfaces support dynamic node `@mentions`.
- Image Generator uses a distinct multi-image `Reference` input.
- Prompt input is normally a single Text connection; reference inputs can be multiple.
- normal port connections cannot cross Pages.
- model feature tags in the current Spaces selector are the documented place to see per-model reference maximum.

### Strong engineering inference
The most evidence-aligned MASTER/CURRENT_SHOT topology is to keep CURRENT_SHOT as an independent Text source, insert it into MASTER through a **resolved dynamic mention**, and connect MASTER to Image Generator Prompt; visual refs remain explicit Reference-port inputs.

### Still UNKNOWN and high priority
- node-name uniqueness;
- binding by ID vs name;
- rename/delete/recreate semantics;
- copy/duplicate relinking;
- Page scope of mentions;
- cross-Space mention scope;
- duplicated-Space relinking;
- rich-text serialization;
- whether image-node mention equals multimodal Reference input;
- exact Nano Banana Pro ref maximum/settings in the user's Magnific Spaces account.

### Gate
Do not evaluate MASTER v1.1 vs original as a clean prompt experiment until the namespace/binding foundation above is characterized and the exact generator reference surface is captured.
