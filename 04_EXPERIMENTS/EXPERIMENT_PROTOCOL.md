# EXPERIMENT_PROTOCOL

**Status:** authoritative methodology

## Objective

Turn impressions into comparable evidence without pretending laboratory precision where production constraints prevent it.

## Experiment ID

`EXP-YYYYMMDD-NNN`

## Required fields

- Question
- Hypothesis
- Exact surface/model
- Fixed inputs
- Independent variable
- Controlled variables
- Output count / seed handling if available
- Predefined QC criteria
- Results
- Failure categories
- Confounders
- Interpretation
- Decision: reject / retain hypothesis / repeat / promote working rule

## Design rules

1. One dominant independent variable per experiment family.
2. Preserve exact refs across compared variants unless refs are the variable.
3. Define success before generation.
4. Record rejects, not only winners.
5. Do not infer causation from one aesthetic winner.
6. Re-run important findings on at least one different source case before promotion.
7. If UI/model is updated, mark prior experiment scope with its date/version context.
