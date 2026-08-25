# DEC-20260825-002 — Legacy authority is suspended in vNext

**Status:** accepted
**Date:** 2026-08-25

## Decision

Files from the previous ChatGPT Project are preserved as legacy evidence/reference material but do not automatically govern vNext.

## Context

The prior project contains useful research, production context and prompt/workflow patterns, but also freshness-sensitive UI claims, proposed files labeled authoritative, and workflow assumptions that may have been promoted too early.

A concrete example is the mandatory `garment lock → mannequin fit → person transfer → location compose` sequence. It remains a workflow candidate until revalidated.

## Consequences

- legacy content is migrated without semantic rewriting;
- every legacy file receives disposition during P1;
- useful claims are promoted through current evidence taxonomy;
- contradictions are preserved and audited rather than silently harmonized;
- no future ChatGPT runtime should load legacy policy by default.
