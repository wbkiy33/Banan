# LEGACY_MIGRATION_PLAN

## Goal

Freeze the current ChatGPT Project as historical material before any vNext rewrite.

## Rules

1. Copy legacy files semantically unchanged when available.
2. Mark origin, original filename, version/status and migration date.
3. Legacy authority does not transfer automatically.
4. Audit each file for:
   - still-supported external facts;
   - user observations;
   - inference/hypothesis presented as fact;
   - conflicting rules;
   - duplicate ownership;
   - stale UI/model facts;
   - useful prompt/workflow patterns.
5. Produce one disposition per file:
   - RETAIN-AS-REFERENCE
   - REWRITE
   - SPLIT
   - DEPRECATE
   - ARCHIVE-ONLY
6. Promote useful content into current layers only through evidence taxonomy and change control.

## Known immediate conflict

Legacy project treated `garment lock → mannequin fit → person transfer → location compose` as mandatory. vNext explicitly reopens this as a hypothesis/workflow candidate until evidence supports a bounded operational rule.
