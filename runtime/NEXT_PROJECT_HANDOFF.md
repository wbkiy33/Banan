# NEXT_PROJECT_HANDOFF

**Status:** bootstrap handoff
**Date:** 2026-08-25

## Repository
`wbkiy33/Banan`

## What has been completed

- repository architecture;
- source-of-truth contract;
- authority/evidence taxonomy;
- change-control protocol;
- roadmap P0–P7;
- empirical/research/experiment layers;
- knowledge-domain shells;
- candidate pattern registry;
- bootstrap runtime;
- architecture audit;
- decisions suspending automatic legacy authority;
- migration of all nine legacy files available in the bootstrap context;
- archive integrity registry (7 byte-identical, 2 explicitly marked non-byte-identical text copies);
- inventory of additional legacy files referenced by the old map but not available;
- preliminary file dispositions and contradiction inventory;
- explicit separation between temporary rebuild/orchestrator instructions and final P7 production instructions.

## What has NOT been done intentionally

- no full user empirical interview;
- no fresh external research program;
- no controlled experiments;
- no final behavior model;
- no final production Instructions;
- no automatic promotion of old workflow rules;
- P1 claim-level legacy audit is not yet complete;
- additional missing legacy files have not been reconstructed or assumed to exist.

## Immediate next phase

Finish `P1 Legacy freeze and migration`, then proceed to `P2 Empirical intake` and `P3 Fresh external research` according to `01_ROADMAP/MASTER_PLAN.md`.

## First-read order for a new ChatGPT Project

1. `README.md`
2. `runtime/PROJECT_CARD.md`
3. `runtime/SOURCE_INDEX.md`
4. `runtime/INSTRUCTION_LIFECYCLE.md`
5. `01_ROADMAP/PROGRESS.md`
6. `01_ROADMAP/MASTER_PLAN.md`
7. `00_SYSTEM/AUTHORITY_AND_EVIDENCE.md`
8. `00_SYSTEM/WORKING_PROTOCOL.md`
9. `00_SYSTEM/CHANGE_CONTROL.md`

## Critical behavioral requirement for future project instructions

The future ChatGPT Project must use the repository actively, not merely cite it. It must:
- read current repository state before substantial project work;
- write durable observations/research/decisions back into the correct layer;
- update `PROGRESS.md` when phase gates change;
- keep runtime minimal;
- never silently resolve source conflicts;
- distinguish observation from explanation;
- treat repository files, not conversation memory, as the durable continuation mechanism.

## Next user task

The next instruction-writing task should create the **temporary REBUILD / ORCHESTRATOR Project Instructions** that operate the repository and execute P1→P7. They are not the final production runtime.

The **final production Project Instructions** are generated and validated at P7, after empirical intake, fresh research, contradiction audit, experiments and synthesis. See `runtime/INSTRUCTION_LIFECYCLE.md`.
