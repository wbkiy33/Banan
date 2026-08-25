# MISSING_LEGACY_REFERENCES

**Status:** P1 decision complete; exact missing content remains UNKNOWN  
**Created:** 2026-08-25  
**P1 decision date:** 2026-08-25

The legacy `00_PROJECT_MAP.md` references the files below, but they were not present in the bootstrap file set available for migration and are not present in the migrated `legacy/project_v2/` set.

Their filenames and described roles are provenance evidence only. Their actual content, latest version, whether every file was ever materialized, and whether a later revision existed remain **UNKNOWN** unless an exact historical copy is obtained.

Do not reconstruct, paraphrase, or create substitutes under the same legacy filenames from map descriptions alone.

## P1 decisions

| Missing legacy file | Legacy map role | P1 decision | Rationale / dependency status |
|---|---|---|---|
| `04_PROJECT_PROFILE.md` | task profile / error cost / context sensitivity | **NOT REQUIRED FOR P1 GATE; OPTIONAL RECOVERY** | Current scope and error/evidence discipline are independently defined by current runtime/governance. No migrated consequential claim uniquely depends on this file. |
| `16_OPERATIONAL_CHAT_PROTOCOL.md` | chat separation / prefixes | **IRRELEVANT TO vNext MIGRATION; OPTIONAL ARCHIVAL RECOVERY** | Legacy chat-routing policy is superseded by current Project Instructions, `WORKING_PROTOCOL.md` and source routing. Actual historical content remains UNKNOWN. |
| `17_CURRENT_EXECUTION_CHECKLIST.md` | then-current action checklist | **IRRELEVANT TO CURRENT STATE; OPTIONAL ARCHIVAL RECOVERY** | A historical execution checklist cannot govern vNext phase state; current state comes only from `01_ROADMAP/PROGRESS.md`. |
| `20_TASK_ROUTING.md` | file/task routing | **IRRELEVANT TO P1 GATE; OPTIONAL ARCHIVAL RECOVERY** | Current task routing is defined by `runtime/SOURCE_INDEX.md` and minimal-context protocol. No current rule depends on the missing legacy router. |
| `21_SOURCE_INTAKE_REFRESH_AND_EJECTION.md` | external source intake / refresh / ejection | **IRRELEVANT TO P1 GATE; OPTIONAL ARCHIVAL RECOVERY** | Current source/research intake and freshness handling are independently defined by `WORKING_PROTOCOL.md`, `REBUILD_PROTOCOL.md` and research layer files. |
| `22_CHANGE_GATE_AND_BLOCKING.md` | blockers / change gate | **IRRELEVANT TO P1 GATE; OPTIONAL ARCHIVAL RECOVERY** | Current blocking/persistence/change rules are independently defined in current governance. Legacy blocker semantics are explicitly not inherited. |
| `23_PROJECT_EVOLUTION.md` | evolution / when to add modules and sources | **IRRELEVANT TO P1 GATE; OPTIONAL ARCHIVAL RECOVERY** | Current scope changes require current change control; legacy evolution policy has no authority. |
| `30_FILE_SCHEMA_AND_QUALITY.md` | file schema / quality discipline | **IRRELEVANT TO P1 GATE; OPTIONAL ARCHIVAL RECOVERY** | Current repository architecture already exists and P0 is closed. Missing legacy schema cannot govern it. |
| `40_EXTERNAL_SOURCE_REGISTRY.md` | registry of external user/source files | **OPTIONAL PROVENANCE RECOVERY; NOT REQUIRED FOR P1 GATE** | Potentially useful historical provenance, so it is not declared irrelevant. However all consequential claims in migrated research files have now been explicitly demoted, refreshed, or bounded in `CLAIM_LEVEL_AUDIT.md`; no current rule may depend on this missing registry. Inline source URLs/source maps in migrated files are sufficient to route fresh P3 verification without treating legacy claims as current facts. |
| `50_EXAMPLE_EXTERNAL_SOURCE_CARD.md` | auxiliary source-card example | **IRRELEVANT TO vNext MIGRATION; OPTIONAL ARCHIVAL RECOVERY** | The map itself marks it auxiliary/example material. Current source records use current schemas. |
| `60_RESEARCH_INGESTION_PLAN.md` | plan for old research-chat ingestion | **IRRELEVANT TO P1 GATE; OPTIONAL ARCHIVAL RECOVERY** | Current research lifecycle is defined by P3 in `REBUILD_PROTOCOL.md` and `03_RESEARCH/`. Old chat-ingestion procedure is superseded. |

## Gate consequence

No current vNext rule, phase decision, or promoted knowledge item depends on any of these uncatalogued legacy sources.

Therefore exact recovery of the missing files is **not required to close P1**. If an exact historical copy later becomes available, it may be archived for provenance and audited without reopening P1 unless it reveals a consequential dependency or contradiction that affects current promoted knowledge.

## Preservation rule

- Actual missing content: **UNKNOWN**.
- Do not claim the files did not exist merely because they are absent from the migrated set.
- Do not recreate their historical content from role descriptions.
- `40_EXTERNAL_SOURCE_REGISTRY.md` has the highest optional recovery value because it may add provenance, but it cannot be used as assumed evidence while missing.
