# INSTRUCTION_LIFECYCLE

**Status:** authoritative bootstrap distinction  
**Created:** 2026-08-25  
**Updated:** 2026-08-26

Banan requires two different ChatGPT instruction layers at different lifecycle stages. They must not be confused.

## 1. REBUILD / ORCHESTRATOR PROJECT INSTRUCTIONS

**When:** immediately after repository bootstrap.  
**Purpose:** run the rebuild program itself.

These instructions must make the new ChatGPT Project:
- connect to and actively use `wbkiy33/Banan` as durable source of truth;
- start only from `01_ROADMAP/PROGRESS.md`, `runtime/PROJECT_CARD.md` and `runtime/SOURCE_INDEX.md`, then load governance/roadmap/evidence files only when routed by the actual task;
- resolve the current phase only from `PROGRESS.md` and follow the rebuild gates/procedure when phase work is material;
- conduct structured empirical intake with the user;
- perform fresh external research when current external facts are required;
- write evidence into the correct repository layer;
- design and track experiments when evidence requires them;
- update progress and decision records when their canonical state actually changes;
- avoid treating bootstrap candidate patterns as validated rules;
- keep conversations as working surfaces and persist durable outcomes to Git.

This instruction set is temporary orchestration logic. It is expected to be retired/superseded when the rebuild is complete.

## 2. FINAL PRODUCTION RUNTIME INSTRUCTIONS

**When:** P7, after evidence synthesis and validation.  
**Purpose:** efficient everyday production work after the knowledge rebuild.

These instructions should be substantially smaller. They should:
- load only the minimal runtime context;
- use validated/working rules with traceable scope;
- route production task types according to final knowledge architecture;
- consult research/legacy only when needed;
- preserve repository writeback for meaningful new evidence and evolution;
- avoid carrying rebuild interview/research procedure into every production task.

## Consequence

Until P7 completion, the external ChatGPT Project Instructions should match `runtime/REBUILD_ORCHESTRATOR_INSTRUCTIONS.md`, not an older bootstrap instruction set and not the P7 final production runtime.

P7 remains responsible for generating and validating the final production instructions and marking the rebuild/orchestrator instructions as superseded.
