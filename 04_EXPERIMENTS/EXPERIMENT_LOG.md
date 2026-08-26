# EXPERIMENT_LOG

| ID | Date | Question | Variable | Cases | Result | Decision |
|---|---|---|---|---|---|---|
| `EXP-20260826-001` | 2026-08-26 | Does a resolved Text `@mention` persist through source rename? | source visible node name | same-Page Text→Text mention | mention target selectable; distinct UI token created; displayed label auto-updated after source rename; content-propagation after rename not yet tested | retain persistent-binding hypothesis; do not infer internal ID mechanism; continue foundation tests |
| `EXP-20260826-002` | 2026-08-26 | Are Text-node visible names unique, and what happens on duplication? | duplication + manual rename | duplicate of `CURRENT_4822`, then same-name rename | duplicate auto-named `CURRENT_4822 #2`; existing MASTER mention stayed on original; manual rename allows many exact duplicate visible names | visible names are not unique identifiers; treat names as human/workflow labels; same-name picker test optional unless production uses duplicate names |

Detailed records:
- `04_EXPERIMENTS/EXP-20260826-001_MAGNIFIC_TEXT_MENTION_RENAME.md`
- `04_EXPERIMENTS/EXP-20260826-002_MAGNIFIC_TEXT_DUPLICATE_NAMING.md`
