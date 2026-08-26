# EXP-20260826-005 — Physical Reference order sensitivity

**Date planned:** 2026-08-26  
**Status:** PLANNED / not executed  
**Phase:** P2 experiment candidate  
**Surface:** Magnific Spaces  
**Model:** Nano Banana Pro  
**Primary QC:** `PRODUCT_FIRST_APPAREL_QC_V0_1.md`

## Question

Does the physical connection/order of multiple Image Generator `Reference` images in Magnific Spaces materially change semantic role assignment or apparel SKU fidelity for Nano Banana Pro?

## Why this is needed

Official Google Gemini API examples can refer to the “first image” and “second image” in a known ordered multimodal request, including a garment+person fashion example. Current Magnific Spaces documentation does not expose how several Reference connections are serialized or ordered for Nano Banana Pro.

Therefore Google ordinal prompting is model-level evidence, not proof that Spaces connection chronology/canvas order has the same semantics.

## Hypotheses

- H1: Reference order has no material effect under the tested Spaces configuration.
- H2: earlier/first references receive stronger or more reliable role influence.
- H3: order affects role binding only when references are semantically ambiguous/conflicting.
- H4: visible connection order is not a stable proxy for serialized model input order; observed differences are stochastic rather than order-driven.

No hypothesis is preferred.

## Prerequisites

- exact current Nano Banana Pro Spaces controls frozen;
- authoritative product truth manifest complete;
- one reference pack selected from `EXP-20260826-004` or a fixed baseline pack if 004 has not yet identified a winner;
- actual UI method for establishing/reversing Reference connection order recorded.

If Spaces does not expose or preserve an observable order, stop and record the variable as operationally untestable from the UI rather than inventing one.

## Fixed inputs

- same exact reference image files;
- same total reference count;
- same MASTER and generator-local shot text;
- same resolved image-mention treatment;
- same model/settings/resolution/aspect ratio/output count;
- same shot request;
- same QC.

## Independent variable

Physical Reference order only.

### Condition A — product-first order
Connect the product truth source(s) before model/location references using the exact UI action sequence recorded for the experiment.

### Condition B — product-last order
Connect the same product truth source(s) after model/location references, with all other inputs unchanged.

For a pack with multiple product sources, keep their internal relative order fixed while moving the product block as a block.

## Optional diagnostic — ordinal wording

Only after A/B is complete, and only if the UI exposes a stable ordering that can be mapped unambiguously, test explicit ordinal wording such as role assignment to “first/second/third image.”

This diagnostic is a separate subtest because it changes prompt wording in addition to order.

Do **not** transfer Google API ordinal assumptions into Spaces without this check.

## Predefined QC

Primary product metrics from `PRODUCT_FIRST_APPAREL_QC_V0_1.md`:
- Product Fidelity Score;
- SKU identity hard failures;
- critical invariant failures;
- redesign incidence;
- construction/cut/material/fit preservation;
- role-confusion symptoms (for example, product features leaking into unrelated roles or product being replaced by model/location visual content).

Secondary:
- model identity;
- location fidelity;
- shot compliance;
- photographic realism.

## Repetition

Use multiple outputs under each order. If seed is exposed, use matched seed(s); otherwise use equal repeated samples and compare distributions.

Repeat on at least one second shot where the product is seen from a meaningfully different angle before any conclusion.

## Interpretation

- consistent product-first advantage across repeats/shots → retain H2 as a bounded candidate and repeat on second product case;
- no material difference → order not detected as consequential under tested conditions; do not claim universal invariance;
- inconsistent/mixed differences → retain UNKNOWN;
- inability to define a stable Spaces order → record exact UI limitation and do not use order as a production rule.
