# 06_PATTERNS — AUTHORITY BOUNDARY

This directory contains reusable prompt/workflow/QC candidates and historical candidate provenance.

## Current-authority rule
**File presence, filename version, length, or an old `ACTIVE CANDIDATE` header does not make a root-level pattern current.**

Current reusable candidates are selected only through:
- `06_PATTERNS/active/UNIVERSAL_SCHEME_WORKING_SET.md`;
- the active contracts it explicitly links.

For SCHEME-002, current semantics/preparation are owned under `06_PATTERNS/active/`.

Root-level MASTERs, TEMP builds and prior candidate versions are cold comparison/provenance unless the active working-set index explicitly links one for a current scheme. Do not reconstruct current production or current SCHEME-002 from them.

## Case boundary
Case-specific mutable product/person/location truth belongs in `cases/<CASE_ID>/CASE.md`. A case-specific historical prompt in this folder is not a current case owner.

## History policy
Do not delete historical candidates merely because they are superseded; Git/file history is useful provenance. When an old file still contains wording such as `active`, newer canonical routing and decision status take precedence.