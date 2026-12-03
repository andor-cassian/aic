# Задание 02. Приведение репозитория в рабочее состояние

**Выполнять после:** задания 01.

**Результат:** после клонирования проект устанавливается несколькими командами, `npm run check` проверяет код и архитектуру, общий код в `src/platform/` готов и покрыт тестами.

**Не входит:** воркеры, функциональность продукта, база данных, интерфейс, CI/CD, развёртывание.

**Кто выполняет:** человек или ИИ-ассистент. Список пакетов и решение о стеке утверждает инженер до установки пакетов.

**Порядок работы:** ветка `chore/repository-setup`, один pull request.

## 1. Решение о стеке

Создать `docs/adr/0001-stack.md` по шаблону `docs/adr/0000-TEMPLATE.md`:
- JavaScript (ES modules), без компиляции и проверки типов;
- Hono, Cloudflare Workers, D1, Zod, Vitest, Playwright;
- один `package.json` для всех воркеров, первый воркер создаётся вместе с первой функциональностью;
- статус `Proposed`. Статус `Accepted` ставит инженер.

## 2. Пакеты

Показать список инженеру и устанавливать только после утверждения.

| Пакет | Назначение |
| --- | --- |
| `hono` | Маршрутизация HTTP и middleware |
| `zod` | Проверка входных данных и конфигурации |
| `vitest` | Модульные тесты |
| `@playwright/test` | E2E-тесты |
| `eslint`, `@eslint/js`, `globals`, `prettier` | Линтинг и форматирование |
| `dependency-cruiser` | Проверка направления импортов |
| `knip`, `jscpd` | Поиск неиспользуемого и дублированного кода |

`wrangler` и пакеты для тестов в среде Workers добавляются вместе с первым воркером.

## 3. Конфигурация

1. `package.json`: `"private": true`, `"type": "module"`, версия Node в `engines`. `package-lock.json` хранится в git.
2. `.nvmrc` с той же версией Node.
3. `eslint.config.js`:
   - пустой `catch` запрещён;
   - `export default` разрешён только в `src/workers/*/index.js` и файлах конфигурации;
   - `require` запрещён;
   - неиспользуемые переменные и необъявленные имена запрещены.
4. Конфигурация dependency-cruiser:
   - воркер не импортирует код другого воркера;
   - `domain/` не импортирует `adapters/`, `api/`, `platform/` и `hono`;
   - `shared/` импортирует только `contracts/`;
   - циклические импорты запрещены.
5. Конфигурация knip: точки входа `src/platform/**/*.js` и тесты, чтобы общий код без воркеров не считался неиспользуемым.
6. `vitest.config.js`: краткий вывод `dot`.
7. `playwright.config.js`: адрес приложения из переменной окружения.

## 4. Команды

| Команда | Что выполняет |
| --- | --- |
| `npm run check` | `eslint .`, `prettier --check .`, `depcruise src`, `knip`, `jscpd src`, `vitest run`, `node scripts/build-engineering-index.js --check` |
| `npm run test:acceptance` | `vitest run src/tests/acceptance --passWithNoTests` |
| `npm run test:e2e` | `playwright test --pass-with-no-tests` |
| `npm run eval` | Пока выводит «eval не настроен» и завершается с кодом 0 |
| `npm run format` | `prettier --write .` |

Добавить `npm run test:e2e` в раздел «Команды» файла `CLAUDE.md`.

## 5. Общий код в `src/platform/`

Каждый файл покрыт тестом рядом с ним: `<name>.test.js`.

| Файл | Что делает |
| --- | --- |
| `config.js` | Принимает объект переменных окружения, проверяет схемой Zod, при ошибке выбрасывает понятную ошибку с именем переменной |
| `logger.js` | Пишет журнал в JSON: `timestamp`, `level`, `event`, `trace_id`. Не пишет заголовки авторизации, IP, персональные данные |
| `errors.js` | Класс ошибки приложения с `code` и HTTP-статусом, ответ в формате `application/problem+json` |
| `middleware/trace.js` | Middleware Hono: берёт `trace_id` из заголовка `traceparent` или создаёт новый |
| `middleware/errors.js` | Middleware Hono: перехватывает ошибки, пишет их в журнал, отвечает в формате `application/problem+json` |

## 6. Документация

- `README.md`: назначение проекта (черновик), быстрый запуск не более 5 команд.
- `docs/SETUP.md`: версия Node, установка, команды проверки.
- `docs/LIMITATIONS.md`: таблица «Ограничение | Обходной путь | План».
- `CHANGELOG.md`: пустой файл.

## 7. Проверка

Проверить, что правила ловят нарушения: временно добавить каждое нарушение, убедиться, что `npm run check` падает, затем удалить.

- [ ] Команды быстрого запуска из `README.md` работают в чистой копии репозитория.
- [ ] `npm run check` завершается без ошибок.
- [ ] Импорт из `adapters/` в `domain/` ломает `npm run check`.
- [ ] Импорт из `src/workers/a/` в `src/workers/b/` ломает `npm run check`.
- [ ] Пустой `catch`, `require` и `export default` вне разрешённых файлов ломают линтер.
- [ ] Тест `config.js`: без обязательной переменной выбрасывается ошибка с её именем.
- [ ] Тест `logger.js`: строка журнала является JSON с `trace_id` и без заголовка `Authorization`.
- [ ] Тест middleware: ошибка в обработчике превращается в ответ `application/problem+json` с полем `code`.
- [ ] `npm run test:acceptance`, `npm run test:e2e` и `npm run eval` завершаются с кодом 0.
- [ ] Создан `docs/adr/0001-stack.md`, пакеты совпадают с утверждённым списком.

После проверки открыть pull request: понятное человеку описание, перечень выполненных пунктов и раздел «Ручная проверка» с шагами. Review выполняется в новой сессии ИИ-ассистента, затем инженером.
