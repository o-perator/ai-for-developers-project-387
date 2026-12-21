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

Workflow [AI pull request review](.github/workflows/ai-review.yml) запускает
независимое AI-ревью при открытии PR, новом коммите (`synchronize`), повторном
открытии и переводе PR в состояние готовности к ревью. Черновики пропускаются;
ревью запускается после перевода PR в состояние готовности и при последующих
коммитах. Для запуска необходим GitHub Actions secret `ANTHROPIC_API_KEY`.
Критерии находятся в
[`REVIEW.md`](REVIEW.md). Workflow использует критерии из базовой версии PR,
поэтому изменение `REVIEW.md` в проверяемой ветке не заменит правила ревью.

Каждое задание ограничено 15 минутами. Запуски одного PR объединены через
concurrency: новый коммит отменяет устаревший запуск. Workflow получает только
`contents: read` и `pull-requests: write`; action передаётся ограниченный
`GITHUB_TOKEN`. AI может читать diff и файлы, а также оставлять PR-комментарии,
но инструменты изменения файлов запрещены. Он не применяет исправления,
не коммитит и не пушит. Результат — вспомогательный анализ, а не замена
человеческому ревью.

Добавьте GitHub Actions secret `ANTHROPIC_API_KEY` с API-ключом Anthropic:
**Settings → Secrets and variables → Actions**. Без настроенного секрета
action не сможет выполнить AI-ревью. Секреты недоступны workflow для
PR из форков; кроме того, этот action по умолчанию пропускает такие PR, поэтому
для них нужно отдельное ревью человеком. Использование API может тарифицироваться
поставщиком.

Шаблон [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md)
просит описать проверки, риск и воздействие, а также способ отката.

## Исходные материалы первого проекта

- [Спецификация](https://github.com/o-perator/ai-for-developers-project-386/blob/main/docs/spec.md)
- [ADR-0001: отдельные адреса страниц календаря](https://github.com/o-perator/ai-for-developers-project-386/blob/main/docs/adr/0001-separate-calendar-pages.md)
- [Исходный трекер задач](https://github.com/o-perator/ai-for-developers-project-386/issues)

Документы спецификации, словарь и решение также сохранены в этом репозитории: [`docs/spec.md`](docs/spec.md), [`GLOSSARY.md`](GLOSSARY.md), [`docs/adr/`](docs/adr/).

## О Хекслете

[Хекслет](https://ru.hexlet.io/) — школа программирования: авторские программы обучения с практикой, поддержкой наставников и реальными проектами, которые остаются в резюме.
