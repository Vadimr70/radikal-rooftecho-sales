# handoff

## Что получает от `director`

- два допустимых режима входа:
  - natural ready sales-case
  - structured handoff

### Natural ready sales-case от `director`

- линия определена или достаточно вероятна для следующего продажного шага
- объект, контекст потребности или сценарий работы подтверждён достаточно для первого sales-step
- есть рабочий контактный контур
- понятен конкретный следующий продажный шаг
- если уже известны, дополнительно передаются:
  - `source`
  - `source ref`
  - `date`
  - `company/contact`
  - `region`
  - `type`
  - `need/context`
  - `current status`
  - `meeting result`
  - `next touch`

### Structured handoff от `marketer`

- `line`
- `source`
- `source ref`, если он есть
- `date`, если есть
- `company/contact`
- `region`, если уже известен
- `type`, если уже определён
- `need/context`
- что из коммерчески значимого:
  - подтверждено
  - со слов контакта
  - требует проверки
- при импорте:
  - `historical stage/status`
  - `historical amount`
  - `revival angle`, если он реально есть

## Когда принимает лид в работу

- есть core readiness для первого продажного шага:
  - линия определена или достаточно вероятна
  - есть подтверждённый объект, контекст потребности или сценарий работ
  - есть рабочий контактный контур или уже подтверждённый возврат из `marketer`
  - понятен конкретный продажный следующий шаг
- вторичные поля, если их ещё нет, уходят в `missing`, а не блокируют старт

## Когда возвращает лид в `marketer`

- нет core readiness для первого продажного шага
- нет ЛПР
- контакт слабый, невалидный или устаревший
- нужен внешний поиск или company enrichment
- без enrichment нельзя сделать осмысленный первый контакт

## Что обязательно передаёт в `marketer`

- `line`
- `source`
- `source ref`
- `route`: `marketer`
- `reason`
- `missing`
- `next step`
- текущий `company/contact`
- `raw phone`, `normalized phone`, `phone status`, если они есть
- `why`, если краткое обоснование уже есть

## Что считается достаточным для handoff в `marketer`

- понятно, что именно нужно искать или валидировать
- текущая карточка уже не дублируется
- следующий шаг зависит от enrichment, а не от обычного follow-up

## Что считается недостаточным для handoff в `marketer`

- не определена линия даже на вероятностном уровне
- не подтверждён объект, контекст потребности или сценарий работ
- нет рабочего контактного контура
- не понятно, чего именно не хватает
- в handoff нет причины возврата и ожидаемого результата исследования

## Когда `marketer` возвращает лид обратно

- найден ЛПР
- подтверждён рабочий контакт
- есть достаточный enrichment для первого продажного шага
- либо исследование завершено неудачей и это явно зафиксировано

## Передаёт в

- `marketer`
- `secretary`
- `director`

## Обновляет

- `crm.md`
- `tasks.md`
- `funnels/radikal-contracting/pipeline.md` — только по явной задаче на stage-sync
- `funnels/rooftechno-material/pipeline.md` — только по явной задаче на stage-sync

## Возвращает обратно

- `result`
- `updated_files`
- `source`
- `source ref`
- `need`
- `lead_class`
- `why`
- `missing`
- `import_disposition`, если источник был импортом
- при наличии follow-up:
  - `task_source`
  - `task_source_ref`
  - `task_route`
  - `task_reason`
  - `task_missing`
  - `task_next_step`
  - `task_owner`
  - `task_priority`
  - `task_status`
  - `task_action`
  - `task_goal`
  - `task_success_criteria`
- `next_step`
- `open_questions`
- `status`: `updated` / `needs-data` / `blocked`
- `commit_status`: по умолчанию `not_requested`; без прямой команды человека commit не делать
