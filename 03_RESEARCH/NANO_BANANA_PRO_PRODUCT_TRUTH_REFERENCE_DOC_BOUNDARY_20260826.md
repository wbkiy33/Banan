# Nano Banana Pro PRODUCT_TRUTH reference — official documentation boundary

**Date:** 2026-08-26  
**Status:** targeted fresh research; EXTERNAL_FACT + bounded INFERENCE; not an OPERATIONAL_RULE  
**Model scope:** Nano Banana Pro / Gemini 3 Pro Image  
**Production-surface boundary:** Google model/API guidance is not identical to Magnific Spaces behavior.

## Research question
Does current official Nano Banana Pro documentation define what an ideal apparel PRODUCT_TRUTH reference image should look like?

## Bounded answer
**Partially, but not as a canonical specification.** Google provides several directly relevant constraints/examples, but does not prescribe one normative garment-reference format such as exact background, angle, framing, garment state, number of views, or percentage of frame occupied by the product.

## Officially supported points

### EF-PTR-001 — Separate garment and person inputs are an official fashion composition pattern
Source: Google Gemini image-generation guide, verified 2026-08-26.  
URL: https://ai.google.dev/gemini-api/docs/image-generation

Google's advanced-composition example supplies a garment image separately from a full-body person image, then asks the model to put the garment from the first image on the person from the second. The garment example is shown independently on a neutral background.

**Boundary:** the neutral background is demonstrated in the example; the documentation does not state that neutral background is mandatory or universally optimal.

### EF-PTR-002 — Uploaded reference roles should be explicitly defined
Source: Google Nano Banana Pro prompting tips, verified 2026-08-26.  
URL: https://blog.google/products-and-platforms/products/gemini/prompting-tips-nano-banana-pro/

Google recommends clearly defining the role of each uploaded image, e.g. one image for pose, one for style, one for background environment.

**Implication:** a PRODUCT_TRUTH input should have a narrow, explicit semantic authority rather than relying on the model to infer its role from visual content alone.

### EF-PTR-003 — Critical details should be described explicitly when fidelity matters
Source: Google Gemini image-generation guide, verified 2026-08-26.  
URL: https://ai.google.dev/gemini-api/docs/image-generation

Google's high-fidelity detail-preservation guidance says that critical details such as a face or logo should be described in detail together with the edit request, and demonstrates a preservation instruction where the protected source features remain unchanged.

**Implication:** for product-critical apparel, verified SKU-defining details should be explicitly described in the prompt/authority contract rather than assuming the image alone will carry all fidelity.

### EF-PTR-004 — Clear, non-blurry, correctly oriented, higher-resolution images are preferred for visual understanding
Sources: Google Gemini image-understanding and media-resolution docs, verified 2026-08-26.  
URLs:
- https://ai.google.dev/gemini-api/docs/image-understanding
- https://ai.google.dev/gemini-api/docs/media-resolution

Google recommends clear, non-blurry, correctly oriented images; higher media resolution improves understanding of fine details. For Gemini 3 API surfaces, `high` media resolution is recommended for most image-analysis tasks.

**Boundary:** Magnific Spaces does not currently establish that the user can set Google API `media_resolution` per reference, so this is evidence for source-image clarity/detail salience, not a guaranteed available Spaces setting.

### EF-PTR-005 — Nano Banana Pro is explicitly positioned for high-fidelity product mockups and multiple object references
Sources: Google model/image-generation docs, verified 2026-08-26.  
URLs:
- https://ai.google.dev/gemini-api/docs/models/gemini-3-pro-image
- https://ai.google.dev/gemini-api/docs/image-generation

Google positions Nano Banana Pro for professional asset production/high-fidelity product mockups and supports multiple object references. Current documentation contains an internal 5-vs-6 high-fidelity-image ambiguity and therefore does not establish a fixed optimum reference count.

## What official documentation does NOT currently specify
No reviewed official source establishes a universal rule for:
- flat lay vs mannequin vs isolated hanging garment vs worn product;
- mandatory white/neutral/transparent background;
- mandatory front, back, side or three-quarter angle;
- exact camera/lens/lighting setup for the source image;
- exact percentage of the frame occupied by the product;
- exact number of garment views for apparel fidelity;
- whether one canonical view or multiple views is always superior;
- whether fit should be encoded in PRODUCT_TRUTH itself;
- exact Magnific Spaces reference ordering/serialization or optimum.

## Current design consequence for Banan
The future PRODUCT_TRUTH specification must therefore have two clearly separated parts:

1. **Documentation-backed constraints:** clear/high-detail source, explicit reference role, critical-detail description, separate garment/person composition as a supported pattern.
2. **Banan architecture candidate / experiment-required choices:** exact garment presentation, neutral-background requirement, view selection, framing, lighting neutrality, whether the product is isolated or worn, and any expansion to detail/alternate views.

The Google fashion example makes an **isolated garment on a neutral background** a strong starting candidate for testing, but it must not be represented as an official mandatory Nano Banana Pro rule.
