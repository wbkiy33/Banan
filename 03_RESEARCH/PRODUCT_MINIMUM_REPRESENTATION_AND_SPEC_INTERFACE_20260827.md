# PRODUCT minimum representation + PRODUCT_SPEC interface — 2026-08-27

**Status:** evidence-backed synthesis / architecture basis; not an `OPERATIONAL_RULE`  
**Scope:** Magnific Spaces + Nano Banana Pro + apparel high-fidelity

## Current architecture boundary
This research originally evaluated the minimum physical PRODUCT representation while packaging was open.

Packaging is no longer open as a project requirement. Under `DEC-20260827-015`:
- every accepted visual PRODUCT artifact is a triptych;
- current trousers use one accepted `FASHION_PRODUCT` triptych = FRONT / 3/4 / SIDE;
- PRODUCT may use more than one triptych only when nonredundant information/QC justifies another artifact.

This acceptance is a project/production decision, **not evidence that triptychs are universally optimal for Nano Banana Pro**.

The minimum-representation research remains controlling for **how many PRODUCT triptychs/other complementary channels are necessary**, and for the `PRODUCT_SPEC` text boundary.

## Executive synthesis
Optimize information sufficiency, not raw node count, reference count or prompt length.

Current accepted interface:

`ALL RELEVANT PRODUCT VISUAL EVIDENCE + PRODUCT_SPEC -> PRODUCT_BUILD -> FASHION_PRODUCT`

### PRODUCT_SPEC
One PRODUCT text source answering **what exact PRODUCT/SKU is this?**

It may contain:
- category/name;
- verified discrete product facts;
- absences/negative SKU facts;
- exact distinctions that prevent known redesign;
- conflict/disambiguation facts;
- critical truth not reliably legible in current visuals.

It should not automatically narrate every visible feature or source-image role.

`PRODUCT_TARGET + PRODUCT_CLARIFICATIONS` is not the default architecture because both normally share one owner, authority, lifecycle and downstream consumer.

### PRODUCT_BUILD
Execution layer answering **what standardized product artifact must be produced now?**

It owns triptych packaging, current panel views/order, white/studio presentation, framing/scale and packaging exclusions. It must not redefine SKU truth.

## Evidence basis
Official Magnific Spaces documentation supports separate Text Prompt and multiple visual Reference channels; nothing requires product category and product clarifications to occupy separate Text nodes.

Official Google/DeepMind guidance supports both short prompts and additional detail for greater control, but does not establish one optimal verbosity for apparel or Magnific Spaces.

Google/DeepMind provides multilingual/localized prompting guidance; no reviewed official source establishes English as generally superior for Nano Banana Pro.

Google model-level multi-image examples demonstrate combining product/person images and describing critical features, but do not establish an exact Magnific Spaces reference optimum/order.

## Current exact-stack evidence
The first current PRODUCT preparation run used heterogeneous unlabeled same-PRODUCT images jointly plus a minimal semantic cue. The user assessed the result as broadly good enough to continue the simple collective-evidence direction.

Record:
- `02_EMPIRICAL/OBS-20260827-015_UNLABELED_PRODUCT_FUSION_FIRST_RUN.md`.

This supports avoiding mandatory per-image role serialization for same-PRODUCT sources until a real ambiguity/conflict/QC failure requires it.

## Physical split gate
Follow `DEC-20260827-014`.

Add another physical PRODUCT artifact/channel only for a concrete function such as:
1. different authority/conflict semantics;
2. materially different information scale/medium;
3. independent lifecycle/reuse/optionality;
4. platform requirement;
5. measured quality/control benefit.

For the current project, any added visual PRODUCT artifact must itself use triptych packaging under `DEC-20260827-015`.

## Information coverage dimensions
PRODUCT truth may include:
- construction/topology;
- proportions/cut;
- stable worn silhouette/fit/volume;
- material character;
- SKU-defining fine details.

These are coverage dimensions, not mandatory separate nodes/artifacts.

## Current non-claims / UNKNOWN
This research does not establish:
- universal triptych optimality for Nano Banana Pro;
- optimal PRODUCT triptych count across all garments;
- optimal panel views for every apparel category;
- optimal reference count/order;
- Russian superiority/equivalence to English;
- universal superiority of unlabeled vs role-labelled references;
- exact Nano Banana Pro Seed availability in the user's current Spaces inspector.

Current packaging requirement is controlled by `DEC-20260827-015`; exact model-optimality questions remain evidence territory.
