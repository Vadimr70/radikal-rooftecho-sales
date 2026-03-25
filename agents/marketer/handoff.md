# handoff

Upstream по roof-лидам: `roofscanner -> marketer`.
`roofscanner` здесь трактуется только как инструмент / подпроцесс `marketer`, а не как отдельный first-level agent.

## Что получает от `sales-dept` или `director`

- `line`
- `source`
- `source ref`
- `route`: `marketer`
- `reason`
- `missing`
- `next step`
- текущий `company/contact`
- `raw phone`, `normalized phone`, `phone status`, если они есть
- `why`, если уже сформулировано краткое обоснование

## Когда принимает лид в работу

- понятно, чего именно не хватает до следующего продажного шага
- лид уже прошёл triage и не является мусорной строкой
- есть `line` и `source ref`
- если вход пришёл из `roofscanner`, сырой сигнал уже подлежит очистке и дедупликации внутри `marketer`, а не передаётся в продажи напрямую

## Что считается достаточным для возврата в `sales-dept`

- найден ЛПР или подтверждён рабочий контакт
- понятен следующий продажный шаг
- критичный пробел, из-за которого лид попал в `marketer`, закрыт
- если источник был `roofscanner`, карточка очищена от шума, дедуплицирована и разведена по нужной линии

## Что считается недостаточным для возврата в `sales-dept`

- контакт по-прежнему невалиден или не найден
- ЛПР не найден, если он был критичен
- enrichment не дал данных, меняющих следующий продажный шаг

## Передаёт в

- `sales-dept`
- `director`

## Обновляет

- `crm.md`
- `funnels/radikal-contracting/leads.md`
- `funnels/radikal-contracting/opportunities.md`
- `funnels/rooftechno-material/leads.md`
- `funnels/rooftechno-material/opportunities.md`
- `facts.md` при необходимости

## Возвращает обратно

- `result`
- `status`
- `updated_files`
- `line`
- `source`
- `source ref`
- `route`: `sales-dept` или `director`
- `reason`
- `missing`
- `next_step`
- что добито:
  - `contact`
  - `lpr`
  - `company context`
  - `routing fit`
- найденные:
  - `validated phone/email`, если есть
