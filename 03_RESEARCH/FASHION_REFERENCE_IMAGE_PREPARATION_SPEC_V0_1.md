# Fashion reference image preparation spec v0.1

**Date:** 2026-08-26  
**Status:** WORKING CANDIDATE / design hypothesis bounded by official guidance / not an OPERATIONAL_RULE  
**Scope:** Magnific Spaces + Nano Banana Pro + apparel high-fidelity  
**Applies to:** `@FASHION_PRODUCT`, `@FASHION_CHARACTER`, `@FASHION_ENVIRONMENT` used by `MASTER_FASHION_SYNTHESIS`.

## Governing principle

Each image reference should maximize information inside its declared authority and minimize visually salient information belonging to other roles.

This is the main anti-ambiguity rule for reference preparation.

Official Google guidance supports: explicit reference-role assignment; clear, correctly oriented, non-blurry inputs; better small-detail understanding with higher visual processing resolution; separate garment/person inputs in fashion composition; character references; background-environment role. Magnific Spaces documents References as visual guides rather than strict templates and recommends combining them with a clear prompt.

The exact visual preparation formats below are Banan architecture candidates where official documentation is not specific enough. They require controlled testing.

---

## 1. `@FASHION_PRODUCT` — canonical product photograph

### Intended visual format
A single coherent catalog-style product photograph, not a mixed scene and not a multi-role image.

### Candidate preparation specification
- product only; no identifiable person;
- no location/scene semantics beyond a neutral seamless background;
- product fully visible with a clean margin around the silhouette;
- product occupies most of the useful image area without cropping;
- orientation chosen to minimize perspective distortion and maximize visibility of SKU-defining construction;
- for the v0.1 baseline, prefer a canonical front/near-front presentation rather than an expressive fashion angle;
- neutral, diffuse, technically revealing illumination: enough directional information to read material/volume, but no dramatic lighting design intended for the final photograph;
- background chosen for strong product separation without contaminating product color perception; neutral grey/off-white is the default candidate, but exact optimum is UNKNOWN;
- no hands, props, decorative set, typography, labels or other competing objects;
- no artificial beautification that changes material, cut, construction or proportions;
- high visual detail: seams, edges, hardware, texture and small SKU-critical features should be resolvable when present.

### What should be visually obvious from the image
- product category and exact silhouette;
- major construction/component relationships;
- cut/proportion relationships;
- material weight/stiffness/surface character insofar as a photograph can show them;
- stable color/pattern;
- visible SKU-defining details.

### What should be visually suppressed
- person identity/body;
- pose;
- final environment;
- final lighting regime;
- photographic mood/style not intrinsic to the product.

### Current baseline choice
For the first experiments, use **one coherent canonical product image rather than a contact sheet**. A multi-view board/contact sheet remains an A/B-test candidate because it can increase truth coverage but also reduces per-detail image area and can create intra-image correspondence ambiguity.

---

## 2. `@FASHION_CHARACTER` — canonical identity/body photograph

### Intended visual format
A single coherent full-body character photograph designed to communicate the person, not fashion styling or scene.

### Candidate preparation specification
- exact intended person;
- full body visible from head through feet for full-body fashion tasks;
- face/head/hair unobstructed and sufficiently large/clear to establish identity;
- neutral standing pose chosen for observability, not fashion expressiveness;
- arms positioned so torso/waist/hip/body proportions remain readable and are not heavily occluded;
- simple, close-fitting, visually neutral clothing that reveals stable body morphology while carrying as little garment identity as practical;
- the target `@FASHION_PRODUCT` should not be used as the character-defining clothing in the v0.1 baseline; clothing in this reference is explicitly non-authoritative;
- plain neutral background with no recognizable location semantics;
- neutral, even illumination with no dramatic final-scene lighting intent;
- low-perspective-distortion photographic viewpoint; avoid extreme wide-angle, high-angle or low-angle body distortion;
- neutral or mild facial expression unless an intrinsic identity feature requires otherwise;
- no props or accessories unless they are part of the person's stable identity and intentionally preserved.

### What should be visually obvious from the image
- face/head identity;
- individual facial structure/features;
- hairline and hairstyle identity;
- stable body morphology/proportions;
- overall height/proportion relationships as represented within the photograph.

### What should be visually suppressed
- apparel authority;
- pose authority for the final shot;
- environment/location;
- final lighting;
- final camera/composition style.

### Current baseline choice
For the first experiments, use **one high-resolution full-body identity photograph**, not a face+body collage. Whether a separate face reference or a multi-view character set improves identity fidelity is backlog/test territory.

---

## 3. `@FASHION_ENVIRONMENT` — canonical spatial-light photograph

### Intended visual format
A single coherent environment-only establishing photograph that communicates the physical location and the lighting regime.

### Candidate preparation specification
- no prominent person, fashion product or unrelated foreground subject that could become a competing generation target;
- location identity clearly recognizable;
- enough spatial depth and structural cues to infer the local geometry visible in the reference: floor/wall intersections, architectural axes, openings, fixed structures, scale cues where available;
- prefer a perspective that reveals more than one spatial plane rather than a flat texture-only wall when camera freedom is required;
- intended lighting condition already present in the environment image;
- light-source direction/logic, softness/hardness, shadow behavior and color-temperature family should be legible;
- preserve physically truthful material colors and reflectance; avoid strong stylistic grading because capture/rendering style belongs to `@FASHION_STYLE`;
- avoid extreme panorama/fisheye or other projection that distorts the spatial relationships unless that distortion is itself intended as environment truth;
- no typography/graphics added solely to explain the space;
- sufficient dynamic range/detail to read both spatial structure and lighting behavior.

### What should be visually obvious from the image
- exact environment/location identity;
- recognizable architecture/fixed structures;
- materials/base material colors;
- supported scale/spatial relationships;
- broad lighting regime and its physical cues.

### What should be visually suppressed
- product/person identity;
- final pose;
- final camera/framing/composition authority;
- strong photographic grading/style that should instead come from `@FASHION_STYLE`.

### Current baseline choice
Use **one moderately wide coherent spatial view**, not an ultra-wide panorama or multi-panel location board. If the final series requires camera positions outside the geometry evidenced by this view, additional environment coverage becomes a separate experiment/extension rather than silently inventing unseen space.

---

## 4. Common technical input hygiene

### Official model-level facts
Gemini currently supports PNG, JPEG, WEBP, HEIC and HEIF image MIME types. Google recommends correctly oriented, clear and non-blurry images and states that higher media resolution improves recognition of small/intricate details.

### Banan pipeline candidate
- preserve the highest practical source quality before upload;
- avoid repeated lossy recompression;
- prefer PNG for prepared synthetic/retouched master references when fine edges/details matter and file size is acceptable;
- high-quality JPEG is acceptable for photographic sources when it avoids unnecessary conversion/recompression;
- do not treat PNG as empirically proven superior for Nano Banana Pro; this is pipeline-quality hygiene only;
- do not rely on a Magnific Spaces `media_resolution` control unless the exact UI exposes/documented it.

---

## 5. Anti-ambiguity checklist

A prepared reference should fail intake if any of the following is true:
1. another role is more visually salient than the intended role;
2. the target information is too small/blurred/occluded to inspect;
3. dramatic lighting/style contaminates a role that should not own lighting/style;
4. perspective distortion materially changes the body/product/space truth the image is meant to communicate;
5. the image includes several unrelated panels/subjects without a tested reason;
6. the image requires the final generator to guess which visible information is authoritative.

## 6. Experiment backlog

1. `FASHION_PRODUCT`: canonical single image vs multi-view product board; front vs near-front/3Q; neutral-grey vs white/off-white background; isolated vs mannequin-supported presentation.
2. `FASHION_CHARACTER`: one full-body image vs full-body + dedicated face reference; exact clothing neutrality; best low-distortion capture geometry.
3. `FASHION_ENVIRONMENT`: one establishing view vs two/three complementary spatial views; moderately wide vs wider field; amount of lighting information required for stable relighting of the inserted character/product.
4. Image raster format: PNG vs high-quality JPEG under matched source content, only if practical differences appear in the exact Spaces stack.
5. Minimum effective image detail/resolution after Magnific ingestion for small apparel construction features.

No backlog item is a validated rule.