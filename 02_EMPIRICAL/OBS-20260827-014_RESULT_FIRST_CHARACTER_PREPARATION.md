# OBS-20260827-014 — Result-first CHARACTER preparation

**Type:** USER_OBSERVATION  
**Date:** 2026-08-27  
**Surface:** Magnific Spaces / Nano Banana Pro through Spaces Image Generator  
**Status:** recorded observation; not an `OPERATIONAL_RULE`

## Question
Can short, precise, result-first prompts produce usable canonical CHARACTER artifacts more reliably than the previously attempted verbose multi-view contracts in the current exact stack?

## Conditions
The current workflow used incoming visual references of the same person and asked Nano Banana Pro for narrowly specified fixed outputs rather than explaining detailed reference-role architecture inside the generation prompt.

Working runtime pattern:

`ALL INPUT IMAGES -> ONE NARROW TASK -> FIXED OUTPUT CONTRACT`

Two artifact tasks were run:
1. portrait/head triptych for face identity;
2. full-body triptych for body morphology.

The prompts fixed output count, ordering, view angles, framing/scale, neutral presentation and white background, while avoiding long lists of repeated preservation clauses.

## Observed outcomes
### CHARACTER_FACE_ANCHOR
User assessment: result was **not excellent but good enough to accept and continue**.

The artifact was accepted provisionally/currently rather than iterated further.

### CHARACTER_BODY_ANCHOR
User assessment: result was **good** and accepted.

The artifact was accepted as the current full-body morphology representation.

## Current interpretation
The observations support continuing the result-first prompting candidate for narrow preparation tasks in this exact stack.

They do **not** establish that short prompts are universally superior, nor that the current wording, view count or triptych geometry is optimal.

The stronger claim remains experiment-required.

## Durable consequence adopted for the current workflow
Current CHARACTER representation is:

`CHARACTER_FACE_ANCHOR + CHARACTER_BODY_ANCHOR + CHARACTER_IDENTITY`

where the two image artifacts provide complementary visual truth and `CHARACTER_IDENTITY` provides semantic binding/conflict policy.

Current case owner:
- `cases/FASHION_CASE_001/CASE.md`

Reusable candidate owner:
- `06_PATTERNS/active/PERSISTENT_AUTHORITY_ARTIFACT_PREPARATION.md`

## Follow-up
Do not reopen CHARACTER preparation unless downstream QC reveals a concrete failure. Deferred future work: implement the NEW CHARACTER entry route into the same canonical three-block interface.
