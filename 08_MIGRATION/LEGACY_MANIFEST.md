# LEGACY_MANIFEST

**Status:** available bootstrap legacy set migrated; detailed P1 audit pending  
**Migration date:** 2026-08-25

## Available legacy set

The nine files physically available in the current bootstrap context have been copied into `legacy/project_v2/` and registered in `ARCHIVE_INTEGRITY.md`.

| Legacy file | Archive integrity | Preliminary disposition | P1 audit focus |
|---|---|---|---|
| `00_PROJECT_MAP.md` | BYTE-IDENTICAL | ARCHIVE-ONLY + structural comparison | old authority/navigation model; references additional files not currently available |
| `02_POLICY.md` | BYTE-IDENTICAL | DEPRECATE-AS-vNext-AUTHORITY; ARCHIVE | mandatory lock sequence, coarse fact taxonomy, source gates worth extracting separately |
| `03_PROJECT_BRIEF.md` | BYTE-IDENTICAL | RETAIN-AS-REFERENCE + EXTRACT | production flow and project goals are valuable; workflow assumptions require separation from observations |
| `10_NANO_BANANA_MODEL_AND_PROMPTING.md` | BYTE-IDENTICAL | RESEARCH-LEGACY / REWRITE | freshness-sensitive Freepik/Google/UI claims, ref-count guidance, staged-workflow assumptions |
| `11_MARKETPLACE_VISUAL_CONVERSION_FRAMEWORK.md` | TEXT-COPY / NOT BYTE-IDENTICAL | SPLIT / RESEARCH-LEGACY | platform facts vs UX research vs commercial hypotheses; CTR/CVR scope discipline |
| `12_APPAREL_VISUAL_DIRECTION_FRAMEWORK.md` | TEXT-COPY / NOT BYTE-IDENTICAL | RETAIN-CANDIDATES + REFRESH | photography facts vs synthesis/inference; source freshness and applicability |
| `13_OUTPUT_CONTRACTS_AND_TEMPLATES_v1.1_PROPOSED.md` | BYTE-IDENTICAL | REWRITE-AS-PATTERN-CONTRACT | formatting conventions are not model facts; retain only if they improve production use |
| `14_FREEPIK_SPACES_WORKFLOW_FRAMEWORK_v1.1_PROPOSED.md` | BYTE-IDENTICAL | REWRITE-AFTER-CURRENT-UI-RESEARCH | exact nodes/settings/output semantics and mandatory stage topology are freshness-sensitive |
| `15_REFERENCE_PACK_AND_LOCKS_v1.1_PROPOSED.md` | BYTE-IDENTICAL | SPLIT | reference taxonomy may be useful; mandatory staged sequence remains a candidate until revalidated |

## Integrity note

Seven of the nine archived files are byte-identical to the originals available during bootstrap. Two files (`11`, `12`) are semantic Markdown text copies but are not claimed to be byte-identical. Original SHA-256 and Git blob hashes are preserved in `legacy/project_v2/ARCHIVE_INTEGRITY.md`.

## Additional legacy files referenced but not available in bootstrap context

The old `00_PROJECT_MAP.md` references further files whose existence/content is currently UNKNOWN in this migration context. They are tracked in `08_MIGRATION/MISSING_LEGACY_REFERENCES.md` and must not be reconstructed from filenames.

## P1 remaining work

- verify/obtain any missing legacy files that still matter;
- perform claim-level audit rather than only file-level disposition;
- extract user observations separately from old theory/policy;
- flag stale external facts for P3 refresh;
- close P1 only when no current rule depends on an uncatalogued legacy source.

A preliminary contradiction/authority inventory already exists in `08_MIGRATION/PRELIMINARY_CONTRADICTIONS.md`; the full cross-evidence contradiction audit belongs to P4.
