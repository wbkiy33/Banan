# P2 MASTER PROMPT ANALYSIS — Continuous On-Location Fashion Photoshoot

**Date:** 2026-08-26  
**Phase:** P2 Empirical intake  
**Source observation:** `OBS-20260826-003`  
**Status:** working analytical record; not promoted knowledge  
**Evidence class:** prompt text = observed artifact; causal interpretation = `INFERENCE` / `HYPOTHESIS`

## Scope

This file analyzes the supplied MASTER as a prompt contract. It does **not** claim that Nano Banana Pro implements textual authority or reference priority deterministically, and it does not treat intermittent success as validation of the architecture.

The analysis asks:
- what state the prompt tries to keep fixed;
- what state it permits to vary;
- which reference owns which information;
- where ownership overlaps or conflicts;
- which terms are underspecified;
- what failure modes follow logically from the contract;
- which hypotheses should be tested later.

---

## 1. Core architecture

The MASTER defines four semantic layers:

1. **Series-level world/state premise** — this is another photograph from the same continuous professional fashion photoshoot.
2. **Reference authority partition** — `@MODEL_ID`, `@BASE`, `@LOCATION` each own different state.
3. **Fixed vs variable boundary** — identity/outfit/body/location are intended to remain stable while CURRENT_SHOT changes the shot-specific state.
4. **Rendering/QC target** — realism, physical coherence, texture, perspective and anti-synthetic constraints.

This is structurally different from the deprecated legacy staged-lock topology. It describes a desired persistent world state plus a variable shot specification rather than requiring a fixed sequence of resynthesized intermediate images.

**Status:** structural fact about the prompt text, not a fact about model behavior.

---

## 2. Strong structural properties

### A-01 — Explicit source-role separation

`@MODEL_ID` owns face/head identity; `@BASE` owns body/outfit/fit/styling; `@LOCATION` owns environment.

**Assessment:** strong contract design. It reduces semantic ambiguity compared with undifferentiated multi-reference wording.

**Limit:** whether the model actually honors this hierarchy is an empirical question.

### A-02 — Explicit non-locking of BASE composition

The prompt states that pose, camera position, crop and background framing visible in `@BASE` are not locked.

**Assessment:** important because the prompt does not merely say what to preserve; it also identifies source attributes that should *not* be treated as invariants.

### A-03 — Explicit fixed/variable boundary

CURRENT_SHOT is separated from the stable MASTER and is assigned pose/action, expression, camera/view, crop, focal-length character, position and shot-specific emphasis.

**Assessment:** conceptually clean. It creates a reusable continuity contract instead of rewriting all persistent constraints for every frame.

### A-04 — Explicit conflict priority

The sentence `@MODEL_ID controls face identity; @BASE controls body, outfit, fit and styling; @LOCATION controls the environment` is a direct precedence declaration.

**Assessment:** useful prompt convention. It is especially relevant when references contain overlapping visual information.

### A-05 — Relational target-state framing

The MASTER asks for a *new photograph from the same photoshoot* rather than describing a procedural transfer chain.

**Assessment:** this gives the references a common-world relationship and may be semantically cleaner than a sequence of commands such as lock → transfer → compose.

**Status of effectiveness:** `HYPOTHESIS`, not established causal fact.

### A-06 — Physical-coherence QC is part of the target

The prompt explicitly asks for natural anatomy, physical contact, perspective, light interaction, shadows and authentic texture, then names synthetic/plastic failure modes.

**Assessment:** the requested output quality is operationally legible and can later be translated into QC dimensions.

---

## 3. Authority overlaps and internal tensions

### T-01 — `@BASE` “overall styling” overlaps `@MODEL_ID` head/hair authority

`@BASE` owns “overall styling”, while `@MODEL_ID` owns hairline and hairstyle.

This is resolvable by the later strict-priority sentence, but the earlier wording still gives `@BASE` an unnecessarily broad domain.

**Risk:** if hairstyle differs between BASE and MODEL_ID, the contract contains two competing cues before the priority rule resolves them.

**Candidate correction later:** bound BASE styling to **garment/accessory/footwear styling excluding face, hair and head identity**.

### T-02 — Skin authority is incomplete outside the face/head

`@MODEL_ID` explicitly owns skin tone, but only inside a face/head identity paragraph. `@BASE` owns full-body appearance.

**UNKNOWN:** which source should govern visible neck, hands, legs or other exposed skin when references differ.

**Risk:** face identity may be correct while body skin continuity drifts.

### T-03 — “garment silhouette” as fixed conflicts with free pose/action

The visible silhouette of a garment changes with pose, body articulation, camera angle and fabric deformation. The invariant is more plausibly the garment’s **design/cut/proportional fit characteristics**, not the exact image-plane silhouette.

**Risk:** a literal reading can conflict with CURRENT_SHOT when pose changes substantially.

### T-04 — “fabric behavior” is underdefined

Fabric behavior should change physically with gravity, pose, contact and movement. What should remain stable is material character and plausible drape response, not identical folds.

**Risk:** “preserve fabric behavior” may be read either as useful material continuity or as an impossible visual lock.

### T-05 — Continuous photoshoot vs freely variable lighting direction

The top-level premise is a continuous on-location photoshoot, but CURRENT_SHOT may freely change “lighting direction”. If continuity implies the same time/weather/ambient conditions, arbitrary lighting direction can contradict the world premise and `@LOCATION` appearance.

**UNKNOWN:** whether illumination/time-of-day is intended to be a series invariant or a shot variable.

This is one of the most consequential unresolved contract questions.

### T-06 — LOCATION color fidelity vs lighting variation

`@LOCATION` owns colors, while CURRENT_SHOT may alter lighting direction and emphasis. Observed colors legitimately change under illumination.

**Candidate semantic distinction:** preserve **material/base color identity**, while allowing physically coherent photometric appearance to change.

### T-07 — “photographic decision” is too narrow for CURRENT_SHOT’s actual scope

CURRENT_SHOT also controls subject action, expression and exact physical position in the location. Those are not merely camera decisions.

**Assessment:** terminology mismatch rather than direct contradiction.

**Candidate term:** `shot-specific state` or `shot specification`.

---

## 4. Underspecified conflict handling

### U-01 — No explicit fallback when CURRENT_SHOT conflicts with fixed state

The prompt says variables may change only while fixed state remains consistent, but does not specify what to do when the requested shot cannot satisfy both.

**Candidate rule for testing:** if a CURRENT_SHOT request conflicts with fixed identity/outfit/location, fixed state wins and the shot request should be approximated rather than solved by redesign/drift.

### U-02 — Unseen location geometry

`@LOCATION` allows different plausible positions and viewpoints, but the source may not contain enough information to define unseen parts of the environment.

**Risk:** the model must extrapolate or invent geometry while simultaneously being told not to redesign the location.

**Needed evidence field:** number/coverage of location references and whether successful shots remain within visually supported geometry.

### U-03 — Internal conflicts inside multi-image `@MODEL_ID`

`@MODEL_ID` is described as identity from different viewing angles, but the prompt does not state what happens if those images differ in hairstyle, expression, age appearance, retouching or lighting.

**Risk:** the alias can hide internal reference disagreement.

### U-04 — Fine garment identity is not enumerated

The contract names garment construction, fit and fabric behavior but does not enumerate critical SKU micro-invariants such as logo geometry/placement, seams, zipper/hardware, trims or panel lines.

This may be a deliberate complexity reduction and is **not automatically a defect**. Its adequacy depends on what information is actually visible in `@BASE` and how much SKU fidelity the task requires.

**Experiment question:** does enumerating only genuinely critical micro-invariants improve fidelity or create instruction overload/conflict?

---

## 5. Rendering-language tensions

### R-01 — “high-end fashion photograph” can semantically pull toward idealization

The prompt separately forbids beautification and synthetic/plastic skin. These constraints are compatible in intent but can pull in different stylistic directions.

**Hypothesis:** replacing prestige language with a more specific photographic target may reduce unwanted polishing while retaining professional quality. Needs testing; not assumed.

### R-02 — “strong optical detail” vs “no AI-enhancement texture”

These phrases target different goals but can overlap semantically around sharpening/microcontrast.

**Risk:** excessive local detail may resemble the very enhancement texture being prohibited.

**Candidate refinement:** define detail as **natural lens-resolved texture without oversharpening, haloing or synthetic microcontrast**.

### R-03 — Negative block mixes independent failure classes

The final `No ...` sentence combines compositing, skin, fabric, wardrobe, redesign and identity failures.

**Assessment:** logically valid, but later QC should score these independently rather than treating the negative block as one success/failure dimension.

---

## 6. What should not be changed prematurely

The following are currently **valuable hypotheses/patterns** and should not be removed merely for brevity:
- the common-world “same continuous photoshoot” premise;
- separate authority roles for person/body-outfit/location;
- explicit statement that BASE pose/crop/background are not locked;
- fixed MASTER + variable CURRENT_SHOT separation;
- explicit source priority;
- physical-coherence and anti-synthetic QC language.

The prompt should not be optimized by generic shortening before evidence shows which clauses are redundant or harmful.

---

## 7. Highest-value questions for P2/P5

1. **Authority test:** when BASE face conflicts mildly with MODEL_ID, does MODEL_ID reliably dominate identity?
2. **Variable-load test:** how many simultaneous CURRENT_SHOT changes can be introduced before identity/outfit/location fidelity drops?
3. **Lighting-continuity test:** does allowing lighting direction to vary break continuous-location realism more often than keeping ambient illumination stable?
4. **Location-support test:** do failures increase when CURRENT_SHOT requests viewpoints not directly supported by `@LOCATION`?
5. **Garment-invariant test:** is BASE alone sufficient for SKU micro-details, or does a short explicit invariant list improve them?
6. **Wording test:** does `same continuous photoshoot` + state/authority framing outperform a matched monolithic or imperative transfer prompt under identical refs/settings?
7. **Rendering-language test:** does “high-end / strong optical detail” increase oversmoothing/AI-enhancement artifacts relative to a more literal natural-capture target?

---

## 8. Current assessment

### Established from the artifact

The MASTER has a coherent architecture: persistent world state, role-separated references, explicit priority, explicit non-locked source attributes, separate shot-specific variables, and output-quality constraints.

### Main structural weakness

The largest issue is **not overall architecture** but incomplete boundary precision. Several concepts span more than one authority domain or combine invariant and variable properties:
- styling/hair;
- face skin vs body skin;
- garment silhouette vs pose;
- fabric behavior vs dynamic drape;
- location color vs lighting;
- continuous-session premise vs variable lighting direction.

### Current inference

The prompt is a materially stronger candidate than the deprecated mandatory staged-lock architecture because it represents continuity as a shared-state problem rather than requiring repeated intermediate resynthesis. This is an analytical judgment about contract design, **not evidence that the model causally performs better because of this architecture**.

### Promotion status

Do **not** promote to `OPERATIONAL_RULE` yet. Preserve as a high-priority candidate and collect matched successful/failed CURRENT_SHOT cases before rewriting it or designing controlled comparisons.
