# CHARACTER ANCHOR PIPELINE — OFFICIAL NANO BANANA PRO ALIGNMENT

**Date:** 2026-08-27
**Status:** research synthesis; not an OPERATIONAL_RULE
**Scope:** Nano Banana Pro / Gemini 3 Pro Image guidance applied to the proposed Banan character-anchor workflow. Exact Magnific Spaces serialization and model-specific runtime behavior remain separate empirical questions.

## Question
Assess four proposed prompt blocks:
A. existing CHARACTER_IDENTITY_ANCHOR -> CHARACTER_FACE_ANCHOR;
B. new CHARACTER_BRIEF -> CHARACTER_FACE_ANCHOR;
C. CHARACTER_FACE_ANCHOR + CHARACTER_BRIEF -> CHARACTER_IDENTITY_ANCHOR;
D. reusable CHARACTER authority block for ordinary shot generation.

## Functional goals of the proposed system

### A — existing person -> face anchor
- distill a full-body/multi-view identity source into a face-focused reusable authority;
- synthesize all visible source views into one coherent identity;
- normalize face coverage into front / ~45° / true profile;
- improve visibility of facial identity details for later generations;
- remove incidental source packaging from future semantic authority.

Risk: if the source full-body anchor does not contain enough facial information, the generated close views necessarily synthesize underdetermined details; they cannot recover exact unseen facial truth.

### B — new character brief -> face anchor
- instantiate one specific visual face/head identity from a textual brief before body construction;
- create multi-view face coverage while keeping one person invariant;
- make the accepted face anchor the later face/head authority.

This is identity creation, not preservation of an external pre-existing identity unless the brief itself links to visual sources.

### C — accepted face anchor + body brief -> full-body identity anchor
- bind exact face/head identity to stable body morphology;
- obtain complementary full-body views for morphology/proportion reference;
- standardize neutral stance, preparation clothing, background and camera to reduce incidental variation;
- make face authority and body authority separable in later production.

### D — ordinary production authority block
- assign explicit semantic roles to face vs body references;
- define conflict resolution between references;
- mark triptych/background/preparation clothing as packaging rather than target content;
- preserve persistent character truth while allowing current-shot pose, clothing, environment, camera, composition and lighting to vary.

## Official-source comparison

### Strongly aligned

1. **Explicit reference roles.** Google Nano Banana Pro prompting guidance recommends clearly defining the role of each uploaded reference image. D's face-vs-body authority split is directly aligned in principle. A/C also state reference purpose explicitly.

2. **Character consistency across new views and scenes.** Google positions Nano Banana Pro as capable of maintaining character resemblance across changed scenes, outfits, angles and distances, while explicitly warning consistency is not perfect. The workflow's persistent-identity objective is therefore model-aligned but must remain QC-gated.

3. **High-fidelity preservation instructions.** Google recommends describing critical details such as a face in detail and explicitly instructing that protected features remain unchanged. A/C/D's preservation language is aligned with this pattern.

4. **Specific composition/camera/lighting.** Google recommends precise subject/composition/action/location/style plus camera, lighting and format controls for professional results. The prompts' explicit front/~45°/profile geometry, studio background and neutral lighting are aligned.

5. **Context and intent.** Google recommends stating image purpose/context. The workflow has a clear artifact purpose (identity reference / body reference), though the runtime prompts could state that purpose more compactly.

### Partially aligned / project-specific engineering

1. **Triptych as canonical packaging.** Google demonstrates multi-panel outputs and supports multi-image composition, but does not recommend a front/three-quarter/profile triptych as the canonical character-reference format. This remains a Banan representation hypothesis.

2. **One-shot multi-view normalization.** Google's image-generation documentation specifically recommends iterative generation for 360° character views: request different angles iteratively and include previously generated images in subsequent prompts; for complex poses, add a pose reference. Therefore one-shot triptychs A/B/C are not the officially recommended method for maximizing view-to-view consistency. They may still be operationally superior in Magnific Spaces if experiments prove it.

3. **Face-anchor-first hierarchy.** Google supports explicit roles and preservation but does not prescribe a face-anchor-first -> body-anchor staging architecture. This is a Banan workflow design, not an external fact.

4. **Authority conflict policy.** D's explicit conflict resolution (face source wins face; body source wins morphology) is consistent with Google's reference-role guidance, but the exact precedence policy is Banan-specific and not documented as model behavior.

### Misaligned with current Google prompting preference / candidate for simplification

1. **Large negative lists.** Google best practices recommend semantic desired-state prompting instead of relying on negative prompts. Repeated `No CGI / No 3D / No illustration / ...` and long `No text / labels / ...` blocks are not the style Google recommends. Prefer a positive target such as `photorealistic studio photograph of a real human; clean unlabeled seamless background` and retain only empirically necessary exclusions.

2. **Heavy repetition of identity invariants.** Google recommends specificity, but not redundant restatement. Repetition may be useful only if our exact-stack experiments show benefit. Under Banan's runtime doctrine this should be treated as an experiment variable, not assumed control.

3. **Absolute wording such as `exact same`, `preserve exactly`, `must` does not create a guarantee.** Google explicitly notes that character consistency and fine-detail fidelity can still fail. Such wording is a useful target constraint, not a deterministic lock.

## Important official limitation relevant to A
Google DeepMind notes that Gemini 3 Pro Image can struggle with **small faces and fine details**. Therefore deriving a face anchor from a full-body triptych can be information-limited. If the face is small in `@CHARACTER_IDENTITY_ANCHOR`, a new close portrait may look coherent but can contain invented facial details. For an existing real/accepted character, the strongest face source should therefore be preferred when available rather than assuming full-body -> close-up reconstruction is lossless.

## Magnific Spaces boundary
Official Magnific Spaces docs say references are visual guides rather than strict templates and that the reference limit varies by selected model. Magnific's general Nano Banana Pro article recommends no more than three image references for best results, but this is vendor guidance for its Image Generator, not a hard Spaces rule and not proof of an optimum for this character workflow. Google API/model-family limits and behavior must not be copied directly into Magnific Spaces without exact-surface validation.

## Assessment by block

| Block | Alignment | Main strength | Main unresolved issue |
|---|---|---|---|
| A existing -> face | Medium | explicit identity preservation and normalized face coverage | source face may be too small; one-shot triptych is not Google's recommended 360 workflow |
| B brief -> face | High conceptually | establishes one visual identity before downstream reuse | triptych packaging and amount of repetition remain unvalidated |
| C face + brief -> body | High conceptually | clean semantic separation of face authority and body morphology | one-shot 3-view body panel vs iterative views needs exact-stack test |
| D production authority | Very high | explicit role assignment, conflict resolution, packaging exclusion, controlled variability | wording can likely be shortened without losing semantic contract; exact Spaces role-binding remains unproven |

## Most defensible conclusion
The architecture is substantially aligned with Google's **semantic recommendations**: explicit reference roles, precise desired subject/composition/camera, preservation of critical face details, and persistent character identity with controlled shot changes.

However, the architecture should not be described as "what Google recommends" in full. Three major components are Banan-specific hypotheses: **triptych canonical anchors, face-first staging, and the exact authority hierarchy**. The most material tension with official guidance is that Google recommends **iterative angle generation with previous outputs reused** for character 360 consistency, whereas A/B/C attempt to solve multi-view normalization in a single composite image.

For current production, D is the strongest and most directly supported component. B/C are rational candidate preparation stages. A has the largest information-fidelity risk when its only source is a full-body anchor with a small face.

## Official sources used
- OG-20260826-001 — Google AI for Developers, Nano Banana image generation / Gemini image generation documentation.
- OG-20260827-003 — Google official Nano Banana Pro prompting tips.
- OG-20260827-006 — Google DeepMind Gemini 3 Pro Image / Nano Banana Pro capability and limitation page/model material.
- OM-20260826-004 — Magnific Spaces Image nodes.
- OM-20260826-005 — Magnific Spaces image models & modes.
- OM-20260826-012 — Magnific Nano Banana Pro use-case guidance.
