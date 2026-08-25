# RESEARCH_BACKLOG

## RQ-001 — Current Freepik Spaces surface
What nodes, reference behaviors, limits, generation counts, routing semantics and terminal/non-terminal behaviors exist now?

## RQ-002 — Nano Banana Pro reference semantics
What is officially documented about number/roles of references, preservation, identity consistency and edit/generate behavior?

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

These targets come from `08_MIGRATION/CLAIM_LEVEL_AUDIT.md`. They are not current facts; they are claims that require fresh P3 verification or explicit UNKNOWN status.

### Route to RQ-001 — exact Freepik Spaces surface
Verify with current official Freepik sources and exact-surface distinction:
- whether Spaces is still node-based in the relevant current surface and what persistence/branching semantics are documented;
- current image-related node names and availability;
- Image Generator input/output connector semantics;
- whether Image Editor is terminal/non-terminal in the current workflow surface;
- actual controls exposed for Nano Banana Pro in Spaces (aspect ratio, resolution, generation count, seed, Smart Prompt, Negative Prompt, Color Palette, Guidance Scale, or replacements);
- current output/generation-count ranges by surface;
- current resolution and upscale surfaces/modes;
- account/plan/rollout caveats where official docs distinguish them.

Legacy claim IDs: NBP-002, NBP-003, NBP-004, NBP-005, NBP-006, NBP-018, NBP-019, NBP-022.

### Route to RQ-002 — Nano Banana Pro refs and model/surface semantics
Verify:
- current Nano Banana Pro availability and exact naming in Freepik;
- documented generation/edit capabilities and identity/reference claims;
- hard ref caps by Freepik surface if documented;
- any vendor recommendation such as “no more than 3 refs,” preserving its status as recommendation rather than hard limit;
- whether Freepik docs say ref limits depend on model;
- what Google guidance applies to the underlying/current model and what cannot be transferred to Freepik surface behavior;
- multi-image role mapping guidance and preservation wording;
- interoperability with style/object/character/direct refs if relevant to current UI.

Legacy claim IDs: NBP-001, NBP-008, NBP-009, NBP-011, NBP-016, NBP-022.

### Route to RQ-006 — apparel SKU fidelity evidence
Investigate evidence for, without presuming a fixed optimum:
- structured/role-separated truth refs vs undifferentiated collage/reference pack;
- clean vs annotated references;
- detail crops and which fidelity dimensions they help preserve;
- explicit `preserve exactly` / `change only` / anti-redesign language;
- single dominant change vs multiple simultaneous transformations;
- whether reference count has a task-specific sweet spot in the exact stack;
- candidate QC dimensions: logo, seam, hardware, fabric/melange, trim, cuffs/hem, hood volume, fit/taper.

Legacy claim IDs: POL-009, NBP-010, NBP-012, NBP-017, NBP-020, REF-001, REF-002, REF-003, REF-008.

### Route to RQ-007 — photography continuity and physical-photography scope
Separate established physical-camera principles from prompt conventions and generative-model behavior. Verify/support:
- perspective distortion and camera-distance/focal-length relationships;
- what can legitimately be said about 50–85 mm FF-equivalent as a bounded apparel-photo heuristic rather than universal rule;
- soft/diffused vs directional lighting guidance by fabric/shot role;
- consistent camera height/light across truthful comparison sets;
- functional roles of front/side/back/three-quarter/detail views;
- when pose/occlusion rules are evidence-backed vs synthesis.

Legacy claim IDs: APP-001 through APP-009, APP-012.

### Deferred outside current P3 scope unless a target marketplace/channel is specified
Do **not** refresh Google Merchant Center, Etsy, CTR/CVR, gallery-order, or marketplace-compliance claims merely because they exist in legacy file `11`. If a concrete target marketplace/channel is later specified, create a scoped research item and refresh the exact applicable platform requirements then.

Legacy claim IDs: MKT-001 through MKT-008.
