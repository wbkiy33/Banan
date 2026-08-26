# Nano Banana Pro — official reference-role guidance for SCHEME-002

**Date:** 2026-08-26  
**Status:** EXTERNAL_FACT evidence map + bounded design implications; not an OPERATIONAL_RULE  
**Production scope:** Magnific Spaces + Nano Banana Pro  
**Model-level sources:** official Google Nano Banana Pro / Gemini image-generation documentation  
**Surface-level sources:** official Magnific Spaces documentation  
**Question:** For the current SCHEME-002 candidate (`PRODUCT_TRUTH`, `SUBJECT_TRUTH`, `SCENE_TRUTH`, `SHOT_GUIDE`), what do official sources actually recommend about the role and quality of reference images, and what remains our own design hypothesis?

---

## 1. Common official guidance for every reference

### EF-REF-001 — Explicitly assign each uploaded image a role

**Type:** EXTERNAL_FACT / official prompting guidance  
**Authority:** Google / Google DeepMind  
**Source:** https://blog.google/products-and-platforms/products/gemini/prompting-tips-nano-banana-pro/  
**Published:** 2025-11-20  
**Verified:** 2026-08-26

Google's Nano Banana Pro prompting guidance says that when uploaded images are used, the role of each image should be clearly defined. Its example assigns one image to character pose, one to art style, and one to background environment.

**Implication:** every Banan reference role should have one explicit semantic authority description. Do not rely on the model to infer why a reference was supplied.

### EF-REF-002 — Use clear, correctly oriented, non-blurry images

**Type:** EXTERNAL_FACT / official multimodal-input guidance  
**Authority:** Google AI for Developers  
**Source:** https://ai.google.dev/gemini-api/docs/image-understanding  
**Verified:** 2026-08-26

Google recommends verifying correct image rotation and using clear, non-blurry images.

The same documentation states that higher media resolution improves the model's ability to identify small details, at increased token/latency cost.

**Boundary:** `media_resolution` is a Google API control. It is not currently documented as an exposed Magnific Spaces Nano Banana Pro setting. The transferable conclusion is only that reference details must be visually legible; do not invent a Spaces media-resolution control.

### EF-REF-003 — Spaces references are visual guides, not strict templates

**Type:** EXTERNAL_FACT  
**Authority:** Magnific Spaces official docs  
**Sources:**
- https://www.magnific.com/ai/docs/image-nodes
- https://www.magnific.com/ai/docs/image-models-and-modes
**Verified:** 2026-08-26

Magnific documents the Image Generator `Reference` input as a multi-image input used to guide style or composition. Its best-practice text says reference images are used as visual guides rather than strict templates and recommends pairing references with a clear prompt.

**Implication:** reference quality alone is not enough; the MASTER must explicitly state what each reference controls and what it does not control.

### EF-REF-004 — Reference count is model/surface dependent; no fixed Banan optimum is official

**Type:** EXTERNAL_FACT / documentation ambiguity  
**Authorities:** Google + Magnific  
**Sources:**
- https://ai.google.dev/gemini-api/docs/image-generation
- https://www.magnific.com/ai/docs/image-models-and-modes
- https://www.magnific.com/blog/nano-banana-pro-use-cases/
**Verified:** 2026-08-26

Google currently documents Gemini 3 Pro Image / Nano Banana Pro as supporting up to 14 reference images in total, with a table listing up to 6 high-fidelity object images, up to 5 character images for character consistency, and up to 3 style references. The same Google page's limitations text separately says Gemini 3 Pro Image supports 5 images with high fidelity, creating an internal 5-vs-6 ambiguity.

Magnific Spaces says the maximum number of references is model-specific and shown in the selected model's feature tag. Magnific's separate standalone Image Generator article gives a vendor pro-tip to use no more than 3 image references for best results.

**Boundary:** the standalone `<=3` recommendation is not an official hard limit or demonstrated optimum for the user's Magnific Spaces workflow. Do not promote any fixed reference count from these documents.

---

## 2. `PRODUCT_TRUTH`

### What official sources directly support

#### EF-PROD-REF-001 — Separate garment and person inputs are an official fashion-composition pattern

**Authority:** Google AI for Developers  
**Source:** https://ai.google.dev/gemini-api/docs/image-generation  
**Verified:** 2026-08-26

Google's advanced fashion-composition example supplies a dress as the first image and a woman as the second image, then asks the model to put the dress on the woman for a professional full-body e-commerce fashion photo. The displayed garment input is an isolated blue floral dress on a neutral background.

**Supported:** treating the product as its own semantic image source, distinct from person identity, is directly aligned with an official model example.

**Not supported as a rule:** Google does not state that every apparel reference must be isolated, front-facing, on white/neutral background, flat-laid, mannequin-mounted, or captured at any fixed product-to-frame percentage. The neutral isolated dress is an example, not a universal specification.

#### EF-PROD-REF-002 — Critical product details should be explicitly described

**Authority:** Google AI for Developers  
**Source:** https://ai.google.dev/gemini-api/docs/image-generation  
**Verified:** 2026-08-26

Google's `High-fidelity detail preservation` guidance says that when critical details such as a face or logo must be preserved during an edit, describe those details in detail together with the edit request, and its template explicitly asks for protected features to remain unchanged.

**Implication for apparel:** verified SKU-defining details should be explicitly named in the MASTER when fidelity matters; do not assume the image alone communicates which small details are acceptance-critical.

### Current official-grounded specification for Banan

`PRODUCT_TRUTH` should therefore be prepared so that:
- the exact product is visually clear and non-blurry;
- critical construction/details are large and legible enough to inspect;
- its role is explicitly stated as product/SKU authority;
- critical verified invariants are also named textually;
- person, scene and pose information should not be relied on as product authority.

### Still UNKNOWN / our design territory

Official Google/Magnific guidance reviewed does **not** specify:
- isolated vs mannequin vs on-body as a universal optimum;
- front vs 3Q vs back as the mandatory primary view;
- white vs neutral vs transparent background as the optimum;
- exact product scale within frame;
- exact product lighting setup;
- exact number/order of product views;
- whether one canonical image is superior to several nonredundant product references in Magnific Spaces.

These remain architecture/test questions.

---

## 3. `SUBJECT_TRUTH`

### What official sources directly support

#### EF-SUBJ-REF-001 — Nano Banana Pro explicitly supports character-consistency references

**Authority:** Google AI for Developers  
**Source:** https://ai.google.dev/gemini-api/docs/image-generation  
**Verified:** 2026-08-26

Google's current Gemini 3 Pro Image reference table lists up to 5 character images for maintaining character consistency.

**Supported:** person identity can legitimately be treated as its own reference authority and, when needed, more than one character image can contribute identity evidence.

#### EF-SUBJ-REF-002 — Full-body person input is used in Google's fashion example

**Authority:** Google AI for Developers  
**Source:** https://ai.google.dev/gemini-api/docs/image-generation  
**Verified:** 2026-08-26

In the advanced fashion-composition example, the person input is a full-body woman image and the requested output is a realistic full-body fashion photograph.

**Boundary:** this is an example supporting full-body person information for a full-body clothing task; it is not a formal recommendation that every identity reference must be full-body.

#### EF-SUBJ-REF-003 — Describe critical face/features when fidelity matters

**Authority:** Google AI for Developers  
**Source:** https://ai.google.dev/gemini-api/docs/image-generation  
**Verified:** 2026-08-26

Google's high-fidelity example explicitly describes a woman's hair, eyes and expression and instructs that her face/features remain unchanged.

**Implication:** when the exact person matters, critical identity features should be explicitly described rather than relying only on generic wording like `same person`.

### Important boundary for the current SCHEME-002 concept

Our current `SUBJECT_TRUTH` candidate combines:
- person identity/body morphology;
- the product already worn;
- characteristic product-on-person fit/styling relation.

**No reviewed official Google or Magnific source explicitly recommends this exact combined reference architecture.** Google's fashion example instead demonstrates separate garment + person inputs. Therefore the `person + already-worn product + fit` bridge remains a **BANAN ARCHITECTURE HYPOTHESIS**, not vendor guidance.

### Still UNKNOWN / our design territory

Official sources reviewed do not define:
- one ideal identity pose;
- neutral vs expressive face as universal optimum;
- one ideal focal length/background/light for identity capture;
- whether face/head and body morphology should share one reference or be split;
- whether a pre-composed person-already-wearing-product reference improves final apparel fidelity in Magnific Spaces.

---

## 4. `SCENE_TRUTH`

### What official sources directly support

#### EF-SCENE-REF-001 — A reference image can be explicitly assigned to background environment

**Authority:** Google / Google DeepMind  
**Source:** https://blog.google/products-and-platforms/products/gemini/prompting-tips-nano-banana-pro/  
**Published:** 2025-11-20  
**Verified:** 2026-08-26

Google's explicit multi-reference example says one uploaded image can be assigned as the `background environment` reference.

**Supported:** a location/environment image can have a dedicated environment-authority role.

#### EF-SCENE-REF-002 — Location, style, camera and lighting should be specified explicitly

**Authority:** Google / Google DeepMind  
**Source:** https://blog.google/products-and-platforms/products/gemini/prompting-tips-nano-banana-pro/  
**Published:** 2025-11-20  
**Verified:** 2026-08-26

Google recommends specifying subject, composition, action, location and style, and for professional control further specifying camera/lighting details such as camera angle, depth of field and lighting condition.

Google's model-level table also lists up to 3 style-reference images for Gemini 3 Pro Image.

**Implication:** environment reference, photographic style/look, and lighting instructions are recognized as distinct control concepts. Do not assume one location image automatically and unambiguously defines every one of them.

#### EF-SCENE-REF-003 — Magnific references may guide style or composition

**Authority:** Magnific Spaces official docs  
**Source:** https://www.magnific.com/ai/docs/image-nodes  
**Verified:** 2026-08-26

Magnific says Image Generator references can guide style or composition.

### Important boundary for current SCHEME-002 concept

Our current `SCENE_TRUTH` candidate intentionally combines:
- physical location;
- lighting regime;
- photographic rendering/look.

**No reviewed official source says these must or should be fused into one reference image.** Google treats location, style, camera and lighting as independently describable controls and gives a separate background-environment reference example.

Therefore a single combined `SCENE_TRUTH` is a **minimal-reference architecture hypothesis**, not official vendor guidance.

### Still UNKNOWN / our design territory

Official sources reviewed do not define:
- the ideal number of views needed to represent one physical location;
- a required wide/establishing view;
- how much unseen location geometry the model can preserve reliably;
- whether lighting/look should be baked into the scene reference or specified mainly in text;
- whether a separate style/look reference is worth its reference-slot cost in Magnific Spaces.

---

## 5. `SHOT_GUIDE`

### What official sources directly support

#### EF-SHOT-REF-001 — Google explicitly recommends a pose reference for complex poses

**Authority:** Google AI for Developers  
**Source:** https://ai.google.dev/gemini-api/docs/image-generation  
**Verified:** 2026-08-26

In its character-consistency / 360-view guidance, Google says that for complex poses, include a reference image of the selected pose.

**Supported:** a visual pose guide is an official model-level pattern when pose geometry is difficult to communicate reliably by text alone.

#### EF-SHOT-REF-002 — Google explicitly assigns an uploaded image to character pose

**Authority:** Google / Google DeepMind  
**Source:** https://blog.google/products-and-platforms/products/gemini/prompting-tips-nano-banana-pro/  
**Published:** 2025-11-20  
**Verified:** 2026-08-26

Google's multi-reference role example says `Image A` may be used for the character's pose.

#### EF-SHOT-REF-003 — Composition/camera should also be specified in text

**Authority:** Google / Google DeepMind  
**Source:** https://blog.google/products-and-platforms/products/gemini/prompting-tips-nano-banana-pro/  
**Verified:** 2026-08-26

Google recommends specifying composition and, for professional control, camera angle, depth of field and other camera/lighting details in the prompt.

Magnific Spaces says references can guide composition, but does not document an exact camera/FOV-binding contract for Image Generator references.

**Implication:** `SHOT_GUIDE` has strong official support for **pose** and general visual composition. Exact camera/lens/framing requirements should still be stated explicitly in local SHOT text rather than assumed to transfer perfectly from the image.

### Still UNKNOWN / our design territory

Official sources reviewed do not specify:
- that pose-guide identity should be anonymized/de-identified;
- that its clothing/background should be visually neutral;
- that one image can reliably lock exact focal length, camera distance and crop;
- one ideal pose-guide capture format.

Those are Banan design hypotheses intended to reduce semantic contamination and require testing.

---

## 6. Officially supported minimum conceptual decomposition

The strongest vendor-backed decomposition is **not yet exactly the same as current SCHEME-002**. Official guidance clearly recognizes separate roles for:

1. **object/product** — Google fashion composition uses a distinct garment image;
2. **character/person** — character-consistency references and a separate full-body woman image;
3. **pose** — explicit pose-reference role / pose image for complex poses;
4. **background environment** — explicit reference role;
5. **style** — explicit role and model-level style-reference category;
6. **composition/camera/lighting** — explicitly controllable through prompt instructions.

This does **not** imply Banan should use six image references. It means our compression into fewer prepared references must be treated as an optimization hypothesis and must preserve these semantic boundaries in the MASTER.

---

## 7. Practical official-grounded input standard before Banan-specific optimization

For any reference image we deliberately prepare:

- use a clear, non-blurry, correctly oriented image;
- make the target information visually legible, especially small critical details;
- assign exactly one primary semantic role in text;
- describe critical identity/product details explicitly when they must survive;
- do not assume a reference is a strict template;
- do not assume information outside the declared role should control the output;
- for complex pose, use a selected pose reference;
- for location/environment, explicitly assign environment authority;
- state camera, composition and lighting requirements explicitly in the prompt even when visual references are present;
- use the smallest nonredundant reference set consistent with information coverage, but do not treat any fixed count as validated for Magnific Spaces.

---

## 8. Consequence for SCHEME-002 design

Before finalizing `PRODUCT_TRUTH / SUBJECT_TRUTH / SCENE_TRUTH / SHOT_GUIDE`, distinguish:

### Officially supported directly
- explicit role assignment;
- separate product and person inputs;
- character identity references;
- environment reference role;
- pose reference for complex pose;
- separate style concept/reference support;
- explicit camera/lighting/composition prompting;
- detailed preservation wording for critical features;
- clear/non-blurry/correctly oriented input quality.

### Banan hypotheses requiring exact-stack tests
- one canonical `PRODUCT_TRUTH` as sufficient product authority;
- `SUBJECT_TRUTH` combining person + pre-worn product + fit;
- `SCENE_TRUTH` combining physical location + lighting regime + photographic look;
- `SHOT_GUIDE` carrying both pose and exact camera geometry;
- any fixed reference count or fixed allocation among these roles.

This boundary must remain visible while the universal final-synthesis architecture is designed.
