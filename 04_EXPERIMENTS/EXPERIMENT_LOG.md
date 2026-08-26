# EXPERIMENT_LOG

| ID | Date | Question | Variable | Cases | Result | Decision |
|---|---|---|---|---|---|---|
| `EXP-20260826-001` | 2026-08-26 | Does a resolved Text `@mention` persist through source rename? | source visible node name | same-Page Text→Text mention | mention target selectable; distinct UI token created; displayed label auto-updated after source rename; content-propagation after rename not yet tested | retain persistent-binding hypothesis; do not infer internal ID mechanism; continue MS-BIND suite |
| `EXP-20260826-002` | 2026-08-26 | What visible name does a duplicated Text node receive? | source-node duplication | duplicate of `CURRENT_4822` | original kept `CURRENT_4822`; duplicate auto-named `CURRENT_4822 #2`; existing MASTER mention remained visibly on original | automatic duplicate-name disambiguation confirmed; unique-name constraint still UNKNOWN; continue exact-name rename/picker subtest |

Detailed records:
- `04_EXPERIMENTS/EXP-20260826-001_MAGNIFIC_TEXT_MENTION_RENAME.md`
- `04_EXPERIMENTS/EXP-20260826-002_MAGNIFIC_TEXT_DUPLICATE_NAMING.md`
