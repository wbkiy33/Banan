# EXP-20260826-007 — Separate product references vs contact sheet

**Date planned:** 2026-08-26  
**Status:** PLANNED / not executed  
**Phase:** P2 experiment candidate  
**Surface:** Magnific Spaces  
**Model:** Nano Banana Pro  
**Primary objective:** preserve the exact apparel SKU and verified product-defining details

## Question

When the same garment truth is available, does Nano Banana Pro in Magnific Spaces preserve SKU identity/details more reliably when the information is supplied as separate reference images with explicit semantic roles, or as one composite/contact sheet containing multiple views/detail crops?

Optional diagnostic: does embedding minimal panel labels inside the contact sheet change performance?

## Evidence basis

Official Google guidance supports:
- multiple independent image inputs;
- explicit role assignment for uploaded references;
- indexing multiple images in prompt text;
- high-resolution/clear images for fine details;
- explicit high-fidelity detail preservation wording.

No reviewed official Google/Magnific source establishes contact sheets as superior for SKU fidelity.

Research record:
- `03_RESEARCH/NANO_BANANA_PRO_PRODUCT_REFERENCE_PRESENTATION_20260826.md`

QC:
- `04_EXPERIMENTS/PRODUCT_FIRST_APPAREL_QC_V0_1.md`

## Hypotheses

- H1: separate references improve product-detail fidelity because critical views/details are independent image inputs and can receive explicit semantic roles.
- H2: a contact sheet performs equivalently because Nano Banana Pro can reason over multiple panels in one image.
- H3: a contact sheet performs worse on small/details due to reduced panel salience/effective image area and intra-image ambiguity.
- H4: embedded panel labels improve contact-sheet role parsing.
- H5: embedded labels add visual/instruction noise and worsen product fidelity.

No hypothesis is preferred as an experimental result before execution.

## Preconditions

Before execution:
1. authoritative product references exist;
2. Product Truth Manifest is completed;
3. exact current Nano Banana Pro Spaces Reference cap/settings are captured;
4. source images chosen for the test contain enough non-redundant garment truth to make the comparison meaningful.

## Fixed source content

Use one exact source set, for example:
- one primary global garment view;
- one alternate structural view if needed;
- one critical detail crop if present/needed.

The actual number/categories must be chosen from the real garment evidence, not invented in advance.

## Conditions

### A — Separate references + explicit prompt-side roles

Supply each product truth image as its own physical Image Generator `Reference` input.

Prompt identifies the semantic role of each image as far as the exact Spaces mechanism permits without changing another independent variable.

Example abstract roles:
- PRODUCT_PRIMARY;
- PRODUCT_ALT_STRUCTURAL;
- PRODUCT_DETAIL_1.

### B — One contact sheet, no embedded labels

Create one clean composite containing exactly the same source visual information.

Requirements:
- no decorative layout;
- no extra invented image content;
- panels large enough to remain visually useful;
- consistent neutral spacing/background;
- preserve source crops/aspect ratios as closely as practical.

Supply the composite as one physical `Reference` input.

Prompt describes the board's semantic purpose without relying on embedded labels.

### C — Contact sheet + minimal panel labels (optional diagnostic)

Same board/layout as B, but add minimal identifiers such as `A`, `B`, `C` or `FRONT`, `DETAIL`, etc. only when those labels are factually correct.

Prompt maps those identifiers to roles.

Condition C should be executed only if A/B establishes that a contact sheet remains viable enough to justify the extra variable.

## Controlled variables

Keep identical across compared conditions:
- exact Magnific Space/Page;
- Nano Banana Pro selection;
- model inspector settings;
- aspect ratio/resolution;
- generation count;
- seed if exposed and meaningful;
- model/person references;
- location references;
- target shot prompt;
- MASTER version/semantic contract except unavoidable reference-format wording;
- underlying product source images/crops;
- product QC manifest.

Do not simultaneously test resolved image mentions, Reference order, or a new MASTER wording.

## QC

Use `PRODUCT_FIRST_APPAREL_QC_V0_1.md`.

Primary hard gates:
- same SKU identity;
- no critical-invariant failure;
- no product redesign.

Dimension scores:
- construction;
- cut/proportions;
- verified pockets/seams/panels/closures/hardware only where present in evidence;
- material character;
- fit;
- survival of visible product-defining details under target pose/view;
- appropriate pose-dependent folds/drape.

Secondary:
- person identity;
- body continuity;
- location fidelity;
- shot compliance;
- photographic realism.

## Output strategy

Use repeated outputs per condition. Exact count depends on generation cost/settings and should be frozen before execution.

Do not decide from a single winner. Record all failures/rejects.

## Interpretation

- If A materially improves product hard-gate pass rate/detail scores vs B, retain separate-reference architecture as stronger candidate.
- If B is equivalent, contact sheet may be a useful slot-saving candidate but still requires replication on a second SKU/source case.
- If B wins only because it reduces cross-reference conflict while losing small details, record the trade-off rather than calling it superior.
- If C improves B, embedded panel labels become a bounded hypothesis for contact-sheet use only.
- If C degrades B, treat embedded labels as visual noise for the tested case.

No outcome establishes a universal reference-count optimum.

## Promotion requirement

Before any working rule:
- repeat on at least one second apparel source case;
- no unresolved critical conflict with EXP-004/005/003;
- preserve exact Magnific Spaces/model/date scope.
