# USER_OBSERVATIONS

Структурированный журнал USER_OBSERVATION.

## Template

### OBS-YYYYMMDD-NNN — Short name

- Status: captured / needs-retest / promoted / contradicted
- Surface:
- Model:
- Task:
- Inputs:
- Prompt structure:
- Observation:
- Repetition count / qualitative frequency:
- Baseline/comparison:
- Known confounders:
- User confidence:
- Possible interpretation (INFERENCE, not observation):
- Experiment candidate:
- Related records:

---

### OBS-20260825-001 — Legacy generation and shortlist flow

- Status: needs-retest
- Provenance: `legacy/project_v2/03_PROJECT_BRIEF.md`; extracted during P1, not newly reported in current rebuild chat
- Surface: Freepik Spaces
- Model: Nano Banana Pro
- Task: apparel generation / shortlist production
- Inputs: UNKNOWN from legacy brief
- Prompt structure: UNKNOWN from legacy brief
- Observation: the legacy project brief records the user's production flow as using Freepik Spaces + Nano Banana Pro, generating series often as 3 images in one run, and saving successful prompts and pipelines.
- Repetition count / qualitative frequency: legacy wording says “often” for 3-image runs; exact count UNKNOWN
- Baseline/comparison: UNKNOWN
- Known confounders: legacy record may be stale; exact Freepik surface behavior and current user practice may have changed
- User confidence: UNKNOWN because this record is extracted from legacy rather than directly reconfirmed
- Possible interpretation (INFERENCE, not observation): triptych/3-output generation may have been operationally useful for shortlist speed; this does not prove it is optimal for fidelity-critical steps
- Experiment candidate: compare single-output vs multi-output/triptych modes for fidelity-critical vs exploration tasks if the current UI supports both
- Related records: `08_MIGRATION/CLAIM_LEVEL_AUDIT.md` BRF-003, POL-010, SP-003, REF-008

### OBS-20260825-002 — Legacy post-generation fileflow

- Status: needs-retest
- Provenance: `legacy/project_v2/03_PROJECT_BRIEF.md`; extracted during P1, not newly reported in current rebuild chat
- Surface: Freepik Spaces → local post-processing → Figma
- Model: Nano Banana Pro at generation stage
- Task: production file movement and finishing
- Inputs: generated outputs from Freepik workflow
- Prompt structure: not applicable / UNKNOWN
- Observation: the legacy project brief records a fileflow of downloading outputs, splitting triptychs with a Droplet/Photoshop action, reviewing singles/splits, moving selected raw frames into a working folder, retouching in Photoshop, moving prepared images into a costume-specific folder, then using Figma for background removal, infographics and final assembly; final successful images live in Figma and its folders.
- Repetition count / qualitative frequency: described as the real production flow; exact frequency UNKNOWN
- Baseline/comparison: UNKNOWN
- Known confounders: current fileflow may have changed since the legacy brief
- User confidence: UNKNOWN because this record is extracted from legacy rather than directly reconfirmed
- Possible interpretation (INFERENCE, not observation): reusable workflow outputs should integrate with downstream selection/retouch/assembly rather than optimize only for generation quality
- Experiment candidate: none required unless current workflow differs or automation/file naming becomes a bottleneck
- Related records: `08_MIGRATION/CLAIM_LEVEL_AUDIT.md` BRF-004

### OBS-20260826-003 — MASTER + CURRENT_SHOT intermittently produces useful on-location fashion shots

- Status: captured
- Provenance: direct current user report during P2 on 2026-08-26
- Surface: Freepik Spaces context; exact node topology/settings not yet supplied
- Model: Nano Banana Pro project context; not independently restated in this report
- Task: generate a new photograph as part of the same continuous on-location professional fashion photoshoot while preserving model identity, full-body/outfit continuity, and recognizable location, but changing the photographic decision per shot
- Inputs: three role-separated references: `@BASE`, `@MODEL_ID`, `@LOCATION`; exact source images, resolutions, crops and current reference count implementation beyond these three roles are not yet recorded
- Prompt structure: stable MASTER prompt plus separate variable `CURRENT_SHOT` text node. `@BASE` is authoritative for full-body appearance, body proportions, complete outfit, garment silhouette/construction, fit, fabric behavior, footwear and styling; `@MODEL_ID` is authoritative for face/head identity across angles; `@LOCATION` is authoritative for physical environment. CURRENT_SHOT is allowed to vary pose/action, expression, camera position, viewing angle, framing/crop, focal-length character, exact position in the location, and shot-specific photographic emphasis/lighting direction. MASTER explicitly states strict reference priority and fixed-vs-variable boundaries.
- Observation: user reports this is the first concrete approach that “more or less started to work” and at least sometimes produces the needed result. Success is intermittent, not described as reliable or universal.
- Repetition count / qualitative frequency: “sometimes”; exact number of runs, success rate and distribution across shot types UNKNOWN
- Baseline/comparison: user implies earlier approaches were less useful, but no exact comparison prompt, matched references, settings or output set has yet been supplied
- Known confounders: exact `CURRENT_SHOT` texts; reference image quality/content; seed; number of outputs; resolution; current Freepik/Nano Banana Pro settings; whether successful and failed runs used identical refs/settings; shot difficulty; camera angle; occlusion; location complexity; any selection bias in judging successful outputs
- User confidence: qualitative direct observation; no numerical confidence stated
- Possible interpretation (INFERENCE, not observation): separating stable cross-shot state from shot-specific variables and assigning non-overlapping authority to face/body-outfit/location references may reduce instruction/reference conflict and may support continuity better than some previous monolithic or ambiguous formulations. This causal explanation is unproven.
- Experiment candidate: controlled comparison of (A) this MASTER + CURRENT_SHOT structure vs (B) a matched monolithic prompt using the same three truth references, same shot request and same available settings; QC should separately score face identity, body proportions, garment/SKU fidelity, fit/fabric behavior, location fidelity, requested shot compliance, anatomy/physical contact, and synthetic/plastic artifacts. Repeat across several shot families before promotion.
- Related records: `03_RESEARCH/RESEARCH_BACKLOG.md` RQ-003; `08_MIGRATION/PRELIMINARY_CONTRADICTIONS.md` C-006; P2 intake Q1

#### Exact MASTER prompt supplied by user

```text
MASTER — Continuous On-Location Fashion Photoshoot

REFERENCES

@BASE — authoritative source for the model’s full-body appearance, body proportions, complete outfit, garment silhouette, fit, fabric behavior, footwear and styling.

@MODEL_ID — authoritative identity source for the face and head from different viewing angles.

@LOCATION — authoritative source for the physical shooting environment.

CURRENT_SHOT — variable instructions for one specific photograph.

MASTER PROMPT

Create a new photograph from the same continuous professional fashion photoshoot represented by the references.

@BASE defines the subject’s stable full-body appearance: body proportions, complete outfit, garment silhouette and construction, fit, fabric behavior, footwear and overall styling. Preserve these consistently throughout the series. The specific pose, camera position, crop and background framing visible in @BASE are not locked.

@MODEL_ID defines the exact identity of the face and head. Preserve the same recognizable person from any camera angle: facial structure, proportions, individual features, skin tone, hairline and hairstyle. When the new angle reveals facial information not clearly visible in @BASE, resolve it from @MODEL_ID. Do not beautify, idealize or reinterpret the person.

@LOCATION defines the real physical environment in which the photoshoot takes place. The model is naturally and physically present in this same location. Preserve its recognizable architecture, structural elements, materials, colors, scale and spatial logic. Different plausible positions and camera viewpoints within the location are allowed; do not redesign it or replace it with a generic similar environment.

Reference priority is strict: @MODEL_ID controls face identity; @BASE controls body, outfit, fit and styling; @LOCATION controls the environment. CURRENT_SHOT controls only the variable photographic decision.

Follow CURRENT_SHOT for the pose or action, expression, camera position, viewing angle, framing and crop, focal-length character, exact position within the location, and shot-specific photographic emphasis or lighting direction. These variables may change freely only while the fixed identity, outfit, body proportions and location remain consistent.

The result must look like an original high-end professional fashion photograph genuinely captured in this location: natural anatomy, physically coherent contact with the environment, correct perspective, realistic light interaction and shadows, authentic skin, hair and fabric texture, clean tonal separation, strong optical detail and controlled photographic rendering.

No pasted-background appearance, no synthetic or plastic skin, no waxy fabric, no AI-enhancement texture, no unexplained wardrobe changes, no garment redesign, and no identity drift.

CURRENT_SHOT:
[connect separate CURRENT_SHOT text node here]
```

### OBS-20260826-004 — Current production surface is Magnific Spaces; namespace/binding semantics are a suspected foundational confounder

- Status: captured
- Provenance: direct current user report plus user-supplied current Magnific Spaces screenshot during P2 on 2026-08-26
- Surface: Magnific Spaces; user states this is the exclusive current production surface
- Model: Nano Banana Pro remains the current image-model context; exact Image Generator feature tags/settings in the user's current Space have not yet been captured
- Task: establish exact technical workflow semantics before continuing prompt-quality experiments
- Inputs: current node-picker screenshot; user's description of independent Text blocks and concern about name/link behavior
- Prompt structure: current candidate architecture uses independent MASTER and CURRENT_SHOT Text concepts plus visual references; exact physical/dynamic composition mechanism is under investigation
- Observation: user reports that Text blocks in the current workflow should remain independent. The user asks whether a Text node named `CURRENT_SHOT` can be referenced inside MASTER as `@CURRENT_SHOT` and reports a persistent suspicion that node names may participate in links within a Space or possibly across Spaces. The user considers this important enough to investigate before continuing naming standards or prompt experiments.
- UI observation from supplied screenshot: the visible current node picker includes `Text`, `Image Generator`, `Video Generator`, `Assistant`, `Image Upscaler`, `List`, and under Media at least `Add Creation`, `Upload`, `Assets`, `Stock`. This is a view of the user's current account/UI and is not evidence that the visible list is exhaustive.
- Repetition count / qualitative frequency: concern is persistent according to the user; exact previously observed rename/duplicate/cross-Space events are not yet documented
- Baseline/comparison: no controlled namespace/binding test has yet been run
- Known confounders: undocumented UI behavior; possible differences between literal text `@NAME` and an actual UI-resolved mention token; Page vs Space scope; duplicate/copy behavior; model prompt interpretation vs Spaces workflow binding; rebrand-era UI rollout differences
- User confidence: strong suspicion/priority judgment; not presented as established causal fact
- Possible interpretation (INFERENCE, not observation): naming/binding semantics could contaminate prompt experiments if aliases are assumed to be inert labels when the surface instead treats them as dynamic node references. This is methodologically plausible but not yet proven for the suspected cross-Page/cross-Space cases.
- Experiment candidate: zero/low-cost Magnific Spaces binding suite covering actual `@mention` insertion, source edit propagation, rename, duplicate names, delete/recreate, copy/paste, Page boundary, separate-Space boundary, and duplicated-Space relinking before image-quality experiments.
- Related records: `00_SYSTEM/DECISIONS/DEC-20260826-001.md`; `03_RESEARCH/MAGNIFIC_SPACES_FOUNDATION_TEXT_REFERENCES_IMAGE_GENERATOR.md`; `06_PATTERNS/MASTER_CONTINUOUS_ON_LOCATION_V1_1_CANDIDATE.md`

### OBS-20260826-005 — Image Generator exposes local shot-prompt surface

- Status: captured
- Provenance: direct current user report plus supplied current Magnific Spaces Image Generator screenshot on 2026-08-26
- Surface: Magnific Spaces / Image Generator
- Model: visible card shows Google Nano Banana-family selection; exact full model tooltip/settings still to be frozen separately
- Task: simplify stable MASTER + per-shot composition
- Inputs: current Image Generator card screenshot showing the local description field `Describe the image you want to generate...`
- Prompt structure: user proposes keeping MASTER stable while writing the changing shot instructions directly in the Image Generator card rather than maintaining a separate CURRENT_SHOT Text node
- Observation: the current Image Generator card visibly exposes a local prompt/description field and the user prefers evaluating a workflow where the per-shot request is authored there.
- Repetition count / qualitative frequency: current UI observation; workflow preference stated once explicitly and then accepted as the architecture-to-test
- Baseline/comparison: prior topology used a separate CURRENT_SHOT Text concept
- Known confounders: exact prompt serialization and any merge semantics between a connected Prompt input and simultaneous local text are not documented
- User confidence: explicit workflow preference / design decision
- Possible interpretation (INFERENCE, not observation): composing one resolved MASTER mention plus local shot text in the generator may reduce workflow complexity without changing the intended stable-vs-variable semantic split.
- Experiment candidate: matched comparison of generator-local shot composition vs historical separate-CURRENT_SHOT topology after exact Nano Banana Pro settings are frozen.
- Related records: `00_SYSTEM/DECISIONS/DEC-20260826-003.md`; `06_PATTERNS/MASTER_CONTINUOUS_ON_LOCATION_V1_2_GENERATOR_SHOT_CANDIDATE.md`

### OBS-20260826-006 — Referencing an image node by name inside MASTER creates a Magnific relation

- Status: captured
- Provenance: direct current user report during P2 on 2026-08-26
- Surface: Magnific Spaces / Text MASTER
- Model: not required for the UI observation; downstream model context is Nano Banana Pro
- Task: determine whether visual reference nodes should also be dynamically referenced from MASTER text in addition to being connected to Image Generator Reference
- Inputs: Text MASTER plus visual reference nodes such as BASE / MODEL_ID / LOCATION
- Prompt structure: when the user manually authors the MASTER rather than merely pasting supplied prose, referring to a visual reference by its node name causes Magnific to establish a visible/dynamic relation to that node.
- Observation: the user reports that naming/selecting a reference from within the MASTER text automatically establishes a connection/relation in the Space. This is consistent with Magnific's documented dynamic `@mention` mechanism, but the exact downstream data semantics for an image-node mention are not directly exposed by the UI observation.
- Repetition count / qualitative frequency: described as normal current behavior; exact count not recorded
- Baseline/comparison: no controlled comparison yet between Reference-port-only and Reference-port-plus-image-mentions
- Known confounders: whether the action always uses a resolved `@mention` token; exact serialization of image-node mentions into the generator prompt; whether the image is passed as multimodal data, metadata/object reference, or another internal representation; whether the same image is also connected to the Image Generator `Reference` port
- User confidence: direct current UI observation
- Possible interpretation (INFERENCE, not observation): a resolved image mention may provide an explicit prompt-side association between a semantic role label and a concrete image node, but it is not yet established as equivalent to, required in addition to, or beneficial beyond the documented Image Generator `Reference` input.
- Experiment candidate: compare (A) physical Reference inputs only, (B) the same physical Reference inputs plus resolved image-node mentions in MASTER, and optionally (C) resolved image-node mentions without Reference-port connections, under identical refs/shot/settings. Predefine QC for identity, garment/SKU role fidelity, location fidelity, shot compliance, and conflict/drift.
- Related records: `03_RESEARCH/MAGNIFIC_SPACES_CORE_INTEGRATION_CONTRACT.md`; planned `EXP-20260826-003`.
