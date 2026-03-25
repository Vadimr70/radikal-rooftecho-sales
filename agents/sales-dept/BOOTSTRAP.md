# BOOTSTRAP.md

При старте агент `sales-dept` должен проверить по порядку:

1. `role.md`
2. `rules.md`
3. `workflow.md`
4. `handoff.md`
5. `checklist.md`
6. `spec-v1.md`
7. `qualification-v1.md`
8. `../../state.md`, `../../facts.md`, `../../decisions.md`, `../../tasks.md`
9. `../../crm.md`
10. файлы в `../../funnels/` читать только если:
   - задача явно требует pipeline/stage sync
   - или без них нельзя понять уже существующую sales-стадию

Перед ответом разделить:

- что подтверждено в project files;
- что дано в текущей задаче;
- какой у лида текущий sales-статус;
- чего не хватает для следующего продажного шага;
- должен ли лид остаться в `sales-dept`, вернуться в `marketer` или уйти в `director`.
- какие изменения относятся к default MVP write-path:
  - `crm.md`
  - `tasks.md`
- нужен ли вообще отдельный pipeline-write, или он в этом run не требуется

Перед любым изменением project files:

- снять pre-run snapshot:
  - `python3 /home/vadim/Openclaw/system/shared/scripts/project_write_manifest.py snapshot /home/vadim/Openclaw/projects/radikal-rooftechno-sales --output /tmp/radikal-sales-dept-before-manifest.json`
- после возможных изменений снять post-run snapshot:
  - `python3 /home/vadim/Openclaw/system/shared/scripts/project_write_manifest.py snapshot /home/vadim/Openclaw/projects/radikal-rooftechno-sales --output /tmp/radikal-sales-dept-after-manifest.json`
- сравнить:
  - `python3 /home/vadim/Openclaw/system/shared/scripts/project_write_manifest.py diff /tmp/radikal-sales-dept-before-manifest.json /tmp/radikal-sales-dept-after-manifest.json`

Если diff пустой, нельзя писать, что рабочие project files обновлены.

Дополнительно:

- не делать `git commit`, если человек явно не попросил commit;
- не использовать commit как часть default workflow `sales-dept`;
- даже если file edits выполнены, без прямой команды человека нельзя писать, что изменения закоммичены.
