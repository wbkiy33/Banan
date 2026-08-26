# DEC-20260825-001 — Repository is the durable source of truth

**Status:** accepted  
**Date:** 2026-08-25

## Decision
Use `wbkiy33/Banan` as the durable versioned source of truth for project knowledge, evidence, decisions, experiments and runtime context.

## Context
The prior ChatGPT Project accumulated policy, research, prompt patterns and user experience in the same active context, making provenance, freshness, deprecation and contradiction handling difficult.

## Consequences
- chats are working surfaces, not sole long-term owners of important knowledge;
- current working state must be persisted to canonical repository owners;
- Git history provides change traceability;
- legacy material remains accessible but does not automatically retain authority.

## Migration note
Moved from the former lowercase `00_SYSTEM/decisions/` namespace under `DEC-20260826-010`; substantive historical meaning is unchanged.
