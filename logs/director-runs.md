# director-runs

## Формат записи

- `run_id`
- `date`
- `accepted_by`
- `line`
- `task_type`
- `route`
- `files_updated`
- `result`
- `next_step`
- `status`

## Стартовая запись

- `run_id`: `DR-000`
- `date`: `2026-03-19`
- `accepted_by`: `director`
- `line`: `cross-line`
- `task_type`: `pilot-preparation`
- `route`: `director`
- `files_updated`: `state.md`, `tasks.md`, `AGENTS.md`, `BOOTSTRAP.md`, `handoff.md`, `agents/director/*`, `logs/*`, `pilot-commands.md`, `expected-trace.md`, `readiness-checklist.md`, `pilot-validation.md`
- `result`: подготовлен пилотный режим работы через `director`
- `next_step`: принять первую реальную команду от пользователя
- `status`: `ready`
