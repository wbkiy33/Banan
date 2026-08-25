# INSTRUCTION_LIFECYCLE

**Status:** authoritative bootstrap distinction  
**Created:** 2026-08-25

Banan requires two different ChatGPT instruction layers at different lifecycle stages. They must not be confused.

## 1. REBUILD / ORCHESTRATOR PROJECT INSTRUCTIONS

**When:** immediately after repository bootstrap.  
**Purpose:** run the rebuild program itself.

These instructions must make the new ChatGPT Project:
- connect to and actively use `wbkiy33/Banan` as durable source of truth;
- read roadmap/progress/governance before substantial work;
- execute P1 → P7 in order unless a recorded decision changes the plan;
- conduct structured empirical intake with the user;
- perform fresh external research;
- write evidence into the correct repository layer;
- design and track experiments;
- update progress and decision records;
- avoid treating bootstrap candidate patterns as validated rules;
- keep conversations as working surfaces and persist durable outcomes to Git.

This instruction set is temporary orchestration logic. It is expected to be retired/superseded when the rebuild is complete.

## 2. FINAL PRODUCTION RUNTIME INSTRUCTIONS

**When:** P7, after evidence synthesis and validation.  
**Purpose:** efficient everyday production work after the knowledge rebuild.

These instructions should be substantially smaller. They should:
- load only the minimal runtime context;
- use validated/working rules with traceable scope;
- route SHOT/PIPE/other task types according to final knowledge architecture;
- consult research/legacy only when needed;
- preserve repository writeback for meaningful new evidence and evolution;
- avoid carrying rebuild interview/research procedure into every production task.

## Consequence

The next user-requested ChatGPT Project Instructions should be the **REBUILD / ORCHESTRATOR** instructions, not the P7 final production runtime.

P7 remains responsible for generating and validating the final production instructions and marking the rebuild/orchestrator instructions as superseded.
