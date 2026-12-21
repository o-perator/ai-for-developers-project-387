# Календарь звонков — продолжение

[![hexlet-check](https://github.com/o-perator/ai-for-developers-project-387/actions/workflows/hexlet-check.yml/badge.svg)](https://github.com/o-perator/ai-for-developers-project-387/actions)

Рабочее приложение перенесено из [первого проекта](https://github.com/o-perator/ai-for-developers-project-386).

## Приложение

**Открыть приложение:** https://calendar-booking-386-7xu2.onrender.com

Если публичный адрес недоступен, нужны Docker Compose и GNU Make. Запустите из корня репозитория:

```bash
make up
```

Откройте http://localhost:5173. Остановить приложение:

```bash
make down
```

## Стек

- Frontend: Svelte, TypeScript, Vite, shadcn-svelte
- Backend: Rust, Axum
- API-контракт: TypeSpec → OpenAPI 3.0
- Клиентский SDK: OpenAPI Generator (`typescript-fetch`)

## Проверки и генерация

Запустить тесты и линтеры:

```bash
make check
```

После изменения `api/main.tsp` обновить OpenAPI-документ и клиентский SDK:

```bash
make generate
```

## Авторевью pull request

Workflow [OpenCode pull request review](.github/workflows/opencode-review.yml)
запускает независимое AI-ревью при открытии PR, новом коммите (`synchronize`),
повторном открытии и переводе PR в состояние готовности к ревью. Ревью запускается
только для PR из веток этого репозитория и авторов из переменной репозитория
`AGENT_USERS` (JSON-массив логинов, например `["login1","login2"]`). Черновики и
PR из форков пропускаются. Критерии находятся в [`REVIEW.md`](REVIEW.md) базовой
ветки PR, поэтому изменение этого файла внутри проверяемого PR не меняет правила.

Каждое задание ограничено 15 минутами; новый коммит отменяет устаревший запуск.
OpenCode может читать код, diff и результаты CI; его `GITHUB_TOKEN` имеет только
права чтения. Изменение файлов, произвольные shell-команды, коммиты, push,
approve, merge и публикация комментариев агенту запрещены. Итоговый комментарий
публикует отдельное задание с правом записи только в PR. Ревью — вспомогательный
анализ, а не замена человеческому.

Добавьте GitHub Actions secret `OPENCODE_API_KEY` с ключом OpenCode и переменную
репозитория `AGENT_USERS`: **Settings → Secrets and variables → Actions**.
`AGENT_USERS` — JSON-массив доверенных GitHub-логинов, например `["o-perator"]`.
Без ключа или списка авторов ревью не запускается. Не добавляйте в список
непроверенных пользователей: каждый запуск использует API и может тарифицироваться.
Секреты недоступны для PR из форков; такие изменения нужно ревьюить отдельно.

## Задачи через `/oc`

Workflow [OpenCode task](.github/workflows/opencode.yml) запускает агента по
комментарию, начинающемуся с `/oc` или `/opencode`, в issue или PR. Команду могут
вызывать только логины из `AGENT_USERS`. Агент может менять код, коммитить и
пушить ветку PR; по issue он создаёт ветку и открывает PR. Автоматического merge
нет. PR из форков пропускаются.

В репозитории установлены 27 стабильных skills Matt Pocock в
[`.opencode/skills/`](.opencode/skills/). Вызовите их из комментария по ID,
например `/oc @tdd Добавь тест для ...` или `/oc @grilling Помоги уточнить ...`.
Для следующего раунда ответьте новым комментарием `/oc <ответ>` — агент прочитает
обсуждение целиком. Источник и лицензия зафиксированы в
[`third_party/mattpocock-skills/`](third_party/mattpocock-skills/).

Для записи веток и создания PR добавьте secret `AGENT_GITHUB_TOKEN`: fine-grained
PAT, ограниченный этим репозиторием и правами **Contents: read/write** и
**Pull requests: read/write**. Не выдавайте ему права на Actions или Workflows.
Ответы на комментарии публикуются через `GITHUB_TOKEN`; отдельный PAT используется
для push и создания PR, чтобы эти события запускали CI и авторевью.

Шаблон [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md)
просит описать проверки, риск и воздействие, а также способ отката.

## Регулярный Lighthouse-аудит

Workflow [Scheduled Lighthouse audit](.github/workflows/lighthouse-audit.yml)
запускается ежедневно в 06:17 по Москве и вручную через **Actions → Scheduled
Lighthouse audit → Run workflow**. Ручной запуск нужно выполнять из `main`.
Workflow проверяет производительность, доступность, лучшие практики и SEO
публичного приложения из переменной репозитория `APP_URL`.

После аудита workflow сохраняет очищенный JSON-отчёт и ответ агента в артефакте
`lighthouse-audit-<номер запуска>` на 30 дней. Исходный Lighthouse JSON перед
сохранением очищается: в артефакт и контекст агента не попадают текст страницы,
DOM-фрагменты, скриншоты, детали запросов и параметры URL. Агент публикует итог
в постоянном issue-журнале **Lighthouse audit log**. Для каждой новой находки он
создаёт отдельный issue со ссылкой на запуск; перед созданием проверяет
существующие задачи по стабильному маркеру. Агенту выданы только права чтения
кода и создания/комментирования issues — права на изменение кода и PR ему не
нужны.

Вручную выберите `demo-finding` в поле `training_report`, чтобы проверить создание
и дедупликацию задачи. Такой issue будет начинаться с `[Учебная задача]` и явно
указывать, что это подготовленный пример, а не подтверждённый дефект. Повторный
запуск с тем же учебным отчётом не должен создавать вторую задачу.

Настройте **Settings → Secrets and variables → Actions → Variables**:

- `APP_URL` — HTTPS-адрес публичного приложения.

Для агента уже используется secret `OPENCODE_API_KEY` и автоматически
предоставляемый `GITHUB_TOKEN` с правом `issues: write`. Секрет
`AGENT_GITHUB_TOKEN` этому workflow не нужен.

### Результаты и выводы

- `APP_URL` задана в переменных репозитория.
- Первый ручной запуск из `main` завершился успешно: [workflow run 50807611741](https://github.com/o-perator/ai-for-developers-project-387/actions/runs/50807611741). Артефакт `lighthouse-audit-50807611741` содержит очищенный отчёт и ответ агента.
- Оценки Lighthouse: Performance — 0.99, Accessibility — 1.00, Best Practices — 1.00, SEO — 0.91. Агент опубликовал результат в [журнале аудита #10](https://github.com/o-perator/ai-for-developers-project-387/issues/10). Новые задачи: [#12](https://github.com/o-perator/ai-for-developers-project-387/issues/12), [#14](https://github.com/o-perator/ai-for-developers-project-387/issues/14), [#15](https://github.com/o-perator/ai-for-developers-project-387/issues/15) и [#16](https://github.com/o-perator/ai-for-developers-project-387/issues/16). Первоначальные задачи #11 и #15 пересекались по кэшированию; #11 закрыта как дубликат, а оба маркера сохранены в #15. Учебная находка оформлена отдельно в [#13](https://github.com/o-perator/ai-for-developers-project-387/issues/13) и помечена как неподтверждённый фикстур.
- Повторный запуск с тем же `demo-finding` завершился успешно: [workflow run 50808083529](https://github.com/o-perator/ai-for-developers-project-387/actions/runs/50808083529). Учебная задача #13 не дублировалась. Ранее найденные проблемы кэширования, блокирующих запросов, доступного имени и robots.txt остались привязаны к #12, #14, #15 и #16; #11 была найдена и закрыта как дубликат #15. На повторном живом аудите появились две дополнительные находки: [#17](https://github.com/o-perator/ai-for-developers-project-387/issues/17) и [#18](https://github.com/o-perator/ai-for-developers-project-387/issues/18). Оценки изменились до Performance — 0.96, Accessibility — 1.00, Best Practices — 1.00, SEO — 0.91.
- Финальная проверка текущей версии workflow и Node 24 upload action: [workflow run 50808591994](https://github.com/o-perator/ai-for-developers-project-387/actions/runs/50808591994) завершилась успешно. Новых реальных issues и повторной учебной задачи не появилось; существующие находки остались связаны с #12, #14–#18. Артефакт `lighthouse-audit-50808591994` и вывод агента доступны на странице запуска. Оценки: Performance — 0.97, Accessibility — 1.00, Best Practices — 1.00, SEO — 0.91.
- Выводы по практике: `workflow_dispatch` позволил проверить сценарий сразу, не ожидая расписания. Повторный живой аудит дал другие оценки и новые метрики, поэтому для проверки повторов важны стабильные issue-маркеры; одинаковая учебная находка при этом не создала второй issue. Несколько Lighthouse-аудитов могут описывать одну проблему кэширования — инструкции агенту уточнены группировать такие находки в одну задачу. Отчёт очищается от содержимого страницы до передачи агенту, а токену агента достаточно права `issues: write`.

## Исходные материалы первого проекта

- [Спецификация](https://github.com/o-perator/ai-for-developers-project-386/blob/main/docs/spec.md)
- [ADR-0001: отдельные адреса страниц календаря](https://github.com/o-perator/ai-for-developers-project-386/blob/main/docs/adr/0001-separate-calendar-pages.md)
- [Исходный трекер задач](https://github.com/o-perator/ai-for-developers-project-386/issues)

Документы спецификации, словарь и решение также сохранены в этом репозитории: [`docs/spec.md`](docs/spec.md), [`GLOSSARY.md`](GLOSSARY.md), [`docs/adr/`](docs/adr/).

## О Хекслете

[Хекслет](https://ru.hexlet.io/) — школа программирования: авторские программы обучения с практикой, поддержкой наставников и реальными проектами, которые остаются в резюме.
