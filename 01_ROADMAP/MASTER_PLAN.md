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
- [ ] legacy snapshot migrated;
- [ ] bootstrap audit passed.

## P1 — Legacy freeze and migration

Goal: сохранить текущий ChatGPT Project как исторический evidence layer и разобрать каждый файл.

Tasks:
- [ ] inventory all legacy files;
- [ ] copy available legacy files without semantic rewriting;
- [ ] classify each: retain / rewrite / split / deprecate / archive;
- [ ] identify contradictions and unsupported normative rules;
- [ ] extract still-useful claims as candidates, not automatic truth.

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

## P3 — Fresh external research

Goal: обновить модель Freepik Spaces + Nano Banana Pro на актуальные данные.

Research tracks:
- [ ] Freepik Spaces current UI and node behavior;
- [ ] Nano Banana Pro current capabilities/limits in Freepik;
- [ ] Google official Gemini/Nano Banana Pro documentation where applicable;
- [ ] multi-reference semantics and instruction framing;
- [ ] identity/subject preservation literature;
- [ ] sequential editing/resynthesis degradation;
- [ ] apparel/product photography and SKU fidelity;
- [ ] marketplace requirements only when target marketplace is specified.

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
