# PROJECT_CHARTER

**Status:** authoritative bootstrap
**Created:** 2026-08-25

## Назначение

Banan — долговременная versioned knowledge system для практической работы с генеративными изображениями высокой точности. Имя репозитория условное и не фиксирует конкретную модель.

## Текущий scope

На момент bootstrap рабочий стек строго ограничен:
- Freepik Spaces;
- Nano Banana Pro;
- apparel visuals;
- сохранение конкретной garment/SKU identity;
- identity/person continuity;
- photographic continuity;
- воспроизводимые workflow.

Расширение на другие модели допускается только отдельным зафиксированным решением. До этого нельзя размывать правила ради абстрактной model-agnostic универсальности.

## Главная цель

Получить систему, которая позволяет:
1. сохранять накопленный production experience без превращения наблюдений в догмы;
2. отделять внешние факты от пользовательской эмпирики, гипотез и operational rules;
3. проводить контролируемые эксперименты;
4. вести историю решений и отмен;
5. собирать компактный runtime-контур для ChatGPT Project/agent;
6. снижать число бессмысленных итераций и повторных ошибок.

## Source-of-truth rule

Git repository является долговременным источником правды. Чаты являются рабочими поверхностями и источниками новых observation/inference, но не authoritative storage.

## Non-goals

На bootstrap-этапе репозиторий НЕ утверждает:
- универсальную архитектуру image models;
- обязательную последовательность garment lock → mannequin fit → person transfer → location compose;
- доказанный оптимальный лимит reference images;
- доказанную причинную модель sequential image degradation;
- фактический uplift CTR/CVR без baseline данных.

Эти утверждения должны быть исследованы или экспериментально проверены до promotion в validated rules.
