# DEC-20260825-001 — Repository is the durable source of truth

**Status:** accepted
**Date:** 2026-08-25

## Decision

Use `wbkiy33/Banan` as the durable versioned source of truth for project knowledge, evidence, decisions, experiments and runtime context.

## Context

The prior ChatGPT Project accumulated policy, research, prompt patterns and user experience in the same active context. This made provenance, freshness, deprecation and contradiction handling difficult.

## Consequences

- chats may generate new observations and hypotheses but should not be the sole long-term owner of important knowledge;
- current working rules must live in the repository;
- runtime context for future ChatGPT projects is derived from the repository;
- Git history becomes part of change traceability;
- legacy material remains accessible but does not automatically retain authority.
