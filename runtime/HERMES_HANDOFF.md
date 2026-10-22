# HERMES HANDOFF — minimal cross-agent execution contract

**Status:** PILOT / NOT VALIDATED FOR REPEATED EXECUTION
**Scope:** ChatGPT Banan (design/QC) ↔ Hermes (authorized local and Magnific execution) ↔ user (requirements/acceptance).

## Purpose
Pass one production task as a bounded specification, not a conversation history or repository dump. Git `wbkiy33/Banan` is the durable record for Banan's method and accepted case knowledge; the authorized PC stores actual image binaries. Hermes-specific technical instructions remain in its installed Skills. This document does not duplicate those Skills or authorize changes by itself.

## Read-on-demand
- For an existing case, resolve the active case using `runtime/SOURCE_INDEX.md` and read that `cases/<CASE_ID>/CASE.md`.
- Read `cases/<CASE_ID>/ASSETS.jsonl` if listed by the case; filter by `target`, `best_for`, content and required evidence. Open individual images only for unresolved questions.
- Never interpret textual image mentions like `@SKU_...` as confirmed Magnific node bindings. Hermes must verify actual node connections/IDs through its tool Skill if execution requires them.
- If Hermes cannot access Git (e.g., authorization absent), report the blocker. Never silently make an inconsistent second canonical catalog.

## Ticket — fields required only when relevant
- `case`: canonical current case
- `goal`: single requested output or preparation
- `sku_truth`: accepted PRODUCT source(s) and limits; separate incidental wearer/environment content
- `inputs`: asset IDs from case registry (not filename-only identifiers)
- `method`: authorized execution method / selected workflow
- `allowed_actions`: exact permitted changes, or READ_ONLY
- `QC`: task-specific factual and aesthetic acceptance gates
- `deliverable`: output IDs/paths or a short read-only diagnostic
- `cost_gate`: NEVER infer paid-generation permission from architecture approval

Not every field needs a paragraph. A one-screen ticket is preferred. A fresh task overrides only its explicitly named dimensions of existing case truth.

## Report — concise return to ChatGPT + user
1. Actual inputs used (stable asset IDs, resolved local files and, when applicable, Spaces creation/node IDs).
2. What was done and what was **not** done.
3. Output location/identifier and image/model settings if applicable.
4. Verifiable QC: pass/fail/unknown per active gate, with observed defects, not speculative mechanisms.
5. Costs quoted, paid actions explicitly approved/run, and blockers.
6. Only material reusable observations/corrected authority facts proposed for durable update. User acceptance is not automatically a universal tool rule.

## Pilot 1 — READ ONLY / NO PAID ACTIONS
For `cases/FASHION_CASE_003`, locate exactly:
- `STRONG-RED-DSC00595` — red jacket, frontal SKU
- `STRONG-RED-DSC00576` — black trousers, frontal SKU

Use the case ASSETS registry to resolve both current filenames and paths under the STRONG family image root. Verify both files exist on the authorized PC and optionally that their SHA-256 matches the registry. Report succinctly what each image visibly establishes and cannot establish, and whether Hermes can independently read current case and asset metadata from Git. Do not change the Hermes project boundary, any Skill, a Magnific graph, source files, or the registry. Do not create images or run generators.

**Success:** Hermes correctly resolves the two IDs using the existing registry, confirms file state, recognizes scope/limitations, and returns a concise checkable report without redundant exploration.
