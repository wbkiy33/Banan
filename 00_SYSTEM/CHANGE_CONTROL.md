# CHANGE_CONTROL

**Status:** authoritative

## Когда нужен decision record

Отдельное решение требуется, если меняется:
- scope проекта;
- evidence taxonomy;
- authority hierarchy;
- current workflow architecture;
- reference policy;
- durable reusable/system prompt contract or reference semantics;
- runtime rule;
- supported model/surface;
- критерии QC или promotion.

Обычная case-specific правка prompt wording, текущего SKU/person/location/pose/view set или другого mutable production content **не требует system DEC**, пока она не меняет durable workflow architecture, reference policy, reusable prompt contract, runtime/QC contract или promotion criteria. Такие изменения фиксируются в canonical `cases/<CASE_ID>/CASE.md`, соответствующем case artifact/log и Git history. Это уточнение реализует `DEC-20260826-010`.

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
