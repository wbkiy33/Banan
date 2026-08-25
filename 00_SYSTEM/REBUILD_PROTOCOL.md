# REBUILD_PROTOCOL

**Status:** authoritative rebuild procedure
**Scope:** temporary P1→P7 rebuild lifecycle

This file contains the detailed rebuild workflow. Project Instructions should remain compact and point here rather than duplicating this material.

## Global phase rules

1. Resolve current phase from `01_ROADMAP/PROGRESS.md`.
2. Read only the sources needed for that phase.
3. Do not close a phase until its exit criteria in `MASTER_PLAN.md` are satisfied.
4. Persist evidence before synthesis.
5. Persist synthesis before promoting runtime rules.
6. Record material architecture/rule changes through `CHANGE_CONTROL.md`.
7. `wbkiy33/Banan` is an actively managed repository for this project. Durable results must be written into the repository in the same working cycle. A phase gate that requires persistence cannot close until the corresponding Git changes actually exist.
8. Do not use a read-only or patch-only fallback as a normal operating mode. A failed Git write is an execution blocker to diagnose and resolve, not permission to leave durable state only in chat.

## P1 — Legacy freeze and migration

Purpose: preserve legacy provenance without inheriting legacy authority.

Actions:
- audit migrated files at claim level;
- identify every claim capable of affecting vNext;
- classify each as RETAIN / REWRITE / SPLIT / DEPRECATE / ARCHIVE / REFRESH / UNKNOWN;
- separate production context and USER_OBSERVATION from prior theory/policy;
- flag freshness-sensitive external claims for P3;
- do not reconstruct missing files from filenames, memory, or inference;
- decide whether each missing legacy source must be obtained or can be formally abandoned;
- maintain explicit contradiction/authority notes.

Exit: no current vNext rule depends on uncatalogued legacy material; consequential migrated claims have explicit disposition/status.

## P2 — Empirical intake

Purpose: convert real production experience into structured evidence without forcing the user to speak in schema form.

The user may report experience freely and out of order. Normalize meaningful observations into empirical records. Capture when available:
- task/context and exact surface;
- inputs/references;
- prompt/workflow condition;
- observed result;
- what improved/degraded;
- repeatability/frequency;
- counterexamples;
- possible confounders;
- confidence in the observation;
- separate candidate INFERENCE/HYPOTHESIS.

Do not dispute USER_OBSERVATION as if it were a causal theory. Record the observation, then assess explanations separately. Missing noncritical fields become UNKNOWN rather than blockers.

Priority families currently include MASTER + CURRENT SHOT, sequential degradation, reference count/roles, truth refs vs generated anchors, person/garment/location continuity, successful/failed apparel transfers, and preservation/regeneration wording.

Exit: major recurring practices/failures are represented as structured observations with conditions and open questions.

## P3 — Fresh external research

Purpose: refresh high-impact external claims.

For current product/UI/model facts use fresh web research, prioritizing:
1. official Freepik sources for the exact surface;
2. official Google/Gemini sources where applicable, with surface distinction;
3. peer-reviewed research for general mechanisms/evaluation;
4. strong professional secondary sources;
5. community evidence only as anecdotal leads.

For consequential sources record:
- title/source/URL or stable ID;
- publication/update date if available;
- verification date;
- exact model/surface/version scope;
- claims supported;
- limitations/ambiguities;
- authority type;
- freshness requirement.

Always distinguish hard limit, documented capability, UI availability, vendor recommendation, evidence from our stack, inference, and operational rule.

Do not use research on another architecture as proof of Nano Banana Pro internals.

Exit: high-impact current claims have fresh provenance or explicit UNKNOWN status.

## P4 — Contradiction audit

Compare:
- legacy claims;
- USER_OBSERVATION;
- EXTERNAL_FACT;
- EXPERIMENT_RESULT;
- relevant scientific evidence;
- candidate patterns.

Produce:
- contradiction matrix;
- stale-facts list;
- unsupported-rules list;
- supported working-rule candidates;
- unresolved UNKNOWNs;
- experiment requirements.

Do not manufacture consensus. Preserve material disagreement and explain the strongest current conclusion with scope and evidence.

## P5 — Controlled experiments

Use experiments where a consequential decision remains unresolved.

Requirements:
- define question/hypothesis before outputs;
- vary one principal factor per test family where practical;
- control truth refs and other relevant inputs;
- define QC/failure criteria before judging;
- record exact prompt/reference/settings versions available to the user;
- separate aesthetic preference from fidelity/QC;
- retain rejects as evidence;
- do not infer causality from one attractive winner.

Provisional families:
- operational wording vs target-state/relational framing;
- monolithic master vs MASTER + CURRENT SHOT;
- 1/2/3/+ refs with role mapping;
- original truth refs vs generated anchor;
- linear edit chain vs sibling branches from trusted anchor;
- reference hierarchy formulations;
- restoration/re-photograph framing after synthetic degradation.

Experiments about Freepik/Nano Banana Pro must run in the user's actual stack. If ChatGPT cannot operate Freepik, design the test precisely, have the user run it, ingest outputs/notes, and persist results.

## P6 — Knowledge synthesis

Promote only through `AUTHORITY_AND_EVIDENCE.md`.

An OPERATIONAL_RULE requires:
- exact scope;
- traceable evidence;
- confidence;
- known exceptions/risks;
- review/falsification trigger;
- relation to superseded rules where relevant.

Synthesize roadmap domains: behavior model, reference semantics, prompt framing, preservation/regeneration, apparel SKU fidelity, photography continuity, Spaces workflows, QC.

A useful heuristic is not automatically a universal model theory.

## P7 — Runtime vNext

After P1–P6:
- rewrite `runtime/PROJECT_CARD.md`;
- rewrite `runtime/SOURCE_INDEX.md`;
- build `runtime/CURRENT_RULES.md` only from promoted knowledge;
- update `runtime/KNOWN_UNKNOWNS.md`;
- create concise FINAL PRODUCTION PROJECT INSTRUCTIONS;
- validate against representative production tasks;
- record remaining limitations;
- mark rebuild instructions/protocol superseded when appropriate.

The final production instruction should be a compact behavior/router layer. Detailed domain knowledge remains in repository files.

## Persistence routing

- user experience → `02_EMPIRICAL/`
- external source → `03_RESEARCH/`
- controlled test → `04_EXPERIMENTS/`
- synthesized knowledge → `05_KNOWLEDGE/`
- reusable non-authoritative pattern → `06_PATTERNS/`
- current minimal behavior/rules → `runtime/`
- legacy provenance → `legacy/` / `08_MIGRATION/`

A durable result is incomplete while it exists only in chat.

## Current non-assumptions

Until promoted evidence says otherwise, do not assume:
- mandatory garment lock → mannequin fit → person transfer → location compose;
- an optimal fixed reference count;
- a single known cause of sequential degradation;
- MASTER + CURRENT SHOT as a validated rule;
- factual CTR/CVR uplift without baseline;
- undocumented SKU, marketplace, brand, UI, pricing, or capability facts.
