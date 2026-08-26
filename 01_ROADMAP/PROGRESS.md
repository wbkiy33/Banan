# PROGRESS

**Last updated:** 2026-08-26

## Overall
Current phase: `P2 Empirical intake`

## Architecture review / applied working decisions — 2026-08-26
A user-requested architecture review identified material execution-complexity risks. Review record: `00_SYSTEM/ARCHITECTURE_REVIEW_20260826.md`.

The roadmap phase order remains unchanged, but subsequent change-control decisions have established a new **working SCHEME-002 candidate architecture** for final fashion synthesis. This is not a promoted OPERATIONAL_RULE and does not close P2.

## Architecture simplification proposal — 2026-08-26
`DEC-20260826-010` is **PROPOSED**, not accepted or implemented. It proposes hot-layer compression, one mutable owner per current-state type, a dedicated production-case layer, and startup reduction to at most three small routing/state files. The proposal was opened after continued post-review state drift confirmed that new chats can reconstruct obsolete or mixed current state even when they read repository files correctly.

No migration is applied by this proposal alone.

## Phase status
| Phase | Status | Notes |
|---|---|---|
| P0 Bootstrap | COMPLETE | governance/runtime bootstrap established |
| P1 Legacy migration | COMPLETE | migration/audit complete |
| P2 Empirical intake | IN PROGRESS | SCHEME-002 five-role synthesis architecture now active as working candidate; current trousers are being consolidated into persistent `@FASHION_PRODUCT`; product/reference behavior still requires controlled testing |
| P3 Fresh research | NOT STARTED | only narrow P2 blocker/product/reference research performed |
| P4 Contradiction audit | NOT STARTED | deferred |
| P5 Controlled experiments | NOT STARTED | plans/candidates only |
| P6 Knowledge synthesis | NOT STARTED | placeholders only |
| P7 Runtime vNext | NOT STARTED | bootstrap runtime only |

## Current accepted working decisions
- `DEC-20260826-001` — exact production surface = Magnific Spaces only.
- `DEC-20260826-002` — low-value namespace edge cases are not a general blocker.
- `DEC-20260826-003` — stable MASTER + generator-local shot text for the earlier workflow track.
- `DEC-20260826-004` — trousers/SKU fidelity is primary optimization/QC target.
- `DEC-20260826-006` — historical case-specific MASTER explicitly role-maps selected trouser truth refs.
- `DEC-20260826-007` — SCHEME-002 uses five semantic authorities: `@FASHION_PRODUCT`, `@FASHION_CHARACTER`, `@FASHION_ENVIRONMENT`, `@FASHION_STYLE`, `@FASHION_POSE`.
- `DEC-20260826-008` — `@FASHION_PRODUCT` is a persistent prepared authority; raw `@FPROD_SRC_*` references and the product-build prompt are temporary upstream preparation only.
- `DEC-20260826-009` — `@FASHION_CHARACTER` is a persistent prepared authority; raw person references and the character-build prompt are temporary upstream preparation only.

## Current SCHEME-002 working owner
- `runtime/UNIVERSAL_SCHEME_WORKING_SET.md`
- current final-synthesis MASTER: `06_PATTERNS/MASTER_FASHION_SYNTHESIS_FIVE_ROLE_V0_1_CANDIDATE.md`

### Five authorities
- `@FASHION_PRODUCT` — product/SKU truth.
- `@FASHION_CHARACTER` — person identity/body truth.
- `@FASHION_ENVIRONMENT` — environment + lighting truth.
- `@FASHION_STYLE` — photographic capture + all camera specification.
- `@FASHION_POSE` — current pose/performance.

## Current FASHION_PRODUCT work
The current black very-wide trousers are being consolidated upstream into one canonical persistent `@FASHION_PRODUCT` asset.

Active temporary build artifact:
- `04_EXPERIMENTS/FASHION_PRODUCT_TROUSERS_CASE_001_TEMP_BUILD.md`

Current chosen case target:
- one product-only horizontal triptych;
- exact front / true 90-degree side / exact rear;
- white neutral background;
- realistic three-dimensional garment volume on an invisible form;
- no visible person/mannequin/shoes/other clothing/environment;
- same identical SKU across all three views.

Important architecture boundary: the raw product references and their synthesis prompt do **not** remain in final SCHEME-002 synthesis after an accepted `@FASHION_PRODUCT` exists. They remain repository provenance only.

This does not establish triptych as the universally optimal product-reference format; that remains UNKNOWN / experiment-required.

## Current trousers product truth
Empirical provenance includes `OBS-20260826-011`.

Critical current-case constraints:
- black very wide loose sports trousers;
- extreme leg width/volume must not collapse into standard joggers;
- elastic multi-channel waistband;
- two side-entry/slightly angled pockets;
- no back pockets;
- **no drawstring or cord at all** and no related eyelets/grommets/tips;
- separate plain lower cuff/band;
- main leg is much wider than the cuff and normally hangs/blouses over it;
- do not reinterpret the bottom as gathered jogger elastic;
- small side tag is lower-priority product detail.

## Evidence boundary
- SCHEME-002 and the exact preparation formats are working architecture/candidates, not promoted operational rules.
- No fixed optimal reference count/order is established.
- Exact benefit of resolved image mentions vs physical Reference inputs remains UNKNOWN.
- Exact general optimum of single product view vs triptych/contact-sheet remains UNKNOWN.
- Exact current Nano Banana Pro Spaces Reference cap/settings remains UNKNOWN unless directly captured from the current UI.

No new apparel SKU OPERATIONAL_RULE was promoted.

## Planned tests retained
- `EXP-003` — Reference-only vs Reference+resolved image mentions.
- `EXP-004` — product truth role/pack behavior.
- `EXP-005` — Reference order sensitivity.
- `EXP-006` — product-preservation prompt contract.
- `EXP-007` — separate refs vs contact sheet.
- SCHEME-002 backlog in `runtime/UNIVERSAL_SCHEME_WORKING_SET.md`.

## Highest-value next task
1. Generate the current trousers triptych from the temporary product-build layer.
2. QC it against raw source truth; reject any SKU redesign.
3. If it passes, name/use that accepted image as persistent `@FASHION_PRODUCT`.
4. Continue preparation of the other SCHEME-002 authorities and execute matched exact-stack tests.

## Still required before P2 gate
- representative successful/failed current cases;
- actual reference-role/count behavior;
- mention-vs-Reference behavior;
- sequential degradation examples/counterexamples;
- apparel transfer successes/failures;
- enough executed evidence to make P2 conditions interpretable.

## Execution order
Finish P2 -> P3 -> P4 -> P5 -> P6 -> P7.
