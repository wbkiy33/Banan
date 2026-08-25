# MISSING_LEGACY_REFERENCES

**Status:** inventory only  
**Created:** 2026-08-25

The legacy `00_PROJECT_MAP.md` references the following files, but they were not present in the bootstrap file set available for migration:

- `04_PROJECT_PROFILE.md`
- `16_OPERATIONAL_CHAT_PROTOCOL.md`
- `17_CURRENT_EXECUTION_CHECKLIST.md`
- `20_TASK_ROUTING.md`
- `21_SOURCE_INTAKE_REFRESH_AND_EJECTION.md`
- `22_CHANGE_GATE_AND_BLOCKING.md`
- `23_PROJECT_EVOLUTION.md`
- `30_FILE_SCHEMA_AND_QUALITY.md`
- `40_EXTERNAL_SOURCE_REGISTRY.md`
- `50_EXAMPLE_EXTERNAL_SOURCE_CARD.md`
- `60_RESEARCH_INGESTION_PLAN.md`

## Rule

Their filenames and described roles in the old map are evidence that they were expected by the legacy architecture. Their actual content, latest version, and even current existence are UNKNOWN until obtained directly.

Do not reconstruct, paraphrase, or create substitutes under the same legacy filenames from the map descriptions alone.

## P1 action

For each file, decide one of:
- obtain exact historical file and archive it;
- confirm it no longer exists / was never materialized;
- mark it irrelevant to vNext migration with rationale.

Missing legacy material must not block vNext unless a current claim or decision materially depends on it.
