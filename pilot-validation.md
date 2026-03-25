# pilot-validation

Проверка ниже логическая. Реальные клиенты, сделки и встречи не выдумывались и не вносились.

## Сценарий 1

- `task`: поиск потенциальных заказчиков по линии Radikal
- `line`: `radikal-contracting`
- `route`: `main -> director -> marketer -> sales-dept`
- `files`: `funnels/radikal-contracting/leads.md`, `funnels/radikal-contracting/opportunities.md`, `crm.md`, `tasks.md`, при явной фиксации run также `logs/*`
- `status`: логика маршрута корректна

## Сценарий 2

- `task`: разнести входящий контакт в CRM
- `line`: зависит от входа, но определяется сразу
- `route`: `main -> director -> sales-dept`
- `files`: `crm.md`, `tasks.md`, при необходимости `handoff.md` и `logs/*`
- `status`: логика маршрута корректна

## Сценарий 3

- `task`: подготовка встречи и тезисов по RoofTechno
- `line`: `rooftechno-material`
- `route`: `main -> director -> secretary`, при необходимости `main -> director -> technologist -> secretary`
- `files`: `meetings.md`, `crm.md`, при необходимости `product.md` и `logs/*`
- `status`: логика маршрута корректна

## Сценарий 4

- `task`: рекламная гипотеза и контур доверия
- `line`: `cross-line` или конкретная линия
- `route`: `main -> director -> ads-manager`
- `files`: `ads.md`, `reviews.md`, `tasks.md`, при явной фиксации run также `logs/*`
- `status`: логика маршрута корректна

## Сценарий 5

- `task`: первичная работа по тендеру
- `line`: зависит от тендера, определяется сразу
- `route`: `main -> director -> marketer -> sales-dept -> secretary`
- `files`: `tenders.md`, `tasks.md`, при необходимости `meetings.md` и `logs/*`
- `status`: логика маршрута корректна
