# MASTER_PLAN — Banan vNext bootstrap and rebuild

**Status:** active plan
**Started:** 2026-08-25

## Цель

Полностью перестроить knowledge system до следующего production cycle, сохранив legacy, извлекая пользовательский опыт, обновляя external facts и формируя новый минимальный runtime только после проверки.

## P0 — Repository bootstrap

**Goal:** создать структуру, authority model, evidence taxonomy, рабочий protocol и placeholders.

Exit criteria:
- [x] repository exists;
- [x] source-of-truth role defined;
- [x] repository map defined;
- [x] evidence taxonomy defined;
- [x] working/change protocols defined;
- [x] empirical/research/experiment/knowledge/runtime layers created;
- [x] candidate patterns separated from validated rules;
- [x] migration plan and legacy inventory created;
- [x] bootstrap audit passed.

**Status:** COMPLETE.

## P1 — Legacy freeze and migration

Goal: сохранить текущий ChatGPT Project как исторический evidence layer и разобрать каждый файл.

Tasks:
- [x] initial inventory of currently available legacy files;
- [x] copy all nine currently available legacy files into `legacy/project_v2/`;
- [x] record archive integrity and original checksums;
- [x] create preliminary file-level disposition;
- [x] inventory additional files referenced by legacy map without reconstructing them;
- [x] create preliminary contradiction/authority inventory;
- [x] decide which missing legacy files, if any, must be obtained;
- [x] perform claim-level audit of migrated legacy files;
- [x] classify extracted claims: retain / rewrite / split / deprecate / archive;
- [x] identify stale external claims for P3 refresh;
- [x] extract still-useful production observations/context as candidates, not automatic truth.

Exit criterion: no current rule depends on an uncatalogued legacy source, and all migrated legacy claims that could affect vNext have an explicit status/disposition.

**Status:** COMPLETE. Gate evidence: `08_MIGRATION/CLAIM_LEVEL_AUDIT.md`, `08_MIGRATION/MISSING_LEGACY_REFERENCES.md`, `08_MIGRATION/LEGACY_CONTEXT_EXTRACTION.md`, `02_EMPIRICAL/USER_OBSERVATIONS.md`, `03_RESEARCH/RESEARCH_BACKLOG.md`.

## P2 — Empirical intake

Goal: собрать production experience пользователя системно.

Tasks:
- [ ] conduct structured interview;
- [ ] capture recent MASTER + CURRENT SHOT experience;
- [ ] capture sequential degradation observations;
- [ ] capture reference-count/reference-role observations;
- [ ] capture successful/failed apparel transfer patterns;
- [ ] separate observations from explanations;
- [ ] create experiment candidates.

### Active foundational blocker

Per `DEC-20260826-001`, current production is exclusively **Magnific Spaces** (formerly Freepik Spaces). Before prompt-quality comparisons are treated as clean experiments, resolve the narrow surface-semantics blocker around Text nodes, dynamic `@mentions`, node naming/binding scope, Reference inputs and the Nano Banana Pro Image Generator feature surface. This does not close P2 or make P3 generally active; it prevents a higher-order workflow confounder from contaminating P2/P5 evidence.

Foundation record: `03_RESEARCH/MAGNIFIC_SPACES_FOUNDATION_TEXT_REFERENCES_IMAGE_GENERATOR.md`.

Exit criterion: major recurring practices/failures are represented as structured OBS records with known conditions and open questions, and no known foundational surface-binding confounder makes the captured prompt/reference conditions uninterpretable.

## P3 — Fresh external research

Goal: обновить модель **Magnific Spaces + Nano Banana Pro** на актуальные данные.

Research tracks:
- [ ] Magnific Spaces current UI and node behavior, researched sequentially by node family;
- [ ] Nano Banana Pro current capabilities/limits in Magnific Spaces, distinct from standalone Magnific/API surfaces;
- [ ] Google official Gemini/Nano Banana Pro documentation where applicable;
- [ ] multi-reference semantics and instruction framing;
- [ ] identity/subject preservation literature;
- [ ] sequential editing/resynthesis degradation;
- [ ] apparel/product photography and SKU fidelity;
- [ ] marketplace requirements only when target marketplace is specified.

Exit criterion: all high-impact current claims in the project have fresh provenance or are explicitly UNKNOWN.

## P4 — Contradiction audit

Goal: legacy vs empirical vs current official docs vs scientific literature.

Outputs:
- [ ] contradiction matrix;
- [ ] stale facts list;
- [ ] unsupported rules list;
- [ ] confirmed working rules;
- [ ] unknowns requiring experiments.

## P5 — Controlled experiments

Priority experiment families (provisional):
- [ ] operational instruction vs target-state/relational framing;
- [ ] monolithic master vs MASTER + CURRENT SHOT;
- [ ] 1/2/3/+ refs with explicit role mapping;
- [ ] original truth refs vs previous-output anchor;
- [ ] linear edit chain vs sibling branches from trusted anchor;
- [ ] reference hierarchy formulations;
- [ ] photograph restoration/re-photograph framing after synthetic degradation.

Surface-binding tests required to make these experiments interpretable are handled first under the P2 foundational blocker, not counted as prompt/model-effect evidence.

## P6 — Knowledge synthesis

- [ ] behavior model;
- [ ] reference semantics;
- [ ] prompt framing rules;
- [ ] preservation/regeneration rules;
- [ ] apparel SKU fidelity rules;
- [ ] photography continuity rules;
- [ ] Spaces workflow patterns;
- [ ] QC model.

## P7 — Runtime vNext

- [ ] rewrite PROJECT_CARD;
- [ ] rewrite SOURCE_INDEX;
- [ ] generate CURRENT_RULES only from promoted knowledge;
- [ ] generate KNOWN_UNKNOWNS;
- [ ] write new ChatGPT Project Instructions;
- [ ] validate runtime against representative tasks;

## Completion criterion

Проект считается rebuilt только когда новый runtime не зависит от старых policy-файлов как от authority и каждое важное current rule трассируется к evidence.
