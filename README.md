# Dota 2 Modding Knowledge Base

**[Скачать базу целиком в ZIP](https://github.com/ericnorthwest/dota-modding-api-knowledge/archive/refs/heads/main.zip)**

Русскоязычная база знаний для AI-агентов, работающих с клиентскими модификациями Dota 2, VPK, Source 2 и Panorama.

Цель первого релиза — дать агенту проверяемую техническую опору для исследования Inventory Tracker HUD: отображения иконок доступных игровых предметов рядом с героями. База отделяет документированные API-сигнатуры от того, что ещё необходимо проверить в реальном клиенте.

## С чего начать

1. Прочитать AGENTS.md целиком.
2. Прочитать docs/00-scope-and-terminology.md.
3. Для VPK изучить docs/01-vpk-source2.md и docs/02-dota2-mod-manager-modkit.md.
4. Для Panorama изучить docs/03-panorama-ui.md и docs/04-panorama-api-inventory.md.
5. Для целевого проекта следовать docs/05-inventory-hud-feasibility.md.
6. Перед передачей результата пройти docs/06-validation-checklist.md.

## Структура

- AGENTS.md — обязательные правила работы агента.
- docs/00-scope-and-terminology.md — VPK, ресурсы, Panorama, HUD, Custom Games.
- docs/01-vpk-source2.md — VPK, compiled resources, CLI-команды.
- docs/02-dota2-mod-manager-modkit.md — подтверждённые команды Dota 2 Mod Manager.
- docs/03-panorama-ui.md — Panorama, layout, JavaScript, CSS, XML.
- docs/04-panorama-api-inventory.md — API-сигнатуры игроков, сущностей, инвентаря и координат экрана.
- docs/05-inventory-hud-feasibility.md — этапы и ограничения Inventory Tracker HUD.
- docs/06-validation-checklist.md — критерии тестирования и выпуска.
- docs/07-known-pitfalls.md — распространённые ошибки и диагностика.
- docs/08-rag-ingestion.md — как индексировать базу в RAG.
- vendor/dota2-mod-manager/ — полный upstream AI Skill Dota 2 Mod Manager и справочники под GPL-3.0; исходная лицензия включена.
- vendor/panorama-types/ — upstream TypeScript declarations ModDota под MIT.
- SOURCES.md — происхождение, версии, лицензии и ссылки.

## Важное

TypeScript declaration подтверждает, что функция присутствует в опубликованном наборе типов. Это НЕ доказывает, что конкретная функция доступна в конкретном контексте HUD обычного матчмейкинга, что она возвращает сведения о скрытом противнике или что Valve разрешает конкретный способ модификации клиента. Runtime-проверка обязательна.

База не содержит клиент Dota 2, игровых VPK, защищённых игровых ресурсов или бинарников инструментов. Она содержит документацию, исходные API declarations и инструкции.

Источники проверены 2026-12-31. Зафиксированные upstream commit SHA и ограничения перечислены в SOURCES.md. Перед практическим релизом обновить исходники и повторить тесты после крупных обновлений Dota 2 или ModKit.

## Лицензия

Авторские материалы этой базы распространяются под MIT License. Файлы в vendor/panorama-types сохраняют MIT notice ModDota. Сторонние инструменты и исходные проекты имеют собственные лицензии; см. SOURCES.md.
