# LEGACY_CONTEXT_EXTRACTION — P1

**Status:** extracted candidates; not current operational rules  
**Date:** 2026-08-25  
**Source set:** nine migrated files in `legacy/project_v2/`

## Purpose

Preserve useful production context from legacy while separating it from legacy authority, theory, stale external claims, and unvalidated workflow rules.

## Retained project context

### CTX-001 — Active problem domain
- Type: project context.
- Legacy support: `00_PROJECT_MAP.md`, `03_PROJECT_BRIEF.md`.
- Statement: the project is oriented to apparel visual generation/editing in Freepik Spaces with Nano Banana Pro, with high importance placed on preserving garment/SKU identity and building reusable workflows.
- Current status: independently consistent with current runtime scope; legacy is supporting provenance only.

### CTX-002 — Fidelity dimensions worth tracking
- Type: QC candidate set.
- Legacy support: `03_PROJECT_BRIEF.md`, files `10`, `14`, `15`.
- Candidate dimensions: overall silhouette, color, material/melange appearance, seams/panel lines, hardware/zipper/pullers, logos, trim/decorative elements, cuffs/hem, hood volume, garment length, pants taper, fit/drape.
- Current status: candidate QC dimensions, not claims about any particular SKU value.
- SKU-specific values/properties: UNKNOWN until provided by truth source.

### CTX-003 — Production usefulness criteria
- Type: project objective / evaluation context.
- Legacy support: `03_PROJECT_BRIEF.md`.
- Candidate criteria: output should be immediately usable in the active stack, preserve product identity, support predictable/reusable work, reduce avoidable iterations/manual repair, and fit downstream production flow.
- Current status: retain as objectives; they are not measured performance claims.

## Extracted empirical context

### CTX-004 — Generation/shortlist flow
- Type: legacy-derived USER_OBSERVATION.
- Structured record: `OBS-20260825-001` in `02_EMPIRICAL/USER_OBSERVATIONS.md`.
- Current status: needs-retest.

### CTX-005 — Post-generation fileflow
- Type: legacy-derived USER_OBSERVATION.
- Structured record: `OBS-20260825-002` in `02_EMPIRICAL/USER_OBSERVATIONS.md`.
- Current status: needs-retest.

## Reusable candidate patterns retained for later evaluation

These are **not** promoted rules:
- explicit reference-role mapping;
- explicit preserve/change-only/QC blocks in prompts;
- role-separated reference packs rather than unstructured source bundles;
- clean truth refs plus optional annotated clarification refs;
- shot-role/QC decomposition (hero/trust/detail/fit/lifestyle or equivalent);
- node/workflow documentation with explicit role, inputs, outputs, variables and QC;
- fixed vs variable prompt/workflow separation;
- branch/shortlist logic rather than treating every generated result as a next-stage truth anchor.

Each candidate must survive P2/P3/P4 and, where consequential evidence remains insufficient, P5.

## Explicitly not carried forward as current truth

- mandatory `garment lock → mannequin fit → person transfer → location compose` chain;
- fixed optimal reference count such as 2–3 or up to 4;
- mandatory canonical aliases such as `@OVERVIEW` / `@HOODIE` / `@PANTS`;
- claim that multi-step generation is always safer;
- claim that one collage/triptych is universally insufficient;
- fixed 50–85 mm prompt/lens rule for generative outputs;
- current Freepik node/control/limit claims from legacy research;
- marketplace requirements without a named target surface;
- CTR/CVR or sales uplift without project baseline;
- any actual SKU property not backed by a current truth source.

## Routing

- empirical observations → `02_EMPIRICAL/USER_OBSERVATIONS.md`;
- freshness-sensitive external claims → `03_RESEARCH/RESEARCH_BACKLOG.md`;
- unresolved workflow/prompt/reference hypotheses → P4/P5 candidate pool through `08_MIGRATION/CLAIM_LEVEL_AUDIT.md` and later experiment planning;
- no legacy candidate is written into runtime as a current rule during P1.
