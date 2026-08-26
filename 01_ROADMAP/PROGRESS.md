# PROGRESS

**Last updated:** 2026-08-26

## Overall
Current phase: `P2 Empirical intake`

## Architecture review — 2026-08-26
A user-requested architecture review identified material execution-complexity risks: oversized/redundant startup context, duplicated mutable state with observed drift, case-specific state leaking into governance/runtime, split decision namespace, prompt-version proliferation, and a mismatch between the strict P2→P5 waterfall and the iterative evidence process already occurring.

Review record: `00_SYSTEM/ARCHITECTURE_REVIEW_20260826.md`.

**No architecture/phase/workflow change has been applied by the review.** The current plan remains authoritative until a change-control decision accepts, rejects or modifies the proposed simplification package.

## Phase status
| Phase | Status | Notes |
|---|---|---|
| P0 Bootstrap | COMPLETE | governance/runtime bootstrap established |
| P1 Legacy migration | COMPLETE | migration/audit complete |
| P2 Empirical intake | IN PROGRESS | three selected trousers truth refs now explicitly role-defined; MASTER v1.4 active candidate; product/reference behavior still requires controlled testing |
| P3 Fresh research | NOT STARTED | only narrow P2 blocker/product research performed |
| P4 Contradiction audit | NOT STARTED | deferred |
| P5 Controlled experiments | NOT STARTED | plans/candidates only |
| P6 Knowledge synthesis | NOT STARTED | placeholders only |
| P7 Runtime vNext | NOT STARTED | bootstrap runtime only |

## Current accepted decisions
- `DEC-20260826-001` — exact production surface = Magnific Spaces only.
- `DEC-20260826-002` — low-value namespace edge cases are not a general blocker.
- `DEC-20260826-003` — stable MASTER + shot-specific text in Image Generator local Prompt; no separate CURRENT_SHOT Text node.
- `DEC-20260826-004` — trousers/SKU fidelity is primary optimization/QC target.
- `DEC-20260826-006` — active MASTER must explicitly describe the three selected trouser truth references with distinct authority roles; supersedes DEC-005 for active case-specific MASTER wording.

## Current empirical/product evidence
- `OBS-20260826-007` — product/SKU priority #1.
- `OBS-20260826-008` — high-leverage trouser invariants and known cuff failure.
- `OBS-20260826-009` — user correction: the three supplied trouser images must be explicitly described in MASTER.
- `PRODUCT_TRUTH_MANIFEST_TROUSERS_CASE_001_3REF` — current selected three-reference product basis.

## Active MASTER candidate
- `06_PATTERNS/MASTER_CONTINUOUS_ON_LOCATION_V1_4_THREE_TROUSER_REFS_CANDIDATE.md`

Historical comparison:
- v1.3 product-first generic-detail wording;
- v1.2 generator-local-shot candidate;
- v1.1 historical candidate.

## Active three-reference trouser truth
- `@TROUSERS_FRONT` — primary global front identity, very-wide silhouette/proportions, waistband/front pocket structure and ordinary lower-leg drape.
- `@TROUSERS_3Q` — complementary side/three-quarter silhouette, side-pocket geometry and ordinary cuff concealment.
- `@TROUSERS_CUFF` — authoritative lower-cuff construction: separate attached cuff/band with much wider main trouser fabric above it; cuff may become clearly visible under tension/lift but is normally partly hidden by overhanging leg volume.

Additional stable constraints:
- black very wide loose trousers;
- elastic waistband with multiple parallel horizontal stitch/seam rows;
- exactly two slightly angled side pockets;
- no back pockets;
- no exposed drawstring/cord ends in ordinary series shots;
- do not reinterpret lower finish as stereotypical outwardly gathered elastic jogger casing;
- small side tab is non-gating.

## Active workflow
```text
Visual truth images -> Image Generator / Reference
MASTER Text -> resolved @MASTER mention

Image Generator local Prompt:
@MASTER
КАДР
<shot-specific text>
```

For v1.4 mention-treatment candidate, the three trouser image nodes are named/resolved as `@TROUSERS_FRONT`, `@TROUSERS_3Q`, `@TROUSERS_CUFF` while remaining physical Reference inputs.

## Evidence boundary
Explicit semantic role descriptions are now the user-required active candidate contract. This does **not** prove that resolved image mentions improve fidelity beyond physical Reference input; `EXP-003` remains required.

No fixed optimal reference count/order is established. Exact current Nano Banana Pro Spaces Reference cap/settings remain UNKNOWN.

No new apparel SKU OPERATIONAL_RULE was promoted.

## Planned tests retained
- `EXP-003` — Reference-only vs Reference+resolved image mentions.
- `EXP-004` — product truth role/pack behavior.
- `EXP-005` — Reference order sensitivity.
- `EXP-006` — prompt-contract framing.
- `EXP-007` — separate refs vs contact sheet.

## Highest-value next task
1. Implement the three trouser references as separate Magnific image nodes with the v1.4 role names/mentions.
2. Physically connect them to Image Generator Reference with BASE/MODEL_ID/LOCATION subject to the exact current Spaces cap.
3. Capture current Nano Banana Pro model tooltip/settings.
4. Execute matched product-first tests; record rejects and winners.

## Still required before P2 gate
- representative successful/failed current cases;
- actual reference-role/count behavior;
- mention-vs-Reference behavior;
- sequential degradation examples/counterexamples;
- apparel transfer successes/failures;
- enough executed evidence to make P2 conditions interpretable.

## Execution order
Finish P2 -> P3 -> P4 -> P5 -> P6 -> P7.
