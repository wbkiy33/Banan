# EXP-20260826-004 — Product truth reference pack

**Date planned:** 2026-08-26  
**Status:** PLANNED / not executed  
**Phase:** P2 experiment candidate  
**Surface:** Magnific Spaces  
**Model:** Nano Banana Pro  
**Primary QC:** `PRODUCT_FIRST_APPAREL_QC_V0_1.md`

## Question

Which nonredundant product truth reference roles materially improve preservation of the real apparel SKU in a continuous fashion-shoot task, and at what point does adding references stop helping or create conflict?

This experiment does **not** assume a fixed optimal reference count.

## Prerequisites

1. Capture current Nano Banana Pro Spaces model tooltip/inspector and exact Reference Images maximum.
2. Supply the actual product references.
3. Build the product truth manifest from those references without inventing details.
4. Freeze MODEL_ID and LOCATION truth sources.
5. Freeze model/settings/resolution/aspect ratio/generation count/seed behavior where available.

## Candidate product truth roles

Instantiate only roles that exist in actual evidence:

- `G0 — CURRENT BASE / full on-body overall view`;
- `G1 — isolated/canonical overall garment view` if available;
- `G2 — alternate full view` (back/side/three-quarter selected because it exposes nonredundant product information, not because a named view is mandatory);
- `G3 — detail crop` of a critical product-defining region if needed;
- `G4 — material/texture detail` only if material character is not sufficiently resolved elsewhere;
- `G5 — neutral on-body fit view` only if fit is inadequately established by G0.

Do not create synthetic refs for this experiment. Use original authoritative truth images.

## Fixed inputs

- same Space/Page and Image Generator;
- same Nano Banana Pro selection and frozen settings;
- same MASTER version;
- same generator-local shot text per matched comparison;
- same MODEL_ID and LOCATION sources;
- same physical connection mechanism;
- same output count per condition;
- same product truth manifest and QC.

Resolved image mentions are held constant according to the current baseline; their effect is tested separately in `EXP-20260826-003`.

## Family A — same-count product-role value

Purpose: compare **information type** without changing product-reference count.

After the current baseline is established, add or substitute exactly one product source so compared conditions use the same total number of physical references.

Candidate matched comparisons, subject to available refs and cap:
- alternate full product view vs detail crop;
- isolated garment view vs on-body garment view;
- alternate construction-revealing view vs material-detail view.

Only run a pair when both sources are of adequate quality and each has a clear truth role.

### Primary outcome
Which single added/replaced product role produces the larger improvement in:
- Product Fidelity Score;
- critical invariant survival;
- redesign incidence;
- target-angle product observability.

## Family B — nested product-pack size

Purpose: measure the operational marginal benefit/conflict of additional authoritative product information.

Build a ranked nested pack after Family A identifies useful roles:
- `P1`: strongest single product truth source;
- `P2`: P1 + strongest nonredundant second source;
- `P3`: P2 + strongest nonredundant third source;
- continue only while the exact Spaces cap and credit budget allow and each source adds real information.

MODEL_ID and LOCATION remain fixed in every condition.

### Interpretation limitation
Because each additional reference also adds new information, this measures **pack-size performance**, not a pure causal “count only” effect. Do not conclude that N references are universally optimal.

## Shot set

Use at least the following matched shot families if compatible with the supplied truth:

1. **Global product view:** full/near-full body shot where overall cut/fit are judgeable.
2. **Angle stress:** a changed camera angle that makes information from an alternate product view relevant.
3. **Pose/drape stress:** a pose with meaningful body/leg articulation so folds/drape must change while construction and SKU details remain stable.
4. **Detail observability shot:** only if the series includes closer framing where critical details should remain visible.

Do not invent a shot that requires product information absent from truth refs.

## Predefined QC

Use `PRODUCT_FIRST_APPAREL_QC_V0_1.md`.

Primary:
- SKU identity hard gate;
- construction;
- proportions/cut;
- conditional pocket/seam/panel/waistband/closure/hardware invariants established from evidence;
- material character;
- fit;
- product-defining detail survival;
- redesign incidence;
- pose-dependent drape plausibility.

Secondary:
- model identity/body continuity;
- location fidelity;
- shot compliance;
- photographic realism.

## Repetition

Use multiple outputs per condition. Exact count is set after the current generator controls/cost are captured.

A consequential finding must be repeated on at least one second product/source case before promotion.

## Decision outcomes

- one truth role consistently adds product fidelity with acceptable conflict → retain as a bounded candidate for broader validation;
- marginal gain disappears after a pack size → treat larger pack as unnecessary for tested cases, not a universal cap;
- additional refs increase redesign/conflict → investigate role ambiguity/content conflict before blaming raw count;
- mixed results by shot family → retain shot-conditional behavior and test further;
- no material difference → prefer simpler authoritative pack.

No reference count or view becomes an OPERATIONAL_RULE from this experiment alone.
