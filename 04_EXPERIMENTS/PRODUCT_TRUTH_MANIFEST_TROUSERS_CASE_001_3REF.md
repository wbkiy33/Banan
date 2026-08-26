# PRODUCT TRUTH MANIFEST — TROUSERS CASE 001 — THREE-REFERENCE BASIS

**Date:** 2026-08-26  
**Status:** pre-experiment truth definition / current selected product basis  
**Scope:** current representative trousers case / Magnific Spaces + Nano Banana Pro

## Selected product truth references

### @TROUSERS_3Q
**Source:** user-supplied three-quarter / side-front full trouser image on 2026-08-26.

**Authority:**
- overall side/three-quarter silhouette and width;
- side-pocket opening geometry;
- waistband appearance from the side/front-side;
- ordinary wide-leg drape;
- ordinary relationship between the voluminous leg and the mostly concealed lower cuff;
- small side tab as a visible but non-gating detail.

### @TROUSERS_FRONT
**Source:** user-supplied direct front full trouser image on 2026-08-26.

**Authority:**
- primary global front product identity;
- very wide-leg proportions and front silhouette;
- overall length/volume relationship on body;
- elastic waistband with multiple parallel horizontal stitch/seam rows;
- two side-pocket openings;
- ordinary front drape and lower-leg volume;
- no externally visible drawstring/cord ends in the intended ordinary presentation.

### @TROUSERS_CUFF
**Source:** user-supplied lower-leg close-up under tension on 2026-08-26.

**Authority:**
- actual lower-cuff construction;
- a separate attached cuff/band around the ankle;
- the main trouser-leg fabric is much wider than the cuff and carries substantial volume above it;
- the wide main fabric folds/overhangs above the cuff;
- when the leg is lifted or fabric is pulled, the cuff can become clearly visible;
- the cuff itself is not to be reconstructed as a stereotypical outwardly gathered elastic jogger casing.

## Stable product invariants

### CRITICAL
1. Black, very wide, loose trousers.
2. Substantial leg volume is preserved; do not narrow/taper into standard joggers.
3. Elastic waistband remains visibly elastic and constructed.
4. Exactly two side pockets.
5. Side-pocket openings are slightly angled.
6. No back pockets.
7. Lower construction follows `@TROUSERS_CUFF`: separate cuff/band + much wider main leg above it; ordinary stance usually hides much of the cuff under the overhanging leg volume.

### MAJOR
8. Waistband shows multiple parallel horizontal stitch/seam rows.
9. Material remains black, smooth, matte-to-low-sheen, soft and substantially draping; exact textile composition remains UNKNOWN.
10. Pose-dependent folds may change naturally without changing the cut/construction.
11. Ordinary production presentation: do not expose drawstring/cord ends.

### NON-GATING
12. Small side tab label.

## Authority hierarchy inside the three trouser references

- `@TROUSERS_FRONT` controls global front identity and proportions.
- `@TROUSERS_3Q` complements it for side silhouette and pocket geometry.
- `@TROUSERS_CUFF` overrides less-clear full-view evidence specifically for lower-cuff construction.
- Differences in temporary folds between the references are pose-dependent and are not fixed product geometry.

## Reject conditions

Reject if visible when:
- silhouette becomes materially narrower or strongly tapered;
- lower finish becomes a stereotypical visible gathered elastic jogger casing;
- back pockets appear;
- extra pockets appear;
- side-pocket geometry is materially redesigned;
- waistband loses its elastic / multi-row construction when visible;
- product construction is aesthetically redesigned to satisfy pose/location/realism.

## Related

- `02_EMPIRICAL/OBS-20260826-009_THREE_TROUSER_REFERENCES_IN_MASTER.md`
- `04_EXPERIMENTS/PRODUCT_TRUTH_MANIFEST_TROUSERS_CASE_001.md`
- `04_EXPERIMENTS/PRODUCT_FIRST_APPAREL_QC_V0_1.md`
