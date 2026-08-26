# ARCHITECTURE REVIEW — 2026-08-26

**Status:** REVIEW COMPLETE / FINDINGS RECORDED / NO ARCHITECTURE CHANGE APPLIED  
**Trigger:** user requested an objective review after noticeable execution errors and concern that the rebuild may have expanded too far.  
**Current phase at review:** `P2 Empirical intake`.

## Executive conclusion

The core epistemic principles of Banan are strong and should be retained:
- Git as durable source of truth;
- explicit evidence taxonomy;
- exact-surface provenance;
- separation of observation, inference, hypothesis and rule;
- preservation of legacy without inheriting its authority;
- promotion gate before runtime rules.

The main defect is **not excessive repository storage by itself**. The defect is that too much mutable information has become operationally active, duplicated across layers, and mixed with case-specific working state. This has already produced state drift and increases the probability of context dilution, stale routing and execution mistakes.

The current P2→P5 waterfall also does not match the naturally iterative structure of this investigation. The project has already needed P2 research exceptions and is now scheduling P5-style product/reference tests while P2 remains open. That indicates a plan-architecture mismatch, not merely poor discipline.

**Assessment:** keep the evidence/provenance foundation; simplify the execution architecture substantially before expanding research or experiment inventory further.

---

## 1. What is working well

### 1.1 Evidence and authority model
`00_SYSTEM/AUTHORITY_AND_EVIDENCE.md` correctly distinguishes:
`EXTERNAL_FACT / USER_OBSERVATION / EXPERIMENT_RESULT / INFERENCE / HYPOTHESIS / OPERATIONAL_RULE / UNKNOWN / DEPRECATED`.

The scope-aware hierarchy is especially valuable because Magnific Spaces, standalone Magnific, Magnific API and Google model surfaces cannot be treated as interchangeable.

**Recommendation:** retain.

### 1.2 P1 legacy audit
`08_MIGRATION/CLAIM_LEVEL_AUDIT.md` is methodologically strong:
- legacy authority is suspended rather than silently inherited;
- unsupported mandatory workflows/reference counts are downgraded;
- missing sources remain UNKNOWN;
- physical-photography knowledge is not silently converted into generative-model behavior.

**Recommendation:** retain as historical audit; do not load during ordinary production.

### 1.3 Fresh research hygiene
Current research files generally preserve important boundaries between:
- exact Magnific Spaces behavior;
- model-level Google capability;
- vendor recommendation;
- adjacent standards/research;
- inference;
- experiment-required questions.

**Recommendation:** retain evidence, but reduce duplicate synthesis/state copies.

### 1.4 Product-first QC discipline
`04_EXPERIMENTS/PRODUCT_FIRST_APPAREL_QC_V0_1.md` correctly prevents aesthetic success from compensating for SKU redesign and separates product fidelity from model/location/realism scores.

**Recommendation:** retain as experiment methodology candidate.

---

## 2. Confirmed structural problems

### F1 — Startup context is too large and internally redundant
The orchestrator startup requires eight repository files:
- `README.md`;
- `runtime/PROJECT_CARD.md`;
- `runtime/SOURCE_INDEX.md`;
- `01_ROADMAP/PROGRESS.md`;
- `01_ROADMAP/MASTER_PLAN.md`;
- `00_SYSTEM/AUTHORITY_AND_EVIDENCE.md`;
- `00_SYSTEM/WORKING_PROTOCOL.md`;
- `00_SYSTEM/REBUILD_PROTOCOL.md`.

Their current repository sizes total approximately **34.5 KB** before any task-specific source is loaded.

`runtime/SOURCE_INDEX.md` additionally marks `runtime/INSTRUCTION_LIFECYCLE.md` and `runtime/REBUILD_ORCHESTRATOR_INSTRUCTIONS.md` as always-read runtime sources. Following both instructions raises repo-side startup material to approximately **42.3 KB**. The orchestrator logic is also already present in ChatGPT Project Instructions, so part of this is semantic duplication.

This contradicts the intended minimal-context discipline in `WORKING_PROTOCOL.md`.

**Impact:** attention dilution, increased stale-state exposure, slower routing, higher probability of mixing case detail with governance.

### F2 — Mutable current state has too many owners
Current state is repeated across:
- `README.md`;
- `runtime/PROJECT_CARD.md`;
- `runtime/SOURCE_INDEX.md`;
- `01_ROADMAP/PROGRESS.md`;
- `runtime/CURRENT_RULES.md`;
- `runtime/KNOWN_UNKNOWNS.md`;
- `runtime/NEXT_PROJECT_HANDOFF.md`;
- `06_PATTERNS/PROMPT_PATTERN_REGISTRY.md`;
- decision files.

State drift is already visible:
- `PROJECT_CARD.md` / README use current `Magnific Spaces` terminology, while `CURRENT_RULES.md` and `KNOWN_UNKNOWNS.md` still say `Freepik Spaces`;
- `KNOWN_UNKNOWNS.md` still lists GitHub write availability as unknown although the current project can write to the repository;
- `NEXT_PROJECT_HANDOFF.md` says P1 is incomplete, no fresh research has occurred and no controlled experiments have occurred, all of which are stale relative to current state;
- `PROMPT_PATTERN_REGISTRY.md` does not include active v1.3/v1.4 candidates.

**Impact:** the repository is source of truth, but there is no single current-state owner; different valid files disagree because each became a manually maintained snapshot.

### F3 — Case-specific state is leaking into governance and runtime
The current trousers case appears simultaneously in:
- empirical observation records;
- `00_SYSTEM/DECISIONS/`;
- `runtime/PROJECT_CARD.md`;
- `runtime/SOURCE_INDEX.md`;
- product manifests in `04_EXPERIMENTS/`;
- multiple prompt candidates in `06_PATTERNS/`;
- research backlog and research evidence maps.

Examples:
- trousers/SKU priority is a case objective but has a system decision record;
- exact three-reference role wording is a case prompt contract but has a system decision record;
- exact trouser invariants are copied into runtime project state.

**Impact:** transient production work acquires governance weight and multiplies update obligations.

### F4 — Evidence taxonomy is being asked to carry non-evidence state
Some records labeled `USER_OBSERVATION` are actually different kinds of information:
- explicit production objective/priority (`OBS-20260826-007`);
- workflow/prompt requirement (`OBS-20260826-009`);
- UI observation (`OBS-20260826-005/006`);
- observed model outcome (`OBS-20260826-003`).

The taxonomy itself is not wrong. The routing is wrong: a user requirement or case truth definition is not the same epistemic object as an observed system behavior.

Similarly, `PRODUCT_TRUTH_MANIFEST_TROUSERS_CASE_001_3REF.md` is stored under `04_EXPERIMENTS/`, although it is primarily **case ground truth / experiment input definition**, not an experiment result.

**Impact:** later synthesis must repeatedly disentangle requirements, inputs, observations and causal evidence.

### F5 — P2→P5 waterfall conflicts with the actual inquiry loop
`MASTER_PLAN.md` defines:
- P2 empirical intake;
- P3 fresh research;
- P4 contradiction audit;
- P5 controlled experiments.

In practice:
1. empirical intake immediately required exact-surface research to make observations interpretable;
2. a P2 exception was created for the Magnific binding blocker;
3. product intake then triggered broad apparel research, QC design and five product/reference experiment plans;
4. `PROGRESS.md` now proposes executing matched product-first tests while P2 is still IN PROGRESS and P5 is NOT STARTED.

This is evidence that the work is naturally iterative:
`observation -> question -> targeted research -> hypothesis -> test -> revised observation/decision`.

**Impact:** the roadmap produces exception logic and phase contamination instead of reducing ambiguity.

### F6 — Prompt candidate history is kept in the active working namespace
`06_PATTERNS/` currently contains nine files (~63 KB), including five MASTER candidate files totaling ~55.6 KB. Historical versions are correctly preserved for provenance, but they remain beside the active candidate and several are referenced from current routing/state files.

**Impact:** high similarity between long prompt versions increases retrieval and editing confusion. Provenance preservation is valuable; active co-location is not required for provenance.

### F7 — Experiment planning inventory is ahead of executed evidence
`04_EXPERIMENTS/` currently contains 14 files (~58 KB). The experiment log records two executed Magnific binding tests, while the directory also contains five additional product/reference experiment plans, a binding suite, QC methodology and two product truth manifests.

Planning ahead is not inherently wrong. The problem is that the planning layer has become large before P2 intake has captured the representative success/failure cases required by its own exit criterion.

**Impact:** speculative test architecture can dominate context before the empirical problem is sufficiently bounded.

### F8 — P2 research has expanded materially beyond a narrow blocker
`03_RESEARCH/` is already ~98 KB across ten files. The research itself is generally careful, but P3 is formally NOT STARTED. The repository labels this as narrow P2 blocker/product research, yet the apparel SKU and reference-presentation evidence maps are broad enough to perform substantial P3 work.

**Impact:** phase labels no longer accurately describe work performed.

### F9 — Decision namespace is split by path casing
Both exist:
- `00_SYSTEM/DECISIONS/`
- `00_SYSTEM/decisions/`

Bootstrap decisions 001–003 are in lowercase; later decisions are in uppercase.

**Impact:** duplicated namespace for an authority-critical record type; easy to omit records from indexes/search/routing.

### F10 — Change-control granularity is too fine for prompt iteration
`DEC-20260826-005` adopted MASTER v1.3; `DEC-20260826-006` superseded its active wording on the same day after a correction about the three trouser references.

Both records are traceable and carefully scoped, but ordinary case prompt revisions should not normally require system-level decision records unless they change a durable workflow/reference policy.

**Impact:** governance overhead grows roughly with prompt iteration count.

---

## 3. Root-cause diagnosis

The repository is not failing because it contains detailed evidence. Large evidence archives are compatible with a good knowledge system when they remain cold by default.

The current failure mode is the combination of:

1. **too much mandatory startup context**;
2. **multiple mutable snapshots of the same current state**;
3. **case state mixed with system knowledge/governance**;
4. **historical candidates kept in the active namespace**;
5. **waterfall phases imposed on an iterative evidence process**;
6. **change control applied at too fine a granularity**.

This combination plausibly explains why repository use can make execution less reliable despite strong local documentation: every individual file can be reasonable while the aggregate routing/attention architecture becomes fragile.

---

## 4. Recommended target architecture

This is a proposal, not an applied change. Material implementation requires `CHANGE_CONTROL.md`.

### R1 — Keep evidence depth; reduce active context
Do **not** delete useful research, migration evidence or experiment provenance merely to make the repository smaller.

Instead make them cold by default and load only by explicit routing.

### R2 — One owner for current project state
Choose one small current-state file, ideally `runtime/PROJECT_CARD.md` or a replacement `runtime/STATE.md`.

It should own only:
- exact scope;
- current rebuild status/gate;
- current representative case ID;
- current active candidate ID;
- 3–7 highest-priority unknowns/blockers;
- next action.

Other files should link to this owner rather than repeat current state.

### R3 — Reduce startup to 2–3 files
Target startup:
1. compact runtime/state card;
2. compact router/source index;
3. current roadmap/gate only if not merged into state card.

Governance/protocol files should be loaded only for governance/evidence/promotion/change-control tasks, not every production turn.

Target repo-side startup size: preferably **<10 KB**, ideally substantially less.

### R4 — Separate production cases from reusable knowledge
Create a dedicated case/workspace layer for transient production truth, for example:

```text
cases/
  TROUSERS_CASE_001/
    CASE.md
    PRODUCT_TRUTH.md
    ACTIVE_MASTER.md
    RUN_LOG.md
    QC_NOTES.md
```

Case files may reference research/experiments, but case-specific prompt edits and truth definitions should not automatically become system decisions, empirical behavior claims or runtime rules.

### R5 — Distinguish four object types operationally
Without changing the authoritative evidence status vocabulary, route material by object role:
- **case input/requirement** — what we are trying to produce and what the supplied truth is;
- **observation/evidence** — what actually happened;
- **hypothesis/test** — why it may have happened and how to test it;
- **reusable rule/pattern** — what survives promotion/generalization.

This prevents a user requirement from being treated as evidence of model behavior.

### R6 — Replace P2→P5 waterfall with an evidence loop or workstreams
Preferred redesign:
- P0/P1 remain completed bootstrap/migration stages;
- empirical intake, fresh research, contradiction resolution and controlled experiments become an **iterative evidence loop** organized by decision question;
- P6 synthesis remains the promotion gate;
- P7 remains runtime construction/validation.

Alternative: retain P2–P5 labels but treat them as concurrent tracks with explicit completion gates rather than strict sequential phases.

### R7 — Consolidate decision namespace
Move all durable decisions under one canonical path/casing and keep an index.

Do not create a new system DEC for ordinary prompt wording edits. Use system decisions only for durable changes in scope, authority, workflow architecture, reference policy, runtime/QC contract or promotion criteria.

Case candidate revisions should use version history / case log.

### R8 — Archive superseded prompt candidates out of the active set
Preserve Git history and provenance, but route ordinary work only to the active candidate.

Possible structure:
```text
06_PATTERNS/active/
06_PATTERNS/archive/
```

Or keep a single active file plus a compact version registry; Git itself preserves prior content.

### R9 — Stop duplicating source synthesis
Prefer one source registry plus thematic evidence maps only when they add unique synthesis. Avoid copying the same current conclusion into README + card + progress + source index + unknowns + backlog.

### R10 — Add a new-file gate
Before creating a durable file, require a unique owner question:
- What information does this file own that no existing file owns?
- Is it current state, evidence, case input, experiment, synthesis, or history?
- Must it be active by default?

If the answer is “another snapshot of current state” or “another version of the same working prompt,” prefer updating the canonical owner or appending a version/log entry.

---

## 5. Recommended immediate sequence

1. **Pause further repository expansion** except for new direct evidence needed to avoid loss.
2. Decide whether to accept the architecture simplification package through change control.
3. If accepted, first simplify routing/state ownership before running more product-reference experiments.
4. Move current trousers work into an explicit case layer.
5. Reduce startup context.
6. Consolidate stale/duplicate runtime snapshots and decision namespace.
7. Reframe P2–P5 as an iterative evidence loop/workstreams.
8. Resume empirical capture and controlled testing with a smaller active context.

## 6. What should NOT be discarded

Do not throw away:
- P1 claim-level audit;
- evidence taxonomy and promotion gate;
- exact-surface provenance discipline;
- current external research sources;
- executed experiment results;
- current product truth observations/images;
- product-first QC methodology;
- historical prompt versions needed for provenance/comparison.

The recommendation is **architectural compression and better ownership**, not loss of evidence.

---

## Review verdict

**Verdict:** the rebuild has expanded beyond an efficient execution architecture. The evidence discipline is stronger than the runtime/routing design. The right correction is not to revert to an unstructured chat-only workflow and not to delete research indiscriminately; it is to separate **cold evidence**, **current project state**, and **current production case**, then reduce mutable duplication and replace the P2–P5 waterfall with an iterative evidence process.

No architecture change has been applied by this review. Any implementation package should be recorded through `CHANGE_CONTROL.md`.