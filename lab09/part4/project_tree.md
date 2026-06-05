# Структура part4

```text
part4/
├── project_tree.md
├── boundary_rules.md
└── example_files/
    ├── generated/
    │   └── GeneratedOrderRuntime.cs
    └── runtime/
        └── OrderRuntimeExtensions.cs
```

Як це влаштовано:

- `example_files/generated/` — тут лежать тільки файли, які генератор перезаписує. Вручну не чіпаємо.
- `example_files/runtime/` — ручний код, який розширює generated-рантайм. Генератор цю папку не зачіпає.
- JSON DSL-моделі — вхід генерації, можна редагувати.
