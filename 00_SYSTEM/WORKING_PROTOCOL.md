# WORKING_PROTOCOL

**Status:** authoritative

## Главный принцип

Каждая новая сессия сначала читает `runtime/PROJECT_CARD.md` и `runtime/SOURCE_INDEX.md`, затем подключает только необходимый контур.

## Intake protocol

Когда пользователь сообщает опыт:
1. не спорить с observation как с фактом наблюдения;
2. не превращать observation в causal claim;
3. записать его в `02_EMPIRICAL/INBOX.md` или структурированный observation record;
4. извлечь условия, inputs, результат, failure/success, повторяемость, возможные confounders;
5. при необходимости сформировать hypothesis или experiment candidate.

## Research protocol

При research:
1. сначала official current sources;
2. фиксировать exact surface/model/date;
3. различать hard limit, documented capability, vendor recommendation и inference;
4. сохранять source record до синтеза;
5. stale claim не переносить в runtime без refresh.

## Experiment protocol

Менять одну главную переменную на family тестов. Не делать вывод по эстетическому впечатлению без заранее заданного QC. Winner ≠ causal proof.

## Knowledge update protocol

Любое изменение current rule:
- evidence → synthesis → decision → knowledge → runtime;
- причина изменения записывается;
- старое правило получает DEPRECATED, если оно было current.

## Context discipline

Не загружать весь repository в один active context. Runtime должен быть маленьким. Research и legacy подключаются только по запросу задачи.

## Repository-first rule

Если в ходе чата появляется новая долговременно полезная информация, она должна получить место в репозитории до того, как чат станет единственным её владельцем.
