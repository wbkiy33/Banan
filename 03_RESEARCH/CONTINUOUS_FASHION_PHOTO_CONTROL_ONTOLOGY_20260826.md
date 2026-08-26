# Continuous fashion photo control ontology — apparel-first

**Date:** 2026-08-26  
**Status:** targeted preparatory research / candidate ontology; not an OPERATIONAL_RULE  
**Exact production scope:** Magnific Spaces + Nano Banana Pro + apparel high-fidelity  
**Purpose:** define the smallest useful semantic control domains for a continuous realistic fashion photoshoot before building the next universal scheme. This is a control ontology for prompting/reference authority, **not a claim about Nano Banana Pro internal neural layers**.

## 1. Existing Banan evidence already supports several separations

Existing repository research already distinguishes garment/SKU identity from construction, proportions/cut, material character, fit, and pose-dependent folds/drape. It also treats model identity, body continuity, location fidelity, shot compliance and photographic realism as separate QC dimensions. Current active MASTER v1.4 separately assigns product truth, body/outfit relation, face/head identity, location and shot-local camera/pose instructions.

Relevant existing sources:
- `03_RESEARCH/NANO_BANANA_PRO_APPAREL_SKU_FIDELITY_20260826.md`
- `03_RESEARCH/NANO_BANANA_PRO_PRODUCT_REFERENCE_PRESENTATION_20260826.md`
- `04_EXPERIMENTS/PRODUCT_FIRST_APPAREL_QC_V0_1.md`
- `06_PATTERNS/MASTER_CONTINUOUS_ON_LOCATION_V1_4_THREE_TROUSER_REFS_CANDIDATE.md`

The gap is not lack of dimensions. The gap is a compact cross-task ontology that says which dimensions are stable truth, which are bounded series properties, which are shot variables, and which should be regenerated as physical consequences rather than locked from a reference.

---

## 2. Fresh external evidence

### EF-CFP-001 — Google decomposes professional prompting into subject, composition, action, location, style, camera and lighting

**Type:** EXTERNAL_FACT / official prompting guidance  
**Authority:** Google / Google DeepMind  
**Source:** https://blog.google/products-and-platforms/products/gemini/prompting-tips-nano-banana-pro/  
**Published:** 2025-11-20  
**Verified:** 2026-08-26

Google's Nano Banana Pro guidance recommends specifying subject, composition, action, location and style, then refining camera and lighting details for professional control.

The same guidance recommends clearly defining the role of each uploaded reference image, with examples where different images control pose, style and background environment.

**Supported use:** independent semantic authority roles are aligned with official model-level prompting guidance.

**Boundary:** this does not prove that the model internally represents these as independent latent layers or that Magnific Spaces enforces role boundaries deterministically.

### EF-CFP-002 — Magnific Spaces references are guides, not strict templates

**Type:** EXTERNAL_FACT  
**Authority:** official Magnific Spaces docs  
**Sources:**
- https://www.magnific.com/ai/docs/image-nodes
- https://www.magnific.com/ai/docs/image-models-and-modes
**Verified:** 2026-08-26

Spaces Image Generator accepts multiple images through `Reference`. Magnific describes references as visual guidance/anchors and recommends combining references with a clear prompt. The reference maximum is model-specific and exposed in model feature tags.

**Supported use:** semantic role text is important when several references could overlap in meaning.

**Boundary:** exact current Nano Banana Pro reference cap/order/serialization in the user's Spaces UI remains UNKNOWN until observed directly.

### EF-CFP-003 — Professional fashion editorial practice separates stable production concept from shot-to-shot composition variation

**Type:** EXTERNAL_FACT / professional secondary guidance  
**Authority:** Adobe fashion photography guidance  
**Source:** https://www.adobe.com/au/creativecloud/roc/blog/photography/editorial-fashion-photography.html  
**Verified:** 2026-08-26

Adobe's fashion-editorial workflow separates concept/location/styling/lighting planning from individual shot composition. It explicitly recommends varying angles, framing and cropping while producing a set of images that remains consistent as a series.

**Supported use:** a continuous photoshoot should not lock a single 2D background or camera state. Stable series identity and variable shot geometry are separate controls.

### EF-CFP-004 — Professional location production seeks visual variety from the same location

**Type:** EXTERNAL_FACT / professional production guidance  
**Authority:** Adobe Stock Contributor Handbook  
**Source:** https://stock.adobe.com/pages/artisthub/pdf/contributor-handbook-2022.pdf  
**Verified:** 2026-08-26

Adobe's production guidance recommends understanding how a location looks under different lighting conditions and getting as much variety as possible from one location by changing angles and perspectives.

**Supported use:** “same location” should mean stable physical-environment identity, not identical background pixels.

### EF-CFP-005 — Lighting continuity and viewpoint continuity are distinct production concerns

**Type:** EXTERNAL_FACT / professional cinematography guidance  
**Authority:** Adobe  
**Source:** https://www.adobe.com/creativecloud/video/production/cinematography/camera-shots-and-angles/profile-shot.html  
**Verified:** 2026-08-26

Adobe recommends maintaining lighting consistency across cuts while separately controlling camera angle, framing and subject positioning.

**Supported use:** define a stable/bounded lighting regime separately from per-shot camera geometry. “Same lighting” does not require identical shadow pixels when pose and position change.

### EF-CFP-006 — Product photography practice values consistent setup plus varied product views/details

**Type:** EXTERNAL_FACT / professional commerce guidance  
**Authority:** Shopify  
**Sources:**
- https://www.shopify.com/blog/streamline-product-photography-workflow
- https://www.shopify.com/blog/ecommerce-photography
- https://www.shopify.com/blog/clothing-photography
**Verified:** 2026-08-26

Shopify guidance recommends shot lists, controlled/consistent lighting, camera stability where consistency matters, multiple relevant angles and close-up detail coverage. Clothing guidance also treats product visibility/details and lighting as planned production concerns.

**Supported use:** product truth and product observability should be explicit and must not be sacrificed for visual variety.

---

## 3. Critical conceptual boundary

### INFERENCE I-CFP-001 — Use “control domains”, not “neural layers”

There is no reviewed evidence that Nano Banana Pro exposes or internally uses a clean separable set of neural layers corresponding to garment, face, location, lighting, camera, etc.

For Banan, the useful abstraction is therefore a **semantic control domain / authority contour**: a set of visual properties that should share one authority rule and one preservation/change policy.

This distinction prevents prompt architecture from pretending to know undocumented model internals.

---

## 4. Candidate minimal ontology

**Status:** INFERENCE / architecture candidate. The goal is semantic completeness with minimal top-level domains, not one reference per domain.

### D1 — PRODUCT TRUTH

What must remain the same physical apparel product/SKU.

Contains:
- garment identity;
- construction/components and verified details;
- proportions/cut;
- material identity/character;
- stable color/pattern behavior insofar as established by truth;
- product-defining hardware/trim/details.

Does **not** lock:
- exact folds/wrinkles;
- exact shadow/highlight pattern;
- pose-specific tension;
- camera-dependent apparent proportions.

Priority: **QC priority #1** in current apparel scope.

### D2 — PERSON TRUTH

What makes the person the same person independent of the current shot.

Contains:
- face/head identity;
- facial structure and intrinsic features;
- skin identity/tone characteristics subject to lighting;
- hairline and hairstyle identity when intended to remain fixed;
- body morphology/proportions/body shape.

Does **not** lock:
- pose;
- expression;
- gaze;
- head angle;
- camera projection;
- temporary hair motion caused by action/wind unless hairstyle itself changes.

Priority: **QC priority #2**, but product priority does not grant permission to deform person identity. Cross-domain incompatibility is an input/shot conflict, not an authority override.

### D3 — WEAR / STYLING RELATION

The relationship between product, person and supporting wardrobe.

Contains stable/bounded aspects such as:
- which garments/accessories/footwear are part of the look;
- where the product sits on the body;
- characteristic ease/fit relationship;
- styling arrangement that should remain part of the series.

Derived/variable aspects:
- folds, wrinkles, drape, compression and tension should regenerate with pose, gravity and contact;
- local garment-body spacing may change physically without changing SKU or body identity.

This domain is relational: an isolated product image cannot by itself authoritatively define on-body fit when a reliable on-body source exists.

### D4 — LOCATION WORLD

The stable physical environment in which the shoot occurs.

Contains:
- location identity;
- architecture and major fixed structures;
- materials and base material colors;
- scale;
- spatial topology/relationships;
- recognizable fixed anchors.

Does **not** lock an identical 2D background.

**Key rule:** the visible background in one photograph is a projection of `LOCATION WORLD` from the current camera and subject position. Different walls, corners, depth relationships, foreground/background elements and occlusions may appear while the location remains the same.

### D5 — SERIES PHOTOGRAPHIC SYSTEM

The bounded photographic continuity that makes shots look as though they belong to one real shoot.

Two subdomains should remain conceptually distinct even if one reference supplies both:

**D5a — Lighting regime**
- principal light-source logic/direction;
- softness/hardness;
- color/temperature family;
- time-of-day/weather regime where relevant;
- broad exposure/mood relationship.

Do not lock exact shadows/highlights. Their actual position/intensity on garments, body and environment must change physically with pose, orientation, position and viewpoint.

**D5b — Rendering / capture look**
- photographic vs synthetic rendering character;
- color/contrast treatment;
- skin/fabric rendering character;
- grain/noise/sharpness family;
- retouching level;
- general depth/focus aesthetic where the series requires one.

This separates physical light from downstream photographic/image appearance.

### D6 — SHOT STATE

Everything intentionally variable from photograph to photograph.

**Subject/performance state:**
- pose;
- action/movement;
- expression;
- gaze/head direction;
- orientation and position within the location;
- interaction with environment/props when requested.

**Camera/composition state:**
- camera position/height/distance;
- camera angle/viewpoint;
- focal-length / field-of-view intent;
- composition and framing;
- crop/aspect ratio;
- focus target and depth of field where specified;
- photographic emphasis.

SHOT may change D6 while preserving D1–D5 boundaries.

---

## 5. Derived phenomena that should normally NOT become independent truth references

### INFERENCE I-CFP-002

Several visible properties are better treated as **derived physical consequences** rather than independently locked layers:

- exact garment folds/wrinkles = product/material + body + pose + gravity/contact;
- exact shadows/highlights = lighting regime + geometry + pose/position;
- visible background slice = location world + camera + subject position;
- perspective/foreshortening = camera geometry + subject geometry;
- occlusion = camera + scene geometry;
- contact shadows = lighting + contact geometry;
- local hair motion = hairstyle identity + pose/motion/environment.

Locking these from a single reference can create false continuity: copying the same fold, shadow or background geometry into a new pose/camera can be less realistic than regenerating it.

---

## 6. Four state classes for prompt architecture

To prevent prompt bloat, every property should be classified before being written into MASTER:

1. **HARD IDENTITY** — must remain the same: product, person, location identity and other verified immutable series truth.
2. **BOUNDED SERIES CONTINUITY** — should remain recognizably consistent but can physically vary: fit envelope, styling arrangement, lighting regime, photographic rendering/look.
3. **SHOT VARIABLE** — expected to change: pose/action/expression, subject position, camera, framing, crop, focus and current background view.
4. **DERIVED PHYSICS / PROJECTION** — should be regenerated consistently from the above: folds, shadows, reflections, occlusion, perspective projection, local background slice, contact.

This state classification is more useful than a flat list of dozens of visual attributes.

---

## 7. Reference architecture implication

### HYPOTHESIS H-CFP-001 — Ontology must not imply one reference per domain

A semantic control domain is not automatically a separate image node.

One high-quality reference may authoritatively cover several compatible subdomains; conversely, one domain such as PRODUCT TRUTH may need multiple nonredundant product views/details.

Reference allocation should follow **information coverage and authority ambiguity**, not a fixed “one layer = one reference” rule.

This is especially important because:
- exact current Magnific Spaces Nano Banana Pro reference budget remains UI-specific/UNKNOWN;
- Google model-level docs allow many images but contain a 5-vs-6 high-fidelity object-image documentation ambiguity;
- existing Banan research has not established an optimal reference count.

---

## 8. Current architecture critique of `@BASE`

### INFERENCE I-CFP-003

The current case-specific `@BASE` role combines several semantically different responsibilities: body morphology, overall outfit identity, fit, other clothing, footwear/accessories and styling.

This was workable for the current case but is too overloaded to become the universal ontology unchanged.

For future universal schemes, distinguish at least conceptually:
- PERSON TRUTH;
- PRODUCT TRUTH;
- WEAR/STYLING RELATION.

They may still be sourced from the same physical image when appropriate, but their authority boundaries should be described separately so product truth cannot be silently overridden by pose/background/style information present in that image.

---

## 9. Location/background principle

### Candidate principle

**Same location ≠ same background.**

For continuous on-location fashion imagery, preserve the **world** and vary the **view**:

`LOCATION WORLD + SHOT subject position + SHOT camera -> current visible background`

Therefore a location reference should define environment identity/spatial logic, while SHOT controls where the model and camera are placed inside that environment. An identical background is only required when the specific shot asks to reproduce the same camera position.

This matches professional fashion/location practice that seeks consistency of production identity while varying angles, framing and perspectives.

---

## 10. Lighting principle

### Candidate principle

**Same lighting system ≠ identical light pixels.**

Preserve the broad lighting regime, but allow the actual shadow/highlight pattern to recompute with pose, position and camera.

Example abstraction:
- stable: source direction family, softness, color temperature family, time/weather regime, broad exposure mood;
- variable/derived: exact face shadow, garment highlights, cast-shadow position, reflected light, occlusion shadow.

This avoids the common contradiction of asking for a new pose while simultaneously demanding pixel-identical lighting on the body and garment.

---

## 11. Missing decisions / UNKNOWNs before a final universal MASTER

1. **Person source architecture:** whether face/head identity and body morphology require separate references in the production Space or can reliably share one/more person references. Exact optimum is UNKNOWN.
2. **Wear/fit authority:** what source should authoritatively define fit when product and person are supplied separately; task-dependent and experiment-required.
3. **Series photographic system source:** whether lighting/look should be sourced from location reference(s), one dedicated series-look reference, prompt text, or a combination. UNKNOWN in exact stack.
4. **Location truth coverage:** a single location image cannot prove unseen 3D environment. How many views are needed depends on the requested camera freedom and must not be fixed a priori.
5. **Reference budget/allocation:** exact Nano Banana Pro Spaces cap and optimum split across product/person/location/look remain UNKNOWN.
6. **Conflict policy:** product is acceptance priority #1 and person #2, but domain-specific authority must remain non-destructive. Impossible product/person/pose combinations should be treated as shot/input conflicts, not solved by redesigning either truth source.

---

## 12. Recommended next design step

Before drafting the next universal MASTER:
1. identify the exact task invariant;
2. map its required information onto D1–D6;
3. mark every property HARD / BOUNDED / SHOT VARIABLE / DERIVED;
4. only then assign the smallest nonredundant set of reference roles;
5. give each reference an explicit authority and non-authority boundary;
6. keep SHOT responsible for D6 instead of embedding individual shots in MASTER;
7. treat the result as a candidate until tested in Magnific Spaces + Nano Banana Pro.

The target is not a comprehensive photographic encyclopedia. The target is a compact authority map that prevents product/person/location/style/camera information from accidentally controlling each other.
