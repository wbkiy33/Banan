# EXP-20260826-003 — Image-node mention vs Image Generator Reference input

**Date planned:** 2026-08-26  
**Status:** PLANNED / not executed  
**Phase:** P2 experiment candidate; execute only after exact Nano Banana Pro Spaces settings are frozen  
**Surface:** Magnific Spaces  
**Model:** Nano Banana Pro

## Question

When the same visual truth images are already connected to Image Generator `Reference`, do resolved image-node mentions inside MASTER (`@BASE`, `@MODEL_ID`, `@LOCATION`) materially improve, degrade, or leave unchanged semantic role assignment and high-fidelity output?

Secondary question: can resolved image-node mentions alone function as effective visual inputs without physical `Reference` connections, or are they only prompt-side relations?

## Hypotheses

- H1: Reference-port-only is sufficient; resolved image mentions add no material benefit.
- H2: Reference + resolved image mentions improves semantic role binding because the prompt explicitly associates each role with a concrete node.
- H3: Reference + resolved image mentions can over-weight/duplicate visual inputs and increase conflicts or preservation rigidity.
- H4: resolved image mentions without Reference connections may not provide equivalent visual guidance.

No hypothesis is preferred before results.

## Fixed inputs

- same Space/Page;
- same Image Generator node/model/settings;
- same MASTER semantic wording except the mention treatment under test;
- same three visual truth sources and exact image files;
- same reference connection order for conditions using Reference port;
- same local shot text;
- same aspect ratio/resolution/generation count;
- same seed if current Nano Banana Pro surface exposes a usable seed; otherwise record seed as unavailable/UNKNOWN and use repeated outputs.

## Independent variable

How the visual truth sources are supplied/identified:

### A — Reference only
- BASE / MODEL_ID / LOCATION images connected to Image Generator `Reference`;
- MASTER uses semantic role wording without resolved image-node mentions.

### B — Reference + resolved image mentions
- identical images connected to `Reference` in identical order;
- MASTER contains actual UI-resolved mentions to the corresponding image nodes in the role-defining clauses.

### C — Resolved image mentions only (diagnostic; optional)
- no physical `Reference` connections;
- MASTER contains the same resolved image-node mentions.

Condition C is diagnostic, not required for the main A/B quality comparison if credits/time are constrained.

## Predefined QC

Score each output separately on a fixed scale before interpreting aggregate results:
- face/person identity fidelity to MODEL_ID;
- body proportions/body-shape fidelity to BASE;
- garment/SKU design and construction fidelity to BASE;
- garment fit/material character fidelity;
- location identity/architecture fidelity to LOCATION;
- requested shot compliance;
- cross-reference conflict/drift;
- photographic/anatomical plausibility;
- synthetic/plastic rendering artifacts.

Record rejects as well as winners.

## Minimum repetition

For A vs B, use at least multiple outputs per condition under the same frozen settings and repeat on at least one second source case before any promotion. Exact repeat count should be chosen after current generation-cost/output controls are frozen.

## Interpretation rules

- One aesthetic winner does not establish causation.
- If B improves one role while degrading another, record a trade-off rather than a binary win.
- If C fails, this supports non-equivalence of mention-only vs Reference input for the tested surface/model; it does not reveal the internal serialization mechanism.
- Do not infer UUID/object implementation from visible links.

## Decision outcomes

- Reference only preferred as bounded working rule;
- Reference + mentions preferred as bounded working rule;
- no material difference detected → choose simpler/reproducible topology;
- mixed/conflicting result → retain UNKNOWN and refine experiment.

## Related evidence

- `OBS-20260826-006`
- `03_RESEARCH/MAGNIFIC_SPACES_CORE_INTEGRATION_CONTRACT.md`
- official Magnific docs: `text-nodes`, `image-nodes`
