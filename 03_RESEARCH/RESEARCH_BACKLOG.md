# RESEARCH_BACKLOG

## RQ-000 — Magnific Spaces binding foundation — ACTIVE P2 blocker
Before prompt-quality experiments, what are the exact current semantics of Text nodes, dynamic `@mentions`, node names, Page/Space scope, duplication/relinking, visual Reference inputs, and Nano Banana Pro feature tags in the user's Magnific Spaces surface?

Current subquestions:
- does a resolved Text `@mention` persist through source rename?
- are duplicate node names allowed and how are mention candidates disambiguated?
- what happens after delete/recreate with the same name?
- when linked nodes are duplicated/copied, do bindings relink to duplicates or stay on originals?
- can `@mentions` see nodes across Pages even though port connections cannot?
- can `@mentions` see nodes across Spaces?
- after whole-Space duplication, are mentions self-contained in the duplicate?
- how is rich Text serialized into the Image Generator prompt?
- is an image-node `@mention` equivalent to an image connected through the generator `Reference` input?
- what exact `Reference Images` maximum and model features does Nano Banana Pro show in the user's current Spaces model tooltip?

Foundation record: `03_RESEARCH/MAGNIFIC_SPACES_FOUNDATION_TEXT_REFERENCES_IMAGE_GENERATOR.md`.

This narrow investigation is authorized by `DEC-20260826-001` as blocker resolution during P2. It does not make P3 generally active.

## RQ-001 — Current Magnific Spaces surface
What nodes, reference behaviors, limits, generation counts, routing semantics and current UI controls exist in Magnific Spaces, with exact surface/account scope?

Near-term deep scope is intentionally limited to:
- Text;
- media/Creation references;
- Image Generator;
- Nano Banana Pro feature tags/settings.

Assistant, Upscaler, Video Generator, List and other nodes remain orientation-only until researched sequentially.

## RQ-002 — Nano Banana Pro reference semantics
What is officially documented about number/roles of references, preservation, identity consistency and edit/generate behavior, while keeping Magnific Spaces, standalone Magnific Image Generator, Magnific API and Google surfaces distinct?

### Current bounded findings — 2026-08-26
- Google identifies `gemini-3-pro-image` as Nano Banana Pro and positions it for professional asset production/high-fidelity product mockups.
- Google documents up to 14 total image references for Gemini 3 image models and separately lists Gemini 3 Pro Image with up to 6 object images for high-fidelity inclusion, up to 5 character images, and up to 3 style references; the same guide's limitation text says 5 images with high fidelity, creating an internal documentation ambiguity.
- Google demonstrates explicit ordinal role wording (`first image`, `second image`) in a garment+person fashion composition example.
- Google Nano Banana Pro prompting guidance explicitly recommends defining the role of each uploaded reference.
- Google multimodal guidance recommends indexing multiple images (`Image 1`, `Image 2`, etc.) when referring to them later and recommends clear, non-blurry, high-resolution images.
- Google states higher media resolution improves recognition of small/intricate details; this control is not documented as exposed in Magnific Spaces.
- Gemini 3 Pro Image model specs treat each input image as an individual image input (560 input image tokens per image at the Google model surface).
- This model/API evidence does not establish Magnific Spaces physical Reference ordering or role metadata.
- Magnific standalone advertises up to 14, Magnific API caps `reference_images` at 3, Magnific vendor guidance recommends no more than 3, and Spaces exact cap remains account-tooltip-specific.

**Status:** unresolved for exact Spaces optimum/order; experiments required.

## RQ-003 — Prompt framing
Does evidence support a practical distinction between imperative operation framing and target-state/relational description for reference-conditioned tasks?

Current product-specific subquestion: compact preserve/change-only wording vs explicit critical-invariant wording vs targeted anti-redesign clauses. Planned `EXP-20260826-006`.

## RQ-004 — Sequential degradation
What evidence exists for degradation across repeated generative edits/resynthesis, and what variables confound the user's observed “plastic” effect?

## RQ-005 — Trusted anchors and branching
When does branching from a trusted source outperform linear reuse of generated outputs?

## RQ-006 — Apparel SKU fidelity — ACTIVE PRODUCT-FIRST TRACK
Which visual/reference/prompt practices best preserve construction, material, color/pattern, seams, fit and other product-defining details without redesign?

### Current evidence maps
- `03_RESEARCH/NANO_BANANA_PRO_APPAREL_SKU_FIDELITY_20260826.md`
- `03_RESEARCH/NANO_BANANA_PRO_PRODUCT_REFERENCE_PRESENTATION_20260826.md`

Current bounded conclusions:
- physical Image Generator `Reference` remains the documented Spaces visual-guidance mechanism;
- model-level Google evidence supports separate garment/person inputs and detailed critical-feature preservation prompting;
- Google explicitly supports semantic role assignment per uploaded image and indexed image references in multimodal prompts;
- alternate product views and close-ups are supported as truth-documentation methods, not yet as proven Nano Banana Pro optimum inputs;
- separate clear high-resolution product refs with explicit role assignment are currently the strongest **hypothesis-to-test** for critical SKU truth;
- no official Google/Magnific source reviewed establishes a dense garment contact sheet as the preferred fidelity representation;
- a contact sheet remains one image input at the model interface and therefore creates a plausible small-detail/salience risk; this is INFERENCE, not a proven failure mode;
- embedded labels inside a contact sheet are not officially established as beneficial; prompt-side image labels have stronger direct evidence;
- multi-view garment research supports complementary topology/seam information across views, but cannot set a Nano Banana Pro view count;
- VTON research supports separating garment identity/detail preservation, garment shape and pose-dependent deformation in QC;
- fit/drape must be separated from exact fold copying because deformation depends on body/pose;
- fixed optimum reference count remains UNKNOWN;
- resolved image mentions vs physical Reference remains experiment-required;
- physical Reference order in Spaces remains UNKNOWN.

### Planned controlled experiments
- `EXP-20260826-004_PRODUCT_TRUTH_REFERENCE_PACK_PLAN.md` — product reference roles and marginal pack-size/conflict;
- `EXP-20260826-007_SEPARATE_REFERENCES_VS_CONTACT_SHEET_PLAN.md` — separate product refs vs same-information contact sheet (+ optional embedded labels);
- `EXP-20260826-003_IMAGE_MENTION_VS_REFERENCE_PORT_PLAN.md` — Reference only vs Reference + resolved image mentions;
- `EXP-20260826-005_REFERENCE_ORDER_SENSITIVITY_PLAN.md` — physical Reference order;
- `EXP-20260826-006_PRODUCT_PRESERVATION_PROMPT_CONTRACT_PLAN.md` — compact vs explicit critical-invariant preservation contract.

Primary QC:
- `04_EXPERIMENTS/PRODUCT_FIRST_APPAREL_QC_V0_1.md`.

### Immediate blockers before generation
- actual authoritative trousers/SKU refs and truth manifest;
- current Nano Banana Pro Spaces tooltip/inspector settings and exact Reference cap.

## RQ-007 — Photography continuity
How should lens/light/capture continuity be represented without unnecessarily locking pose/background?

Each RQ must end in one of: supported claim / bounded working rule / unresolved conflict / experiment required.

---

## P1 legacy-derived refresh routing

These targets come from `08_MIGRATION/CLAIM_LEVEL_AUDIT.md`. They are not current facts; they are claims that require fresh verification or explicit UNKNOWN status.

### Route to RQ-001 — exact Magnific Spaces surface
Verify with current official Magnific sources and exact-surface distinction:
- current node names and behavior in the relevant Spaces surface;
- Image Generator input/output connector semantics;
- actual controls exposed for Nano Banana Pro in Spaces;
- output/generation-count ranges by selected model;
- current resolution and reference feature tags;
- account/plan/rollout caveats where official docs distinguish them.

Legacy claim IDs: NBP-002, NBP-003, NBP-004, NBP-005, NBP-006, NBP-018, NBP-019, NBP-022.

### Route to RQ-002 — Nano Banana Pro refs and model/surface semantics
Verify:
- current Nano Banana Pro availability and exact naming in Magnific Spaces;
- documented generation/edit capabilities and identity/reference claims;
- hard ref caps by exact Magnific surface if documented;
- vendor recommendations such as “no more than 3 refs,” preserving recommendation vs hard-limit status;
- what Google guidance applies to the underlying/current model and what cannot be transferred to Magnific Spaces behavior;
- multi-image role mapping guidance and preservation wording.

Current known cross-surface example requiring strict separation:
- public Magnific product/Image Generator presentation: up to 14 references for Nano Banana Pro;
- Magnific API: maximum 3 `reference_images`;
- official Magnific use-case article: recommendation to use no more than 3 for best results;
- Google model-level docs: up to 14 total, with ambiguous 5-vs-6 high-fidelity wording/categories;
- exact Magnific Spaces Nano Banana Pro max: still UNKNOWN pending current model-selector feature tag.

Legacy claim IDs: NBP-001, NBP-008, NBP-009, NBP-011, NBP-016, NBP-022.

### Route to RQ-006 — apparel SKU fidelity evidence
Investigate evidence for, without presuming a fixed optimum:
- structured/role-separated truth refs vs undifferentiated collage/reference pack;
- separate images vs one contact sheet containing the same truth;
- clean vs annotated references;
- prompt-side labels vs embedded image labels;
- detail crops and which fidelity dimensions they help preserve;
- explicit preserve/change-only/anti-redesign language;
- single dominant change vs multiple simultaneous transformations;
- whether reference count has a task-specific sweet spot in the exact stack;
- product truth manifest and critical invariant weighting;
- conditional QC for pockets, seams/panels/stitching, waistband/closures/hardware, material, fit and other verified SKU-defining details.

Current next step is controlled testing from the evidence maps, not speculative MASTER rewriting.

Legacy claim IDs: POL-009, NBP-010, NBP-012, NBP-017, NBP-020, REF-001, REF-002, REF-003, REF-008.

### Route to RQ-007 — photography continuity and physical-photography scope
Separate established physical-camera principles from prompt conventions and generative-model behavior. Verify/support:
- perspective distortion and camera-distance/focal-length relationships;
- bounded apparel-photo lens heuristics rather than universal numeric rules;
- soft/diffused vs directional lighting guidance by fabric/shot role;
- consistent camera height/light across truthful comparison sets;
- functional roles of front/side/back/three-quarter/detail views;
- when pose/occlusion rules are evidence-backed vs synthesis.

Legacy claim IDs: APP-001 through APP-009, APP-012.

### Deferred outside current scope unless a target marketplace/channel is specified
Do **not** refresh Google Merchant Center, Etsy, CTR/CVR, gallery-order, or marketplace-compliance claims merely because they exist in legacy file `11`. If a concrete target marketplace/channel is later specified, create a scoped research item and refresh the exact applicable platform requirements then.

Legacy claim IDs: MKT-001 through MKT-008.
