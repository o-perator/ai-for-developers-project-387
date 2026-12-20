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

## Исходные материалы первого проекта

- [Спецификация](https://github.com/o-perator/ai-for-developers-project-386/blob/main/docs/spec.md)
- [ADR-0001: отдельные адреса страниц календаря](https://github.com/o-perator/ai-for-developers-project-386/blob/main/docs/adr/0001-separate-calendar-pages.md)
- [Исходный трекер задач](https://github.com/o-perator/ai-for-developers-project-386/issues)

Документы спецификации, словарь и решение также сохранены в этом репозитории: [`docs/spec.md`](docs/spec.md), [`GLOSSARY.md`](GLOSSARY.md), [`docs/adr/`](docs/adr/).

## О Хекслете

[Хекслет](https://ru.hexlet.io/) — школа программирования: авторские программы обучения с практикой, поддержкой наставников и реальными проектами, которые остаются в резюме.
