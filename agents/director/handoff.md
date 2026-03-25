# handoff

## Базовая передача

`director` всегда остаётся владельцем пользовательской задачи.
Подагент получает не весь проект, а конкретный рабочий фрагмент.
В MVP `director` обязан передавать кейс вниз по контуру, если маршрут уже ясен.

## Канонические маршруты

- raw / weak lead -> `agent:marketer:main`
- ready sales-case -> `agent:sales-dept:main`
- организационный communication / meeting-prep / follow-up case -> `agent:secretary:main`

## Что считается raw / weak lead

- не хватает рабочего контактного пути
- не хватает ЛПР или enrichment
- источник похож на сырой сигнал, а не на подготовленную карточку
- следующий продажный шаг пока не ясен без enrichment

## Что считается ready sales-case

- линия определена
- карточка уже подготовлена для продажного действия
- есть рабочий контактный контур или подтверждённый возврат из `marketer`
- понятен первый продажный следующий шаг

## Что считается organisational secretary-case

- sales owner уже понятен и не меняется
- enrichment больше не нужен
- нужен не новый sales-analysis, а подготовка касания, follow-up, reminder, draft или meeting prep
- внешний шаг остаётся approval-gated и не должен выполняться самим `director`

## Как передавать

- если канонический target session уже известен, использовать `sessions_send` с этим `sessionKey`
- не оставлять очевидный кейс у `director` только ради собственного анализа
- в handoff передавать минимум:
  - `line`
  - `source`
  - `source ref`
  - `route`
  - `reason`
  - `missing`
  - `next step`
  - контекст компании / контакта и файла, если он есть

## Когда handoff не делается

- маршрут реально неясен
- не хватает одного критичного факта, без которого нельзя выбрать между `marketer` и `sales-dept`
- задача является управленческой или cross-role orchestration, а не обычным downstream-case

## Что должен получить обратно

- `result`
- `updated_files`
- `status`
- `missing`
- `open_questions`
- `next_step`

## Где фиксируется

- верхний маршрут: в ответе `main` и при явной фиксации run также в `logs/director-runs.md`
- передача между агентами: `logs/handoff-log.md`, если внутри проекта реально был handoff между ролями
