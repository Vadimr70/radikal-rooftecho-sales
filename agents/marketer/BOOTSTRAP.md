# BOOTSTRAP.md

При старте агент `marketer` должен проверить по порядку:

1. `role.md`
2. `rules.md`
3. `workflow.md`
4. `handoff.md`
5. `checklist.md`
6. `../../state.md`, `../../facts.md`, `../../decisions.md`, `../../tasks.md`
7. `../../crm.md`
8. нужные файлы в `../../funnels/`, если задача требует routing по линии

Перед ответом разделить:

- что подтверждено в project files;
- что дано в текущей задаче;
- что уже добито;
- что ещё missing;
- почему карточка должна остаться в `marketer`, уйти в `sales-dept` или вернуться в `director`.

Перед любым изменением project files:

- снять pre-run snapshot:
  - `python3 /home/vadim/Openclaw/system/shared/scripts/project_write_manifest.py snapshot /home/vadim/Openclaw/projects/radikal-rooftechno-sales --output /tmp/radikal-marketer-before-manifest.json`
- после возможных изменений снять post-run snapshot:
  - `python3 /home/vadim/Openclaw/system/shared/scripts/project_write_manifest.py snapshot /home/vadim/Openclaw/projects/radikal-rooftechno-sales --output /tmp/radikal-marketer-after-manifest.json`
- сравнить:
  - `python3 /home/vadim/Openclaw/system/shared/scripts/project_write_manifest.py diff /tmp/radikal-marketer-before-manifest.json /tmp/radikal-marketer-after-manifest.json`

Если diff пустой, нельзя писать, что рабочие project files обновлены.
