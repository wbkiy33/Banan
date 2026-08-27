# PERSISTENT AUTHORITY ARTIFACT PREPARATION

**Status:** ACTIVE WORKING CANDIDATE; not an `OPERATIONAL_RULE`  
**Updated:** 2026-08-27  
**Scope:** SCHEME-002 / Magnific Spaces + Nano Banana Pro + apparel high-fidelity

## Purpose
For each persistent semantic authority, build the most accurate, least ambiguous canonical artifact that can carry that layer's truth into repeated generation.

Persistent authorities:
- PRODUCT;
- CHARACTER;
- ENVIRONMENT;
- SERIES STYLE.

The target is not the prettiest standalone image and not the maximum possible number of references. The target is the **maximum useful authority fidelity with minimum irrelevant/conflicting information**.

This preparation layer is upstream of runtime generation. A prepared authority artifact may itself be synthesized from temporary source references. After source-QC acceptance, the canonical prepared artifact becomes the preferred persistent authority; raw build packs remain provenance and are not automatically carried into every final generation.

## Systemic execution requirement
Reusable preparation must not depend on ad-hoc operator memory or on a particular chat being present.

For every recurring preparation step, the repository must own:
1. the accepted input type;
2. the semantic purpose of the step;
3. the reusable build contract;
4. the acceptance/QC gate;
5. the rule for compiling the current runtime prompt.

Case-specific data are inserted into that reusable contract. The operator must not invent a fresh preparation doctrine each time.

## Core artifact principle
For every persistent layer, separate:
1. **truth that the layer owns**;
2. **coverage needed to expose that truth**;
3. **incidental information that should be suppressed or declared non-authoritative**;
4. **QC criteria required before the artifact may be accepted as canonical**.

A semantic authority does not imply one physical node or one image. The minimum sufficient physical representation may be one image, a multi-view sheet, several complementary images, text metadata, or a combination.

More views/references are not automatically better. Add a view only when it closes a material information gap or fixes a measured failure. Every additional visual input also adds token load and possible incidental/conflicting evidence.

## Canonical artifact requirements — all persistent layers
A prepared authority artifact should maximize:
- **coverage** — all stable truth needed downstream is visible or otherwise unambiguously represented;
- **resolution/readability** — fidelity-critical features are large and clear enough to be represented reliably;
- **view complementarity** — multiple views add missing geometry/identity information rather than repeating the same evidence;
- **projection neutrality** — avoid perspective/camera distortion that falsely changes stable geometry;
- **incidental suppression** — minimize unrelated clothing, pose, background, lighting, styling or scene cues;
- **semantic purity** — the artifact should strongly express what this authority owns and weakly express unrelated dimensions;
- **internal consistency** — all views must depict the same underlying truth without contradictions;
- **downstream usability** — the artifact remains compact enough to use repeatedly without unnecessary multimodal complexity.

Canonical acceptance requires source-QC. A generated/prepared artifact is not authoritative merely because it looks plausible.

---

# CHARACTER authority preparation

## Authority owned
CHARACTER owns:
- exact person identity;
- face/head identity;
- hair identity;
- stable body morphology and proportions.

CHARACTER does **not** own:
- target product/SKU;
- current pose/action;
- camera/composition;
- environment;
- current lighting;
- series styling.

Any clothing, pose, background, lighting and camera visible in a CHARACTER preparation artifact are incidental unless explicitly promoted by another authority contract.

## CHARACTER source modes
There are two fundamental source modes.

### MODE A — NEW CHARACTER
Use when no accepted visual identity exists yet.

Input:
- `@CHARACTER_BRIEF` — semantic specification of stable person identity.

Process:
`@CHARACTER_BRIEF -> CHARACTER_IDENTITY_ANCHOR -> normalization -> canonical CHARACTER artifact(s) -> QC -> @FASHION_CHARACTER`

Critical distinction:
- `@CHARACTER_BRIEF` specifies a class of acceptable people;
- the accepted `CHARACTER_IDENTITY_ANCHOR` establishes one exact visual person from that possibility space.

Before an anchor is accepted, multiple generated outputs may all satisfy the brief while depicting different people. After anchor acceptance, that anchor becomes the visual identity truth for downstream normalization.

### MODE B — REFERENCE CHARACTER
Use when a real/existing person's visual identity already exists in source image(s).

Input:
- actual source reference image(s) of that person.

Process:
`REFERENCE SOURCE(S) -> normalization -> canonical CHARACTER artifact(s) -> QC -> @FASHION_CHARACTER`

Do **not** create a new identity anchor merely to restate an already existing person's identity unless a normalization step specifically requires one. A text brief may summarize the sources, but it does not supersede source-supported visual truth.

### Shared downstream contract
Both source modes converge into the same normalization/QC path. Do not maintain separate production definitions of CHARACTER for generated people and reference people.

---

## `@CHARACTER_BRIEF` extraction/specification contract

### Purpose
`@CHARACTER_BRIEF` contains only the stable semantic identity specification of a person. It is not a fashion prompt and not a description of a particular photograph.

### Allowed content
Only when supported/required:
- SEX / apparent AGE range;
- stable BODY build and reliable relative proportions;
- FACE / HEAD geometry;
- SKIN base tone and genuinely stable visible characteristics;
- HAIR color, length/cut, hairline and texture;
- FACIAL HAIR;
- a small set of genuinely distinctive stable identity features.

### Forbidden contamination
Do not include:
- current clothing or styling;
- pose, posture, gesture or action;
- gaze direction or transient expression;
- location/background;
- lighting;
- camera/lens/composition;
- aesthetic labels such as handsome, beautiful, fashion model, editorial, cinematic, luxury, photogenic, confident, intense;
- personality or social-type inference;
- guessed measurements or invisible anatomy.

### Evidence discipline
When deriving the brief from references:
1. include only directly visible or consistently supported stable features;
2. if a feature cannot be established confidently, omit it rather than guess;
3. do not infer absolute height without scale evidence;
4. do not invent precise measurements;
5. treat apparent color conservatively when lighting/white balance may distort it;
6. prefer the clearest, least distorted, least stylized source when references conflict;
7. if conflict remains unresolved, generalize or omit the feature rather than fabricate an average;
8. do not let clothing, perspective or pose masquerade as body morphology.

### Terminology and redundancy
- use physically/visually meaningful descriptive terminology;
- avoid vague hedging that adds no information;
- do not fill every field merely to complete a template;
- `DISTINCTIVE IDENTITY FEATURES` may only prioritize features already established elsewhere in the brief; it must not introduce new anatomical facts;
- retain a feature only if it materially helps identity or stable morphology.

### Canonical brief shape
Use only the sections that carry useful supported information:

```text
SEX / AGE
...

BODY
...

FACE / HEAD
...

SKIN
...

HAIR
...

FACIAL HAIR
...

DISTINCTIVE IDENTITY FEATURES
...
```

### Brief acceptance test
Before accepting `@CHARACTER_BRIEF`, verify:
- no unsupported detail;
- no false precision;
- no shot-state contamination;
- no clothing/style contamination;
- no aesthetic/personality labels;
- no internal contradiction;
- no feature introduced only in `DISTINCTIVE IDENTITY FEATURES`;
- no description caused primarily by camera, light, pose or clothing.

If a characteristic is uncertain, **absence is more accurate than a plausible guess**.

---

## NEW CHARACTER — reusable IDENTITY ANCHOR build contract

### Purpose
Create the first exact visual identity from an accepted `@CHARACTER_BRIEF`.

### Runtime compiler rule
For every NEW CHARACTER case, compile:

`RUNTIME PROMPT = accepted @CHARACTER_BRIEF + IDENTITY_ANCHOR_BUILD_CONTRACT`

The second term is the reusable contract below. It is not rewritten ad hoc for each person unless evidence shows a task-specific correction is required.

### IDENTITY_ANCHOR_BUILD_CONTRACT

**TASK**
- create one specific, coherent, photorealistic person matching the accepted `@CHARACTER_BRIEF`;
- generate one neutral full-body front identity anchor;
- purpose: establish exact visual identity and stable body morphology for later multi-view normalization.

**PRESENTATION**
- full body visible head-to-feet with clear margins;
- neutral upright technical standing state;
- weight distributed approximately symmetrically;
- arms relaxed and slightly separated from torso so body silhouette remains readable;
- feet approximately hip/pelvis width;
- head facing forward;
- neutral facial expression.

**PREPARATION CLOTHING**
- plain fitted matte short-sleeve top;
- plain fitted athletic shorts around mid-thigh;
- neutral mid-tone where practical;
- barefoot when body/leg proportion truth is needed;
- no accessories, logos, prints, pockets, decorative trims or fashion styling.

Preparation clothing is non-authoritative and exists only to expose morphology without nudity.

**CAPTURE CONDITIONS**
- plain neutral light-gray or equivalent neutral background;
- broad soft neutral illumination;
- natural skin/hair rendering;
- centered subject;
- perspective-neutral photographic geometry;
- sufficient camera distance to avoid wide-angle face/body distortion;
- no dramatic perspective, stylized grading, beauty-editorial treatment or environmental context.

**SUCCESS CRITERIA**
1. one distinctive internally coherent facial identity;
2. body morphology consistent with `@CHARACTER_BRIEF`;
3. realistic anatomy;
4. clear readable body silhouette;
5. natural non-stylized appearance;
6. no accidental fashion/location/style authority.

**FAIL CONDITIONS**
- generic or weakly specified identity;
- contradiction with accepted brief;
- distorted anatomy/proportions;
- heavy stylization/beautification;
- fashion styling or environmental contamination;
- pose/camera/light choices that obscure morphology.

### Anchor selection and promotion
Generate enough alternatives to choose an identity; exact generation count is surface/cost dependent and is not fixed here as a universal optimum.

Selection criterion is not attractiveness. Prefer the candidate with the strongest combination of:
- brief fidelity;
- distinctive coherent identity;
- natural anatomy;
- neutral reusable morphology evidence.

Only after explicit acceptance does the chosen image become `CHARACTER_IDENTITY_ANCHOR` visual truth.

Do not continue multi-view normalization from an unaccepted anchor.

---

## Preparation objective after identity is established
Create a compact visual representation that gives Nano Banana Pro enough complementary evidence to reconstruct the same person across changing pose, camera and clothing while minimizing unrelated fashion/scene cues.

The artifact should expose two distinct information scales:
1. **BODY MORPHOLOGY** — full-body proportion and volume truth;
2. **HEAD / IDENTITY** — facial/head/hair microgeometry and identity truth.

These are one semantic authority but may be represented by separate complementary visual inputs.

## Current strongest CHARACTER normalization candidate
**Candidate format:** two complementary multi-view artifacts.

### A. CHARACTER_BODY
Preferred candidate views:
- FRONT;
- 3/4;
- SIDE;
- BACK.

Purpose:
- FRONT — shoulder/hip relationship, limb proportions, torso/leg ratio, bilateral body silhouette;
- 3/4 — body depth, torso/pelvis transition, volumetric morphology;
- SIDE — sagittal body profile, chest/abdomen/pelvis projection, head/neck/body relation;
- BACK — back/shoulder width, rear torso/pelvis geometry, posterior leg shape and rear head/neck relation.

### B. CHARACTER_HEAD
Preferred candidate views:
- FRONT;
- 3/4;
- PROFILE;
- REAR 3/4 or BACK-OF-HEAD.

Purpose:
- FRONT — principal facial identity and symmetry;
- 3/4 — facial depth, cheek/jaw/nose geometry;
- PROFILE — nose/chin/jaw/forehead/cranial profile and ear placement;
- REAR 3/4 / BACK-OF-HEAD — occipital/head shape, rear hair silhouette, fade/hairline and head-neck transition.

`4 body + 4 head` is a **working engineering candidate**, not a validated universal optimum. The previous `3 body + 3 head` representation remains potentially sufficient for predominantly front/3/4 production. The added rear coverage is justified as a clear information-gap closure, but its exact production benefit must be validated in the exact stack.

## Clothing / body-visibility candidate
Do not seek nudity. For this task, the objective is morphology readability, not anatomical exposure.

Preferred candidate clothing:
- neutral fitted/compression short-sleeve top;
- neutral fitted athletic shorts around mid-thigh;
- no logos, prints, pockets, trims or strong texture where avoidable;
- matte fabric;
- no accessories;
- barefoot when foot/leg proportion truth is useful.

Prefer a neutral mid-tone garment over deep black when possible, because very dark clothing can suppress internal body-shape gradients and contour readability.

The base layer is **measurement clothing**, not CHARACTER styling. It exists only to reveal morphology while remaining non-authoritative for downstream wardrobe.

## Pose candidate for BODY capture
Use a neutral technical standing state rather than a fashion pose:
- upright neutral axial posture;
- weight distributed symmetrically;
- feet approximately pelvis/hip width;
- arms relaxed and slightly separated from the torso so waist/side contour remains visible;
- neutral head orientation appropriate to each requested view.

Avoid exaggerated posing and avoid a full T-pose by default. The goal is morphology visibility with weak pose contamination.

## Capture geometry candidate
Across BODY views:
- maintain consistent camera height;
- maintain consistent camera distance;
- maintain consistent subject scale;
- minimize wide-angle perspective distortion;
- use a relatively narrow/portrait-like field of view from sufficient distance;
- keep neutral background and broad soft illumination.

Across HEAD views:
- avoid close wide-angle facial distortion;
- maintain consistent head scale and camera geometry;
- preserve natural skin/hair texture without stylized retouching;
- use neutral expression unless expression itself is intentionally part of identity truth.

These are preparation-quality controls, not downstream SERIES STYLE.

## Text metadata
Text may supplement visual CHARACTER truth when it adds objective, unambiguous information that pixels do not reliably encode, for example known height.

Do not replace visual morphology with long subjective prose. Do not invent measurements or body classifications from appearance when they are not known.

## CHARACTER source-QC gate
Before accepting a prepared CHARACTER artifact as canonical, check independently:
1. same person identity across all views;
2. face/head geometry consistency;
3. hair identity and hairline consistency;
4. stable body proportions consistent across views;
5. no perspective-induced false morphology;
6. no material body-shape distortion caused by clothing;
7. no view contains contradictory identity/body information;
8. incidental clothing/pose/background/style is clearly non-authoritative;
9. sufficient rear coverage for intended downstream shot range, or explicit acceptance that rear truth is unknown/underconstrained;
10. resolution is sufficient for fidelity-critical face/hair/body boundaries.

A visually attractive prepared image that changes the person is a failed CHARACTER authority.

## Current CHARACTER physical representation recommendation
For repeated fashion synthesis, the current strongest candidate is:

`CHARACTER_BODY multi-view artifact + CHARACTER_HEAD multi-view artifact -> one semantic CHARACTER authority`

This does **not** mean two mandatory permanent nodes on every Spaces canvas. It means two complementary visual evidence scales are currently the preferred candidate representation when both are needed.

---

# PRODUCT authority preparation

**Objective fixed; detailed optimal artifact contract still under active work.**

The canonical PRODUCT artifact must maximize exact SKU truth while suppressing person/location/pose/style contamination. It must expose construction, distinctive design details, silhouette/fit invariants and material character sufficiently for downstream reconstruction.

Do not invent a universal view count or preparation format here until current product work and exact-stack evidence justify it. Current product-specific truth remains in the active case; reusable product preparation will be specified separately and linked here when stabilized.

---

# ENVIRONMENT authority preparation

**Objective fixed; detailed optimal artifact contract not yet established.**

The canonical ENVIRONMENT artifact must maximize location identity, architecture/material truth and stable spatial relationships while minimizing accidental ownership of current camera framing, person, product and shot-specific lighting.

Do not assume one panorama, one hero photo or a fixed number of views is universally optimal. Coverage geometry remains task/location dependent and experiment/research required.

---

# SERIES STYLE authority preparation

**Objective fixed; detailed optimal artifact contract not yet established.**

The canonical SERIES STYLE representation must maximize stable photographic-language information while avoiding accidental ownership of person, SKU, location geometry, current pose or exact current camera placement.

A separate visual style artifact is optional. If the style can be specified sufficiently through text or is already consistently carried by another trusted source, do not add a style image solely to satisfy the semantic architecture.

---

## Validation status
This file is a reusable active candidate. The general goal — maximize authority truth while minimizing incidental information — is architecture-level guidance. Specific preparation formats, including CHARACTER `4+4`, remain candidates until controlled exact-stack evidence establishes their benefit.

Relevant mechanics research:
- `03_RESEARCH/NANO_BANANA_PRO_MULTIMODAL_REFERENCE_MECHANICS_20260827.md`

Active semantic contract:
- `06_PATTERNS/active/FASHION_CONTROL_ARCHITECTURE_V0_2.md`

Current case truth:
- `cases/FASHION_CASE_001/CASE.md`
