# EXP-20260826-006 — Product preservation prompt contract

**Date planned:** 2026-08-26  
**Status:** PLANNED / not executed  
**Phase:** P2 experiment candidate  
**Surface:** Magnific Spaces  
**Model:** Nano Banana Pro  
**Primary QC:** `PRODUCT_FIRST_APPAREL_QC_V0_1.md`

## Question

Which prompt framing better preserves a specific apparel SKU while allowing a new pose/camera shot:
1. a compact preserve/change-only product contract; or
2. an explicit critical-invariant product contract derived from the actual truth manifest?

Negative-heavy anti-redesign wording is not assumed superior and is deferred unless the first comparison exposes a specific redesign failure mode.

## Evidence basis

Official Google Gemini image-generation guidance:
- recommends detailed description of critical features for high-fidelity preservation;
- demonstrates “ensure ... remains completely unchanged” wording;
- demonstrates “keep everything the same, but change ...” iteration;
- recommends semantically positive desired-state descriptions rather than relying only on simple negative prompts.

This supports the candidate constructions but does not establish their relative performance in Magnific Spaces.

## Prerequisites

- actual product references supplied;
- product truth manifest complete;
- exact critical invariants known from evidence;
- fixed product reference pack;
- exact Nano Banana Pro Spaces settings frozen;
- reference-mention treatment fixed;
- one or more shot requests selected.

## Fixed inputs

- same exact reference images and order;
- same MASTER architecture except the product-preservation clause under test;
- same shot text;
- same model/settings/resolution/aspect ratio/output count;
- same seed(s) if available;
- same QC.

The experiment uses temporary prompt variants only. It does not rewrite/promote MASTER v1.2.

## Condition A — compact preserve/change-only contract

Semantic content:
- the product is priority #1;
- preserve the same SKU, construction, proportions/cut, material character and established product-defining details;
- change only the requested shot variables;
- allow physically necessary pose-dependent folds/drape;
- if shot request conflicts with product truth, preserve product truth and approximate the shot instead.

Keep the clause concise and avoid enumerating every visible micro-feature.

## Condition B — explicit critical-invariant contract

Use the same semantic boundary as A, but explicitly enumerate every **CRITICAL** product invariant from the truth manifest and any MAJOR invariant needed for the target shot.

Do not add descriptors that are not directly supported by the product evidence.

Keep pose-dependent folds/drape explicitly variable so invariant listing does not freeze the reference pose.

## Optional Condition C — anti-redesign-heavy wording

Run only if A/B still show a recurring redesign mode that can be named from evidence.

Add concise prohibitions targeted at that observed failure (for example: do not add/remove/move established product features) while preserving the same positive target-state contract.

Do not create a long generic negative list unrelated to observed failures.

## Shot families

At minimum test:
1. a normal series shot with moderate pose/camera change;
2. a stress shot where pose/view changes make product preservation harder but the required product truth is available.

## Predefined QC

Primary:
- Product Fidelity Score;
- SKU identity hard-fail rate;
- critical invariant survival;
- redesign incidence;
- construction/cut/material/fit preservation;
- drape plausibility without pose freezing.

Secondary:
- shot compliance;
- model identity/body continuity;
- location fidelity;
- photographic realism.

Also record **instruction rigidity**:
- whether a preservation clause prevents legitimate requested pose/camera change;
- whether output copies the reference pose/framing instead of preserving only product truth.

## Interpretation

- B improves critical-detail survival without increasing rigidity/conflict → explicit invariant contract remains a strong candidate;
- A performs equally with fewer failures/less rigidity → prefer compact contract for simplicity;
- B improves one product dimension but harms fit/drape/shot compliance → record trade-off, not winner;
- negative-heavy C helps only a known redesign failure → retain as targeted exception candidate, not universal prompt policy;
- mixed results → retain UNKNOWN and diagnose which invariants or shot families drive the difference.

No prompt version becomes an OPERATIONAL_RULE until repeated on a second product/source case and passed through promotion gate.
