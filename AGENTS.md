# Banan — Hermes working entrypoint

This Git checkout is the **working copy** of the canonical methodology repository `wbkiy33/Banan` (`main`). It is also the primary folder of the Hermes project `banan`. It is **not** the repository of all products, and the Hermes project selection does not determine SKU truth.

## Startup and freshness
1. Check the repository checkout and remote freshness. For task-relevant current facts use GitHub `main`; if local branch differs, fetch and fast-forward only when the working tree is clean. Never silently overwrite local work or assume an offline cache is current. Clearly disclose an inaccessible remote.
2. Read **only** `01_ROADMAP/PROGRESS.md`, `runtime/PROJECT_CARD.md`, `runtime/SOURCE_INDEX.md` first. Follow the router for task-specific method content.
3. For a handoff/execution involving Hermes, read `runtime/HERMES_HANDOFF.md`. The controlling architecture boundary is `DEC-20261110-019` in `00_SYSTEM/DECISIONS/`.

## Product route — source of truth stays outside Banan
When the user names a product (STRONG, WINTER, AdiLine, etc.), resolve its **actual local product workspace** via the installed Hermes project registry or the user's supplied directory. Verify the folder exists. First inspect the product's existing navigation entrypoint (`PROJECT.md`, `WORKSPACE.md`, or `AGENTS.md`, as actually present); follow **its declared external source-of-truth** (e.g. Notion Product Root/Current State) and only the linked brief/source/run/QC owners as needed. Do not create a second entrypoint merely to fit a template. If a page or source is inaccessible, report that limit instead of treating local folder content as current. If no entrypoint exists, inspect the relevant folder narrowly; do not infer another product's specifications or create bureaucracy automatically.
- The **product workspace** owns real garment/SKU/person facts, physical files, selected references, actual prompts and outputs, user acceptance and production status. Banan owns only transferable media-generation methods, evidenced observations and reusable contracts.
- Hermes's `product-fashion-studio` and `magnific-spaces` skills are execution adapters. Load their relevant parts only when needed. Separate material evidence may come from `E:/01_Workspaces/MATERIAL LAB/README.md` where applicable. Skills, memory, and prior chats are **not** authoritative substitutes for current Git/product owners.
- Historical `cases/FASHION_CASE_001..003` in Banan are **transitional provenance only**, not the default present product state.

## Execute and learn
Before operations: establish deliverable, actual reference roles/trust boundaries, exact paths/Spaces connections, allowable changes and QC. Preserve originals. Do **not** upload unrelated files, run paid generations or publish without explicit task-specific permission and fresh cost/scope check.
For meaningful work, record inputs/prompt/model/settings/output IDs and frame-level QC/acceptance in that **product's run** first. Send a compact evidence handback: what was done, verified vs unknown, result, costs if any, changes and a bounded reusable lesson with a pointer to the primary run. Store only approved, evidence-scoped methodology in Banan; no bulk SKU imports.
Do not automatically create a new Hermes profile, skill, project, database, Space or staging chain for each SKU.
