# handoff-log

## Формат записи

- `handoff_id`
- `date`
- `from`
- `to`
- `line`
- `task`
- `files_to_update`
- `result`
- `next_step`
- `status`

## Стартовая запись

- `handoff_id`: `H-000`
- `date`: `2026-03-19`
- `from`: `director`
- `to`: `director`
- `line`: `cross-line`
- `task`: `подготовка пилотного режима`
- `files_to_update`: `logs/*`, `state.md`, `tasks.md`
- `result`: готова схема наблюдаемой работы через `director`
- `next_step`: ждать первую живую задачу
- `status`: `ready`
