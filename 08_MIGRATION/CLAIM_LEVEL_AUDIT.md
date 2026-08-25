# CLAIM_LEVEL_AUDIT — P1 legacy migration

**Status:** P1 audit complete for migrated legacy set  
**Audit date:** 2026-08-25  
**Scope:** all nine migrated files in `legacy/project_v2/` that can affect vNext behavior, knowledge, workflow, QC, source use, or runtime

## Audit method

This audit does not inherit legacy authority. A claim unit groups statements that have the same evidentiary consequence; purely illustrative examples and formatting details are covered by their parent claim unit rather than duplicated line-by-line.

Disposition vocabulary:
- **RETAIN** — preserve as durable context/evidence candidate, not automatic current rule;
- **REWRITE** — underlying intent may survive but must be expressed under vNext taxonomy/scope;
- **SPLIT** — file mixes evidence classes or claims that require different treatment;
- **DEPRECATE** — must not govern vNext;
- **ARCHIVE** — historical/provenance value only;
- **REFRESH** — freshness-sensitive external claim requiring P3 verification;
- **UNKNOWN** — insufficient evidence for current status.

No entry below is an `OPERATIONAL_RULE` unless separately promoted through `00_SYSTEM/AUTHORITY_AND_EVIDENCE.md`.

---

## `00_PROJECT_MAP.md`

### MAP-001 — Project scope is Freepik Spaces + Nano Banana Pro + apparel high-fidelity
- Legacy type: project decision/context.
- Disposition: **RETAIN** as historical scope context.
- vNext handling: current scope is independently established in `runtime/PROJECT_CARD.md`; legacy map is not authority.

### MAP-002 — SHOT and PIPE are mandatory top-level operating contours
- Legacy type: workflow architecture.
- Disposition: **REWRITE**.
- Rationale: useful routing distinction, but not a model fact and not required to remain the only decomposition.

### MAP-003 — Legacy files are authoritative owners of truth by module
- Legacy type: authority architecture.
- Disposition: **DEPRECATE**.
- Replacement: current authority/evidence model and `runtime/SOURCE_INDEX.md`.

### MAP-004 — Exact-apparel work must load a fixed legacy file bundle including `40_EXTERNAL_SOURCE_REGISTRY.md`
- Legacy type: mandatory context rule.
- Disposition: **DEPRECATE**.
- Rationale: violates current minimal-context router and depends on a missing legacy file.

### MAP-005 — Missing files named in the map existed with the described content
- Legacy type: implied existence/content claim.
- Disposition: **UNKNOWN**.
- Handling: filenames/roles are provenance only; actual content is not reconstructed.

**File disposition:** **ARCHIVE + structural provenance**.

---

## `02_POLICY.md`

### POL-001 — Legacy priority/authority order
- Legacy type: normative policy.
- Disposition: **DEPRECATE**.
- Replacement: current Project Instructions + `AUTHORITY_AND_EVIDENCE.md` + `WORKING_PROTOCOL.md`.

### POL-002 — Single-model/single-surface focus on Nano Banana Pro in Freepik
- Legacy type: scope policy.
- Disposition: **RETAIN** as historical support for current scope, not as authority.

### POL-003 — `ФАКТ / ПРЕДПОЛОЖЕНИЕ / НЕИЗВЕСТНО` is sufficient evidence taxonomy
- Legacy type: evidence policy.
- Disposition: **REWRITE**.
- Replacement: EXTERNAL_FACT / USER_OBSERVATION / EXPERIMENT_RESULT / INFERENCE / HYPOTHESIS / OPERATIONAL_RULE / UNKNOWN / DEPRECATED.

### POL-004 — SHOT and PIPE must never be mixed without explicit separation
- Legacy type: response/workflow rule.
- Disposition: **REWRITE** as optional routing convention.
- Rationale: useful for clarity but not an evidentiary or model constraint.

### POL-005 — `garment lock → mannequin fit → person transfer → location compose → QC` is mandatory/default
- Legacy type: operational rule presented without adequate promotion evidence.
- Disposition: **DEPRECATE** as current rule; retain only as **HYPOTHESIS / candidate workflow**.
- Related: `PRELIMINARY_CONTRADICTIONS.md` C-001.

### POL-006 — Specific internal-vs-external storage split is mandatory
- Legacy type: architecture policy.
- Disposition: **ARCHIVE / REWRITE**.
- Replacement: current repository persistence routing.

### POL-007 — External source is mandatory for every exact-SKU task, recurring pipeline, or high-error-cost task
- Legacy type: blocking rule.
- Disposition: **SPLIT / REWRITE**.
- Retain principle: do not invent missing SKU/platform/baseline facts.
- Deprecate blanket blocker: work may continue on bounded parts while unknowns remain explicitly UNKNOWN.

### POL-008 — Missing mannequin/platform/reference sources always block ordinary work
- Legacy type: blocking rule.
- Disposition: **REWRITE**.
- Rationale: only the dependent conclusion is blocked; unrelated work can continue.

### POL-009 — One general collage is insufficient for high-fidelity apparel; refs should be split into overview/hoodie/pants/details/fit
- Legacy type: workflow hypothesis.
- Disposition: **SPLIT**.
- Candidate retained: role-separated truth references may improve fidelity.
- Not retained as fact: fixed pack composition or universal insufficiency of a collage.
- Needs: P2/P5 exact-stack evidence; P3 supporting evidence.

### POL-010 — Triptych is useful for exploration but should yield to singles when detail suffers
- Legacy type: production heuristic.
- Disposition: **RETAIN** as candidate pattern, not universal rule.
- Empirical support required for exact task classes.

### POL-011 — Current Freepik/Nano Banana Pro functionality is freshness-sensitive and should be checked against official sources
- Legacy type: research hygiene rule.
- Disposition: **RETAIN**; already independently encoded in current protocols.

### POL-012 — Fixed default response package (`what / SHOT-or-PIPE / prompt / invariants / QC / next step`)
- Legacy type: output convention.
- Disposition: **ARCHIVE / REWRITE-AS-PATTERN**.

**File disposition:** **DEPRECATE as vNext authority; SPLIT useful principles into current governance/pattern candidates.**

---

## `03_PROJECT_BRIEF.md`

### BRF-001 — Project goal: exact apparel/SKU preservation in Freepik Spaces + Nano Banana Pro with reusable workflows
- Legacy type: project context.
- Disposition: **RETAIN** as historical context; current scope independently confirmed by runtime.

### BRF-002 — High-priority fidelity dimensions include color/melange, seams, hardware, logos, decorative elements, fit
- Legacy type: QC objective set.
- Disposition: **RETAIN** as candidate QC dimensions.
- Caveat: actual values/properties of any specific SKU remain UNKNOWN without SKU truth sources.

### BRF-003 — User production generation flow uses Spaces/Nano Banana Pro, often 3 images per run, and saves successful prompts/pipelines
- Legacy type: **USER_OBSERVATION** reported in project brief.
- Disposition: **RETAIN** as legacy-derived empirical evidence with `needs-retest` status.
- Extracted to `02_EMPIRICAL/USER_OBSERVATIONS.md`.

### BRF-004 — User fileflow uses download → triptych split via Droplet/Photoshop action → shortlist/raw folder → Photoshop → costume folder → Figma/final assembly
- Legacy type: **USER_OBSERVATION** reported in project brief.
- Disposition: **RETAIN** as legacy-derived empirical evidence with `needs-retest` status.
- Extracted to `02_EMPIRICAL/USER_OBSERVATIONS.md`.

### BRF-005 — A good result minimizes iterations/manual correction and is reusable/predictable
- Legacy type: project success criterion.
- Disposition: **RETAIN** as product/workflow objective, not measured performance fact.

### BRF-006 — Failure includes proceeding to person/location before garment lock, or using one general ref where detail crops are needed
- Legacy type: workflow rule embedded in defect criteria.
- Disposition: **SPLIT**.
- Retain: SKU-detail loss is a defect.
- Deprecate: fixed stage order and fixed ref-pack requirement as unvalidated causes/remedies.

**File disposition:** **RETAIN-AS-REFERENCE + EXTRACT empirical context; split workflow assumptions from observations.**

---

## `10_NANO_BANANA_MODEL_AND_PROMPTING.md`

### NBP-001 — Nano Banana Pro availability, positioning, strengths, identity consistency, structured control, generation/edit use in Freepik
- Legacy type: external/vendor claims.
- Disposition: **REFRESH** in P3 for exact current Freepik surface/model.
- Do not treat marketing positioning as measured superiority.

### NBP-002 — Spaces is node-based; workflows can branch/save/reuse; named image nodes/utilities are available
- Legacy type: external UI facts.
- Disposition: **REFRESH** in P3.
- Scope must distinguish current account/rollout and exact surface.

### NBP-003 — Image Generator input/output semantics and Image Editor terminal-node behavior
- Legacy type: external UI behavior.
- Disposition: **REFRESH** in P3.
- High impact because it affects workflow topology.

### NBP-004 — Spaces Generator exposes aspect ratio, resolution, generation count, seed, Smart Prompt, Negative Prompt, Color Palette, Guidance Scale
- Legacy type: external UI capability claim.
- Disposition: **REFRESH** in P3; verify model-specific visibility, not generic node docs only.

### NBP-005 — Standalone Generator supports 1–4 images while Spaces supports 1–10 generations
- Legacy type: surface-specific external fact/mismatch.
- Disposition: **REFRESH**.
- Retain principle: never transfer a limit across surfaces without verification.

### NBP-006 — 1K/2K/4K surfaces and Precision/Creative Upscaler behavior
- Legacy type: external capability/vendor positioning.
- Disposition: **REFRESH**.

### NBP-007 — Spaces node architecture itself justifies splitting fixed/variable prompts and reduces need for a monolithic prompt
- Legacy type: **INFERENCE**.
- Disposition: **RETAIN** as candidate design rationale, not fact about model performance.

### NBP-008 — Official advice says use no more than 3 image refs for better results; ref limit depends on model
- Legacy type: vendor recommendation + documented general constraint.
- Disposition: **REFRESH** and preserve distinction between recommendation, practical sweet spot, and hard cap.

### NBP-009 — Explicit role mapping and preserve-unchanged instructions in multi-image tasks are supported by Google guidance
- Legacy type: external guidance from adjacent surface.
- Disposition: **REFRESH / SPLIT**.
- Applicability to Freepik-hosted Nano Banana Pro is not automatic.

### NBP-010 — Overview/hoodie/pants/details/fit/person/location is the best apparel reference-role taxonomy
- Legacy type: **HYPOTHESIS / pattern**.
- Disposition: **RETAIN** as candidate pattern; no fixed optimal taxonomy established.

### NBP-011 — Hyper-specific, stepwise, iterative, camera/lens/lighting language and semantic negatives are recommended by Google
- Legacy type: external prompting guidance.
- Disposition: **REFRESH**; distinguish Google surface guidance from Freepik exact-stack evidence.

### NBP-012 — Prompt structure `Task → Stage → role mapping → Preserve → Change only → Camera/light/background → Output role → QC` is strongest for apparel
- Legacy type: **HYPOTHESIS / reusable pattern**.
- Disposition: **RETAIN** as candidate prompt contract; requires P5 comparison where consequential.

### NBP-013 — Edit-first is stronger for stable-base local fixes; generate-first for initial/exploratory work
- Legacy type: mixed capability fact + **INFERENCE**.
- Disposition: **SPLIT**.
- Refresh editor/generator capabilities in P3; evaluate routing as bounded heuristic.

### NBP-014 — Multi-step process is the base mode for high-fidelity apparel
- Legacy type: operational rule inferred from generic iterative guidance.
- Disposition: **DEPRECATE** as universal current rule; retain as hypothesis.

### NBP-015 — Recommended fixed stage split `garment lock → mannequin fit → person transfer → location → local fixes`
- Legacy type: strong hypothesis presented near rule level.
- Disposition: **DEPRECATE** as current rule; P2/P5 candidate.

### NBP-016 — Safe SHOT reference policy is 2–3 refs, up to 4 if UI allows
- Legacy type: operational rule without exact-stack validation.
- Disposition: **DEPRECATE** as current rule; P3/P5 required.

### NBP-017 — One dominant goal per step and avoid simultaneous SKU+person+pose+scene+style constraints
- Legacy type: heuristic/inference.
- Disposition: **RETAIN** as candidate decomposition heuristic, not causal law.

### NBP-018 — Reusable Spaces pipeline should be intake → fixed/variable text → generator → variations/branches → Precision upscale → near-final Image Editor
- Legacy type: designed workflow.
- Disposition: **REWRITE / HYPOTHESIS**; current node semantics must be refreshed first.

### NBP-019 — Exploration at 1K/2K, final at 2K/4K, Precision preferred for fidelity
- Legacy type: practical rule tied to UI/model/vendor claims.
- Disposition: **REFRESH / HYPOTHESIS**.

### NBP-020 — Listed apparel failure modes (logo/seam/melange/zipper/trim/cuff/fit/hood drift, over-stylization)
- Legacy type: domain failure candidates.
- Disposition: **RETAIN** as QC candidate set, not frequency claim.

### NBP-021 — Dirty refs, implicit ref roles, too many nuanced edits, long/small text, early editor placement are known failure risks
- Legacy type: mixed external claim + inference.
- Disposition: **SPLIT / REFRESH**.

### NBP-022 — Current unknowns: exact ref caps, cross-surface parity, controls, node availability, resolution, interoperability, pricing/credits, latency
- Legacy type: uncertainty inventory.
- Disposition: **RETAIN** where still unresolved; verify/retire in P3.

### NBP-023 — Correction logic: select stable winner → Precision upscale → local repair instead of regenerating full final
- Legacy type: operational heuristic.
- Disposition: **HYPOTHESIS**; important because repeated resynthesis may degrade outputs, but legacy file does not prove causality.

**File disposition:** **RESEARCH-LEGACY / SPLIT / REFRESH; no direct runtime authority.**

---

## `11_MARKETPLACE_VISUAL_CONVERSION_FRAMEWORK.md`

### MKT-001 — Platform-specific Google/Etsy image requirements and recommendations
- Legacy type: external platform facts.
- Disposition: **REFRESH-ON-DEMAND** only when a target marketplace/channel is specified.
- Rationale: current rebuild scope does not include unspecified marketplace compliance.

### MKT-002 — Baymard findings about human-model imagery, gallery thumbnails, image resolution/zoom
- Legacy type: external UX research.
- Disposition: **REFRESH-ON-DEMAND / RETAIN-AS-LEAD**.
- Must preserve study/task scope rather than generalize to all channels.

### MKT-003 — Peer-reviewed claims about high-modified images, authenticity/trust/purchase intention; own-size model photography/fit risk; product-focused vs style-focused presentation
- Legacy type: external research.
- Disposition: **RETAIN-AS-LEAD + REFRESH before use**.
- No direct CTR/CVR claim for this project follows.

### MKT-004 — Hero should prioritize clarity/product dominance; secondary frames should cover silhouette/fit/detail/texture/context
- Legacy type: synthesis/strong practice.
- Disposition: **RETAIN** as candidate commercial-presentation pattern, not universal rule.

### MKT-005 — Sportswear should default product-first rather than mood-first
- Legacy type: **INFERENCE / HYPOTHESIS**.
- Disposition: **RETAIN** only as testable candidate; not current rule.

### MKT-006 — Less-polished believable imagery can be better than hyper-polished suspicious imagery
- Legacy type: synthesis from authenticity research.
- Disposition: **REWRITE** as bounded trust hypothesis/QC principle.

### MKT-007 — Fixed hero/secondary/lifestyle roles and gallery QC package
- Legacy type: reusable pattern.
- Disposition: **RETAIN** as optional pattern candidate.

### MKT-008 — Claims of CTR/CVR/sales/returns uplift are invalid without project baseline
- Legacy type: evidence-discipline rule.
- Disposition: **RETAIN**; independently encoded in current non-assumptions.

**File disposition:** **SPLIT; archive research leads, retain bounded candidates, refresh marketplace facts only when target surface exists.**

---

## `12_APPAREL_VISUAL_DIRECTION_FRAMEWORK.md`

### APP-001 — Apparel e-commerce commonly uses multiple image roles (front/back/side/detail/on-model/lifestyle)
- Legacy type: external/professional-practice claim.
- Disposition: **REFRESH / RETAIN-AS-LEAD**.

### APP-002 — Human-model images are important for fit/length/drape interpretation
- Legacy type: UX research claim.
- Disposition: **REFRESH / RETAIN-AS-LEAD** with study scope.

### APP-003 — Truthful default is front + eye-level + even light + neutral background
- Legacy type: synthesis from professional sources.
- Disposition: **REWRITE** as bounded photography convention, not universal fact.

### APP-004 — Soft diffused controlled light is the apparel default
- Legacy type: professional-practice claim.
- Disposition: **REWRITE / RETAIN-AS-CANDIDATE**; depends on fabric and shot role.

### APP-005 — Safe optical zone is approximately 50–85 mm full-frame equivalent
- Legacy type: synthesis from secondary/professional sources.
- Disposition: **REWRITE** as bounded real-camera heuristic; not a universal model/prompt rule.
- P3 should distinguish physical-photography perspective facts from generative prompt effectiveness.

### APP-006 — Specific pose families are best for hoodie volume, sleeve/shoulder, waist/hip fit, leg taper, feature demonstration
- Legacy type: mostly **INFERENCE / HYPOTHESIS**.
- Disposition: **RETAIN** as candidate photo-direction patterns; no industry-law status.

### APP-007 — Front/side/back/45/detail each have defined functional roles
- Legacy type: professional-practice synthesis.
- Disposition: **RETAIN** as candidate shot-role framework.

### APP-008 — Wide angle, camera tilt, inconsistent camera height/focal length can distort apparent proportions
- Legacy type: general photography fact + application inference.
- Disposition: **RETAIN/REFRESH**; apply with physical-camera scope and avoid claiming exact generative-model behavior without testing.

### APP-009 — Material-specific lighting recommendations (soft/directional/backlight, avoid mixed light, preserve texture/seams)
- Legacy type: professional-practice guidance.
- Disposition: **REFRESH / REWRITE** as bounded photo-direction guidance.

### APP-010 — SHOT/PIPE rule packages and normalized slots are mandatory
- Legacy type: workflow pattern.
- Disposition: **RETAIN-AS-PATTERN / REWRITE**; no mandatory status.

### APP-011 — Lifestyle should only follow an already-existing truthful set
- Legacy type: operational sequencing rule.
- Disposition: **HYPOTHESIS**; not validated as universal workflow.

### APP-012 — Listed QC failures (occlusion, missing angles, distorted proportions, lighting that hides construction)
- Legacy type: QC candidate set.
- Disposition: **RETAIN** as bounded QC candidates.

**File disposition:** **RETAIN-CANDIDATES + REFRESH; separate physical-photography knowledge, e-commerce conventions, and generative prompting claims.**

---

## `13_OUTPUT_CONTRACTS_AND_TEMPLATES_v1.1_PROPOSED.md`

### OUT-001 — Every finished prompt solution must be one code block with Russian title/description, numbered refs, English prompt
- Legacy type: formatting convention.
- Disposition: **DEPRECATE as mandatory rule / RETAIN as optional pattern**.

### OUT-002 — Every prompt must contain fixed blocks (`Task`, `Stage`, refs, `Preserve exactly`, `Change only`, `Do not`, camera/light/background/output/failure)
- Legacy type: prompt template.
- Disposition: **RETAIN as candidate contract**, not model fact.

### OUT-003 — Canonical aliases `@OVERVIEW`, `@HOODIE`, `@PANTS`, `@DETAILS`, `@COLOR`, `@FIT` are mandatory
- Legacy type: usability convention.
- Disposition: **DEPRECATE as mandatory / RETAIN as pattern candidate**.

### OUT-004 — Audit and marketplace package structures
- Legacy type: response template.
- Disposition: **ARCHIVE / RETAIN-AS-PATTERN** when useful.

**File disposition:** **REWRITE-AS-PATTERN-CONTRACT; no authority over model behavior.**

---

## `14_FREEPIK_SPACES_WORKFLOW_FRAMEWORK_v1.1_PROPOSED.md`

### SP-001 — Proposed pipeline S0–S8 and N00–N16 is the real reproducible user workflow
- Legacy type: designed workflow presented as operational architecture.
- Disposition: **SPLIT**.
- Retain observed fileflow only where separately evidenced by `03_PROJECT_BRIEF.md`.
- Treat stage/node architecture as **HYPOTHESIS / pattern**, not observation.

### SP-002 — Fixed lock order is mandatory; only approved output advances
- Legacy type: operational rule.
- Disposition: **DEPRECATE** as universal current rule.

### SP-003 — Lock-critical stages should use single output; triptych only for exploration
- Legacy type: workflow heuristic.
- Disposition: **HYPOTHESIS**; P2/P5 evidence required.

### SP-004 — Every node must declare role/inputs/output/fixed/variables/QC
- Legacy type: workflow documentation convention.
- Disposition: **RETAIN** as reusable engineering pattern, not model fact.

### SP-005 — Canonical `@...` aliases and deprecation of `Reference A/B/C/D`
- Legacy type: prompt usability convention.
- Disposition: **DEPRECATE as mandatory / RETAIN as optional pattern**.

### SP-006 — Do not duplicate UI parameters in text when node settings already own them
- Legacy type: prompt/UI design heuristic.
- Disposition: **RETAIN** as candidate rule with exceptions; current UI controls must be verified first.

### SP-007 — QC gates for garment/fit/person/location/variant
- Legacy type: QC pattern.
- Disposition: **RETAIN** as candidate checklist; actual SKU invariants must come from truth source.

### SP-008 — Triptych is unsuitable for garment/detail/color truth and next-step critical reference
- Legacy type: operational hypothesis.
- Disposition: **HYPOTHESIS**; requires task-specific evidence.

**File disposition:** **REWRITE after P3/P5; retain documentation/QC patterns but suspend topology claims.**

---

## `15_REFERENCE_PACK_AND_LOCKS_v1.1_PROPOSED.md`

### REF-001 — High-fidelity SKU work should use a structured reference pack rather than an undifferentiated image source
- Legacy type: workflow hypothesis.
- Disposition: **RETAIN** as strong candidate pattern, not validated universal rule.

### REF-002 — Exact minimal pack is G-00 overview + G-01 hoodie + G-02 pants + G-03 details + G-04 color + G-05 fit
- Legacy type: fixed reference architecture.
- Disposition: **DEPRECATE as fixed minimum / RETAIN as candidate taxonomy**.

### REF-003 — Clean refs should be primary truth and annotated refs secondary clarification
- Legacy type: heuristic.
- Disposition: **RETAIN** as candidate; exact-stack testing needed.

### REF-004 — Short labels/number+legend are better annotations
- Legacy type: usability heuristic.
- Disposition: **RETAIN-AS-PATTERN**; not model fact.

### REF-005 — Current costume invariants include color/melange/logos/hardware/seams/black decorative elements/cuffs/hem/hood volume/pants taper/fit
- Legacy type: mixed QC dimensions and implied SKU-specific properties.
- Disposition: **SPLIT**.
- Retain generic QC dimensions.
- `black decorative elements` and any actual SKU-specific property/value are **UNKNOWN** until backed by current SKU truth source.

### REF-006 — Aliases have mandatory stable semantic mapping
- Legacy type: convention.
- Disposition: **RETAIN-AS-PATTERN**, not mandatory runtime rule.

### REF-007 — Garment lock must precede mannequin fit and person transfer; person step should use lock/mannequin output
- Legacy type: operational rule.
- Disposition: **DEPRECATE** as validated rule; retain as P5 workflow candidate.

### REF-008 — Triptych is good for exploration but poor for micro-detail/color truth
- Legacy type: hypothesis/heuristic.
- Disposition: **RETAIN** as candidate; validate by task.

### REF-009 — File naming pattern `TS01_Gxx_*_v001`
- Legacy type: file-management convention.
- Disposition: **ARCHIVE / optional pattern**.

**File disposition:** **SPLIT; retain role taxonomy/QC candidates, suspend fixed pack and staged lock rules.**

---

## Cross-file P1 conclusions

1. **No migrated legacy file is current authority.**
2. The mandatory lock sequence is explicitly **DEPRECATED as a current rule** and remains only a hypothesis/candidate pending P2/P5.
3. Fixed practical reference counts (`2–3`, `up to 4`) are **DEPRECATED as current rules**; technical caps, vendor advice, and task-specific optima remain separate questions.
4. Reference-role taxonomies and prompt block structures are **candidate patterns**, not model facts.
5. Freshness-sensitive Freepik/Nano Banana Pro/UI claims are routed to P3.
6. Marketplace/platform claims are **refresh-on-demand** and cannot expand scope without a specified target.
7. Legacy production flow statements in `03_PROJECT_BRIEF.md` are extracted as `USER_OBSERVATION` records with `needs-retest` status.
8. Physical photography knowledge in file `12` must not be silently converted into claims about generative model internals or prompt efficacy.
9. No current vNext rule depends on any missing legacy file.
10. Missing legacy content remains UNKNOWN; optional provenance recovery does not block P1.

## P1 gate statement

All migrated legacy claim families capable of materially affecting vNext have an explicit disposition. No current runtime rule is permitted to depend on uncatalogued legacy material. P1 may close once the missing-reference decisions, empirical extraction, P3 refresh routing, and progress files are persisted.