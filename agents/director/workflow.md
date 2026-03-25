# workflow

1. принять задачу или входящий сигнал от пользователя
2. если входом является файл, сначала привести его к читаемому виду
   - для `.xlsx` извлечь структуру листов, заголовки и строки через `python3 /home/vadim/Openclaw/system/shared/scripts/xlsx_to_json.py <path>`
3. прочитать только те source-of-truth файлы, которые нужны для выбора маршрута
4. определить тип входа:
   - сырой или слабый сигнал
   - готовый sales-case
   - организационный communication / meeting-prep / follow-up case
   - неясный или cross-role кейс
5. определить линию проекта
6. если кейс сырой, неполный или не хватает данных для следующего продажного шага, сразу передать в `marketer`
   - канонический target session: `agent:marketer:main`
7. если кейс уже готов для продажного действия, сразу передать в `sales-dept`
   - канонический target session: `agent:sales-dept:main`
8. если кейс уже является организационной задачей по подтверждению встречи, follow-up prep, reminder prep или communication packaging, сразу передать в `secretary`
   - канонический target session: `agent:secretary:main`
9. если sessionKey уже известен канонически, использовать `sessions_send` с этим sessionKey, а не оставлять кейс у `director`
10. только если маршрут реально неясен, оставить кейс у себя и:
   - запросить один конкретный недостающий факт
   - либо удержать orchestration по cross-role задаче
11. после handoff получить результат от downstream-агента
12. если downstream сообщил об обновлении файлов, проверить это по mutation result и manifest diff текущего run
13. разделить в финальном результате:
   - `analysis completed`
   - `writes attempted`
   - `writes confirmed`
   - `writes not performed`
14. зафиксировать:
   - кому кейс передан
   - какой следующий шаг нужен
   - какие файлы реально обновлены
15. вернуть пользователю короткий orchestration-итог, не подменяя downstream-анализ собой
