# PROJECT_CHARTER

**Status:** authoritative bootstrap; current surface amended by `DEC-20260826-001`  
**Created:** 2026-08-25  
**Surface update:** 2026-08-26

## Назначение

Banan — долговременная versioned knowledge system для практической работы с генеративными изображениями высокой точности. Имя репозитория условное и не фиксирует конкретную модель.

## Текущий scope

Текущий рабочий стек строго ограничен:
- **Magnific Spaces only** (formerly Freepik Spaces) as the exact production surface;
- Nano Banana Pro through the Spaces Image Generator;
- apparel visuals;
- сохранение конкретной garment/SKU identity;
- identity/person continuity;
- photographic continuity;
- воспроизводимые workflow.

Standalone Magnific Image Generator, Magnific API and other Magnific surfaces may be used as adjacent research evidence but are not equivalent to the production surface. Exact limits, controls and binding/reference semantics must be verified for Magnific Spaces before becoming current facts.

Расширение на другие модели или production surfaces допускается только отдельным зафиксированным решением. До этого нельзя размывать правила ради абстрактной model-agnostic универсальности.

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

На bootstrap/rebuild-этапе репозиторий НЕ утверждает:
- универсальную архитектуру image models;
- обязательную последовательность garment lock → mannequin fit → person transfer → location compose;
- доказанный оптимальный лимит reference images;
- доказанную причинную модель sequential image degradation;
- фактический uplift CTR/CVR без baseline данных;
- что node display names, literal `@NAME` strings, dynamic Magnific `@mentions` and physical Image Generator Reference inputs are interchangeable mechanisms;
- что naming/binding scope across Pages/Spaces is known before current-surface verification.

Эти утверждения должны быть исследованы или экспериментально проверены до promotion в validated rules.
