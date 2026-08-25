# CHANGE_CONTROL

**Status:** authoritative

## Когда нужен decision record

Отдельное решение требуется, если меняется:
- scope проекта;
- evidence taxonomy;
- authority hierarchy;
- current workflow architecture;
- reference policy;
- prompt contract;
- runtime rule;
- supported model/surface;
- критерии QC.

## Формат решения

`DEC-YYYYMMDD-NNN`

Поля:
- Decision
- Context
- Evidence
- Alternatives considered
- Consequences
- Status: proposed / accepted / deprecated / superseded
- Supersedes / Superseded by

## Запрет silent rewrite

Нельзя переписывать исторически значимое правило так, будто прежней версии не существовало. Существенное изменение должно быть traceable через Git и decision record.

## Review trigger

Полный architecture review нужен, если:
- runtime растёт без контроля;
- одна и та же проблема повторяется в нескольких domains;
- новая модель/surface требует других базовых предпосылок;
- evidence conflicts становятся системными;
- operational rules больше не отражают production reality.
