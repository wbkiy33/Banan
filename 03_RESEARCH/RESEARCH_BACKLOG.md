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

## RQ-003 — Prompt framing
Does evidence support a practical distinction between imperative operation framing and target-state/relational description for reference-conditioned tasks?

## RQ-004 — Sequential degradation
What evidence exists for degradation across repeated generative edits/resynthesis, and what variables confound the user's observed “plastic” effect?

## RQ-005 — Trusted anchors and branching
When does branching from a trusted source outperform linear reuse of generated outputs?

## RQ-006 — Apparel SKU fidelity
Which visual/reference/prompt practices best preserve construction, material, color, logos, seams and fit?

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
- exact Magnific Spaces Nano Banana Pro max: still UNKNOWN pending current model-selector feature tag.

Legacy claim IDs: NBP-001, NBP-008, NBP-009, NBP-011, NBP-016, NBP-022.

### Route to RQ-006 — apparel SKU fidelity evidence
Investigate evidence for, without presuming a fixed optimum:
- structured/role-separated truth refs vs undifferentiated collage/reference pack;
- clean vs annotated references;
- detail crops and which fidelity dimensions they help preserve;
- explicit preserve/change-only/anti-redesign language;
- single dominant change vs multiple simultaneous transformations;
- whether reference count has a task-specific sweet spot in the exact stack;
- candidate QC dimensions: logo, seam, hardware, fabric/melange, trim, cuffs/hem, hood volume, fit/taper.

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
