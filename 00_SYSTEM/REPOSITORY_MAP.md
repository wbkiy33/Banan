# REPOSITORY_MAP

**Status:** authoritative

## Карта

### `00_SYSTEM/`
Нормативная архитектура репозитория: scope, evidence taxonomy, authority, change control, рабочий протокол.

### `01_ROADMAP/`
План перезагрузки проекта, состояние фаз, критерии завершения.

### `02_EMPIRICAL/`
Пользовательская практика: сырые замечания, observations, success/failure patterns. Здесь ничего не становится правилом автоматически.

### `03_RESEARCH/`
Внешние источники: official Freepik/Google, научные публикации, secondary sources. Каждый source имеет provenance, дату проверки и область применимости.

### `04_EXPERIMENTS/`
Контролируемые A/B/C тесты, протокол, результаты, confounders и решение по promotion/rejection.

### `05_KNOWLEDGE/`
Синтезированная модель поведения и validated/working rules. Файл здесь обязан ссылаться на evidence из empirical/research/experiments.

### `06_PATTERNS/`
Повторно используемые prompt/workflow/QC patterns. Pattern не равен факту о модели; статус pattern фиксируется явно.

### `runtime/`
Минимальный производный контур для рабочего ChatGPT Project/agent. Это не место первичных доказательств. Любое runtime-правило должно быть трассируемо к `05_KNOWLEDGE/` и далее к evidence.

### `08_MIGRATION/`
Миграция legacy ChatGPT Project и старых документов. Здесь хранится manifest и решения: retain / rewrite / split / deprecate / archive.

### `legacy/`
Неприкосновенный исторический слой. Не использовать как current truth без повторной валидации.

## Правило маршрутизации нового материала

- пользователь сказал наблюдение → `02_EMPIRICAL/INBOX.md` → observation record;
- найден внешний факт → `03_RESEARCH/SOURCE_REGISTRY.md` + тематический research file;
- возникло объяснение → hypothesis, не fact;
- нужен причинный вывод → `04_EXPERIMENTS/`;
- evidence достаточно → `05_KNOWLEDGE/`;
- правило нужно в повседневной работе → `runtime/`;
- старое правило опровергнуто → `DEPRECATED` + запись решения, не бесследное удаление.
