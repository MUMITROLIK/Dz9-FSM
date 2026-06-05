# Правила розмежування

## Що можна редагувати вручну

- `part4/example_files/runtime/OrderRuntimeExtensions.cs` — ручні розширення поверх згенерованого рантайму.
- JSON-моделі: `part1/warehouse_flow_fsm.json`, `part2/support_ticket_fsm.json`, `part3/payment_retry_fsm_v1.json`, `part3/payment_retry_fsm_v2.json`, `part5/models/*.json` — це вхідні дані генератора, їх можна міняти.
- Документація і звіти: `part3/regeneration_report.md`, `part4/project_tree.md`, `part4/boundary_rules.md`.
- Генератори: `part1/Codegen.cs`, `part2/TestCodegen.cs`, `part5/Program.cs` — написані вручну.

## Що не можна редагувати вручну

- `part1/GeneratedWarehouseRuntime.cs` — виходить з `part1/Codegen.cs`.
- `part2/GeneratedSupportTests.cs` — виходить з `part2/TestCodegen.cs`.
- `part3/generated_before/*.cs` і `part3/generated_after/*.cs` — для diff-аналізу, не трогати.
- `part5/generated/*.cs` — генерується CLI-утилітою.
- Будь-який файл з префіксом `Generated` — власність генератора, руками не міняємо.

## Правило регенерації

Якщо потрібно змінити поведінку FSM — змінюємо JSON або генератор, потім перезаписуємо generated-файли командою генерації. Вносити правки прямо в `Generated*.cs` не має сенсу — вони просто перезапишуться при наступному запуску.
