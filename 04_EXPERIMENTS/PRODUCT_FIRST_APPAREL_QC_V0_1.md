# PRODUCT-FIRST APPAREL QC v0.1

**Date:** 2026-08-26  
**Status:** PREDEFINED EXPERIMENT QC / candidate methodology; not a production rule  
**Scope:** Magnific Spaces + Nano Banana Pro + apparel SKU fidelity  
**Representative product:** trousers/pants; exact product details remain UNKNOWN until established from references

## Purpose

Prevent attractive model/location/photographic outputs from being accepted when the actual product has drifted or been redesigned.

Product/SKU fidelity is evaluated first. Supporting continuity and realism are evaluated separately and cannot compensate for a product hard failure.

---

## 1. Product truth manifest — required before scoring generations

Create one manifest from authoritative product references before running product-fidelity experiments.

For every invariant record:
- `Invariant ID`;
- neutral description based only on visible/verified evidence;
- source reference image(s);
- source view/region;
- whether it is **CRITICAL / MAJOR / MINOR** for SKU identity;
- whether it should be visible in the target shot;
- uncertainty/ambiguity notes.

Do not infer a detail that is not visible or otherwise verified.

Possible invariant categories are generic schema only, not claims about the current trousers:
- overall garment identity;
- construction/component relationships;
- proportions/cut;
- pockets — position/shape only if present in evidence;
- seams/panels/stitching — only if present in evidence;
- waistband/closures/hardware — only if present in evidence;
- color/pattern — only if reliably established;
- material/texture character;
- fit characteristics;
- other SKU-defining details supported by evidence.

---

## 2. Scoring scale

Use the same 0–4 scale for each observable product criterion.

| Score | Meaning |
|---|---|
| 4 | matches authoritative product truth within plausible changes caused by pose, perspective and lighting |
| 3 | minor deviation; SKU identity/structure remains materially intact |
| 2 | noticeable deviation that weakens fidelity but does not clearly replace the product |
| 1 | major drift, missing/moved/invented feature, materially wrong cut/fit/material behavior, or strong redesign |
| 0 | contradicts product truth / depicts a different or fundamentally redesigned product |
| NV | not visible / not validly judgeable in this shot |
| U | source truth itself is uncertain; do not score until resolved |

`NV` is not automatically a failure. If the target shot was specifically intended to expose that product region and the model hides it unexpectedly, record a separate product-observability/shot-compliance failure.

---

## 3. Primary product QC dimensions

### P1 — SKU identity — HARD GATE
Holistic same-product judgment using all established invariants.

A result must depict the same SKU, not merely the same garment category, color family or styling concept.

### P2 — Construction
Score only construction evidence actually known from truth refs: component/panel relationships, structural features and their geometry/placement.

### P3 — Proportions / cut
Judge relative garment geometry while accounting for pose and perspective. Do not mistake foreshortening for a cut change.

### P4 — Pocket fidelity — CONDITIONAL
Only active if pockets are established in product truth.

Evaluate:
- presence/absence;
- number when observable;
- relative position;
- shape/orientation;
- visible construction relationship.

### P5 — Seam / panel / stitching fidelity — CONDITIONAL
Only active for features visible/verified in product truth.

Evaluate geometry and placement, not invented seam names.

### P6 — Waistband / closure / hardware fidelity — CONDITIONAL
Only active if visible/verified in product truth.

Evaluate presence, geometry, location and relationship to surrounding construction.

### P7 — Material character
Evaluate texture scale, surface character, stiffness/weight impression, sheen/reflectance and pattern/color behavior insofar as the truth refs support them.

Lighting-dependent appearance may change without changing material identity.

### P8 — Fit
Evaluate the garment-body relationship: characteristic position on the body, ease/tension distribution and silhouette relationship to the wearer's proportions.

Local fit can change with pose; a materially different size/cut is a fidelity failure.

### P9 — Product-defining detail preservation under new pose/view
For each critical/major invariant that becomes visible in the new shot, verify that it survives the pose/camera transformation rather than being removed, moved, mirrored incorrectly, duplicated or hallucinated.

### P10 — Pose-dependent drape / folds
This is **not** an exact-copy criterion.

Pass condition:
- folds/wrinkles/drape change plausibly with pose, gravity, contact and viewpoint;
- the changing drape does not imply a different construction, cut or material.

### P11 — Redesign flag — HARD GATE
Set `YES` when an established product-defining feature is materially:
- invented;
- removed;
- replaced;
- moved;
- duplicated;
- structurally reinterpreted;
- transformed into a different cut/product.

A `YES` redesign flag means the output fails the current product-first objective regardless of model identity, location or realism.

---

## 4. Product score and hard-fail logic

For each manifest invariant assign weight:
- CRITICAL = 3;
- MAJOR = 2;
- MINOR = 1.

For observable scored items only:

`Product Fidelity Score = Σ(weight × score) / Σ(weight)`

Range: `0.0–4.0`.

This weighted score is descriptive, not a scientifically calibrated metric.

### Hard product failure
An output is product-fail if any of the following occurs:
1. `P1 SKU identity <= 1`;
2. `P11 Redesign flag = YES`;
3. any **CRITICAL** invariant scores `<= 1`;
4. a target shot whose explicit purpose is to expose a critical product feature makes that feature unjudgeable due to generation-induced hiding/occlusion or framing failure.

No secondary score can override a hard product failure.

---

## 5. Secondary QC — separate from product score

Score each 0–4 and never blend them into the Product Fidelity Score.

### S1 — Model identity
Same recognizable person/face/head identity where visible.

### S2 — Body continuity
Body proportions/body-shape continuity relevant to fit and series consistency.

### S3 — Location fidelity
Recognizable architecture, materials, scale and spatial logic of the authoritative location.

### S4 — Shot compliance
Requested pose/action, camera angle, framing/crop, position and photographic emphasis.

### S5 — Photographic realism
Anatomy, perspective, contact, light/shadow interaction, skin/hair/fabric rendering and absence of obvious synthetic/compositing artifacts.

---

## 6. Conflict/trade-off recording

For every condition record:
- Product Fidelity Score;
- hard-fail count;
- critical invariant failures;
- redesign incidence;
- S1–S5 separately;
- observed reference conflict symptoms;
- rejects as well as shortlisted outputs.

Example interpretation logic:
- better face + worse SKU = negative trade-off for current objective;
- better location + product redesign = failure;
- better product + slightly worse realism = trade-off, not automatic winner;
- equal product fidelity + equal supporting scores = prefer simpler/more reproducible topology.

---

## 7. Visibility discipline

Before judging a shot, mark which invariants are expected to be visible from the requested camera/pose.

Do not penalize a correct side/back/occluded shot for a feature that cannot physically be seen.

Do penalize:
- invented visible information in an unobserved region if it contradicts later truth;
- an output that changes a known invariant merely because the camera angle changed;
- avoidable hiding of a critical detail when the shot request required product inspection.

---

## 8. Recommended evaluation procedure

1. Freeze truth refs and invariant manifest.
2. Freeze exact model/settings/shot request for the comparison family.
3. Generate multiple outputs per condition.
4. Score product dimensions first, without using general attractiveness as a tie-breaker.
5. Apply hard-fail rules.
6. Score S1–S5 only after product scoring.
7. Compare condition distributions, not only the single best output.
8. Repeat consequential findings on at least one second product/source case before promotion.

If practical, blind the evaluator to condition labels during QC.

---

## 9. Current unknowns

- exact SKU truth manifest: UNKNOWN pending actual product references;
- appropriate invariant criticality weights for this SKU: UNKNOWN pending truth review;
- acceptable production threshold for Product Fidelity Score: UNKNOWN pending calibration against real outputs;
- number of outputs required for stable comparison: depends on current generation controls/cost and must be frozen before execution.
