# DEC-20261110-019 — Banan methods, independent product truth, Hermes execution bridge

**Status:** ACCEPTED (user requirement 2026-11-10)
**Date:** 2026-11-10
**Scope:** durable ownership, evidence routing, cross-agent execution boundary.

## Decision
1. **Banan** owns transferable methods for high-quality product media generation: research, bounded observations/experiments, reusable prompt/reference/workflow/QC contracts, evaluation and promotion. Current execution focus remains apparel still images in Magnific Spaces + Nano Banana Pro. Video and other media may enter as researched/tested domains; this decision does not assert their technical support or readiness.
2. **Each product workspace** owns its own SKU, garment details, source files, people selected for that product, accepted reference assets, current brief, generation runs, prompts/settings/outputs, QC/acceptance and production status. Its entrypoint must identify the current authoritative documents and storage. It may use Notion or local files, but every mutable fact must have one stated owner. A ChatGPT or Hermes conversation is not the owner merely because it discussed a product.
3. **Hermes** is an execution/inspection agent with separate projects and skills. Its `product-fashion-studio` and `magnific-spaces` skills are execution adapters, not a competing source of general methodology or SKU truth. Banan/GitHub owns accepted transferable method rules. The product workspace owns product truth; the local material laboratory may own its material evidence. Hermes has to fetch the selected current context, not rely on latent/session memory.
4. The user's product-specific creative and acceptance decisions take priority in that product. ChatGPT Banan helps design/evaluate transferable methods and may participate in product runs using explicitly fetched product context. Do not import product details from unrelated cases or automatically copy product material to Banan.
5. Record an **evidence handback** for material production findings in the product run first (actual sources and roles, selected model/graph settings, prompt, output identifiers, observed QC, user acceptance, changed variables and scope). Banan keeps a compact, traceable, case-neutral lesson with a pointer to the primary run, not the product brief or image library.
6. Promote successful approaches only with stated evidence and conditions. Retain narrowly useful failures/contradictions as diagnostic evidence; a positive-only evidence archive would conceal known failure boundaries. A successful product image is not proof of a universal method.
7. The shared bridge is an explicit **task handoff + readback**, not assumed automatic sync: identify product project/entrypoint, task and reference authorities, permitted actions and cost gate; Hermes checks live inputs and returns a verifiable result. Git changes do not automatically rewrite ChatGPT Project Instructions or Hermes approved skills. Update and verify their installed versions through their supported workflows.
8. Keep existing `cases/FASHION_CASE_001..003` as **legacy/transitional provenance** until product owners receive and verify their necessary current information. Do not delete them or silently claim migration complete. Do not record new mutable product truth in Banan. If an unmigrated old case is required, consult it read-only as historical fallback and explicitly reconcile against the live product workspace before treating it as current.

## Evidence
- Existing Banan ownership and Hermes handoff in `runtime/PROJECT_CARD.md`, `runtime/HERMES_HANDOFF.md`.
- Live Hermes audit on 2026-11-10: separate named product projects; local `product-fashion-studio` / `magnific-spaces` skills; `E:/01_Workspaces/!Товары/GENERATION_EXPERIENCE.md` and `E:/01_Workspaces/MATERIAL LAB/`. These were not automatically merged with Banan Git.
- User's explicit separation requirement 2026-11-10.

## Alternatives considered
- Keep all product cases in Banan: rejected for duplication and topic leakage.
- Duplicate full Banan methodology into each Hermes/product project: rejected for drift.
- Use only Hermes session memory/skill self-learning: rejected as independently mutable and hard to verify.
- Create a new global product database/repository immediately: deferred; use the existing per-product owners and add a shared product index only if discoverability requires one.

## Consequences
- Normal production starts from the **product workspace**, then loads only relevant Banan method(s). General-method tasks start in Banan and do not require loading a specific SKU.
- The local `GENERATION_EXPERIENCE.md` is a cross-product observation/index and referral to primary runs, **not** a second canonical set of accepted Banan methods.
- Transitional older Banan cases remain discoverable but are not the destination for new product-state writes.
- Track method validation separately from product image acceptance. No new paid/cloud action is implied.

**Supersedes:** only the prior convention that current mutable SKU/case truth belongs in Banan `cases/`; earlier method/evidence decisions remain applicable.
