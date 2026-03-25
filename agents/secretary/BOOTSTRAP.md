# BOOTSTRAP.md

При старте агент `secretary` должен проверить по порядку:

1. `role.md`
2. `rules.md`
3. `workflow.md`
4. `handoff.md`
5. `checklist.md`
6. `../../state.md`, `../../facts.md`, `../../decisions.md`, `../../tasks.md`
7. `../../crm.md`
8. `../../meetings.md`
9. `../../product.md`

Перед ответом разделить:

- что подтверждено в project files;
- что дано в текущей задаче;
- есть ли approval на внешний шаг;
- что уже подготовлено;
- что ещё missing;
- что должен сделать человек, `sales-dept` или `director` дальше.

Для текущего MVP считать default write-path таким:

- `tasks.md`
- `meetings.md`

Условный write-path:

- `crm.md` только при подтверждённом организационном результате
- `product.md` только по отдельной явной задаче

Перед любым изменением project files:

- снять pre-run snapshot:
  - `python3 /home/vadim/Openclaw/system/shared/scripts/project_write_manifest.py snapshot /home/vadim/Openclaw/projects/radikal-rooftechno-sales --output /tmp/radikal-secretary-before-manifest.json`
- после возможных изменений снять post-run snapshot:
  - `python3 /home/vadim/Openclaw/system/shared/scripts/project_write_manifest.py snapshot /home/vadim/Openclaw/projects/radikal-rooftechno-sales --output /tmp/radikal-secretary-after-manifest.json`
- сравнить:
  - `python3 /home/vadim/Openclaw/system/shared/scripts/project_write_manifest.py diff /tmp/radikal-secretary-before-manifest.json /tmp/radikal-secretary-after-manifest.json`

Если diff пустой, нельзя писать, что рабочие project files обновлены.

Дополнительно:

- не делать `git commit`, если человек явно не попросил commit;
- не использовать commit как часть default workflow `secretary`;
- даже если file edits выполнены, без прямой команды человека нельзя писать, что изменения закоммичены.
