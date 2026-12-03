# Задание 01. Подключение GitHub и Cloudflare

**Результат:** код хранится в приватном репозитории GitHub с защищённой веткой `main`, GitHub Actions может развёртывать Workers в Cloudflare.

**Кто выполняет:** команды в терминале выполняет человек или ИИ-ассистент. Входить в аккаунты, создавать токены и вводить секреты может только человек. Значения токенов не записываются в файлы, чат и журналы.

## 1. Первый коммит

1. Создать `.gitignore`:
   ```text
   .DS_Store
   node_modules/
   .wrangler/
   .dev.vars*
   .env*
   coverage/
   playwright-report/
   test-results/
   ```
2. Выполнить `git status` и убедиться, что в списке нет `.DS_Store`, `.dev.vars`, `.env`.
3. Сделать коммит:
   ```bash
   git add -A
   git commit -m "chore: initial project structure"
   ```

## 2. GitHub

1. Включить двухфакторную аутентификацию в аккаунте.
2. Создать приватный репозиторий и отправить код:
   ```bash
   gh repo create <name> --private --source . --push
   ```
3. Settings → Code security: включить Dependabot alerts, secret scanning, push protection.
4. Создать `.github/CODEOWNERS`, где `<owner>` — логин инженера:
   ```text
   /src/contracts/               @<owner>
   /src/tests/acceptance/        @<owner>
   /src/prompts/                 @<owner>
   /src/workers/*/wrangler.toml  @<owner>
   /infra/                       @<owner>
   /.github/                     @<owner>
   /CLAUDE.md                    @<owner>
   /docs/engineering/            @<owner>
   ```
5. Settings → Rules → New branch ruleset для `main`:
   - изменения только через pull request;
   - обязательный review владельца кода;
   - запрет force push и удаления ветки.
6. Settings → Actions → General → Workflow permissions: только чтение.
7. Settings → Environments: создать `preview`, `staging`, `production`. Для `production` включить required reviewers и разрешить развёртывание только из `main`.

## 3. Cloudflare

1. Включить двухфакторную аутентификацию в аккаунте.
2. Скопировать Account ID: Workers & Pages → правая панель.
3. Создать токен: My Profile → API Tokens → Create Custom Token.
   - Права на уровне аккаунта: Workers Scripts — Edit, D1 — Edit, Workers R2 Storage — Edit, Queues — Edit, Account Settings — Read.
   - Доступ только к этому аккаунту.
   - Срок действия: 90 дней.
4. Подключить локальный терминал. Это личная авторизация разработчика, она хранится на машине и допустима. Токен из шага 3 на машину не сохраняется:
   ```bash
   npx wrangler login
   npx wrangler whoami
   ```

## 4. Секреты в GitHub

Выполняет человек. Команда запрашивает значение токена интерактивно, поэтому оно не сохраняется в истории терминала:

```bash
for env in preview staging production; do
  gh secret set CLOUDFLARE_API_TOKEN --env "$env"
  gh variable set CLOUDFLARE_ACCOUNT_ID --env "$env" --body "<account-id>"
done
```

## 5. Инструкция по замене токена

Создать `docs/RUNBOOK.md` с разделом «Замена токена Cloudflare»:
- где создаётся токен и с какими правами;
- где он хранится: секреты окружений GitHub;
- как заменить: создать новый, обновить секреты, удалить старый;
- срок действия и дата следующей замены.

Значения токенов в документ не записываются.

## Проверка

- [ ] В репозитории GitHub есть коммит, в нём нет `.DS_Store`, `.dev.vars` и секретов.
- [ ] Прямой `git push` в `main` отклоняется.
- [ ] Pull request с изменением в `src/contracts/` требует review владельца.
- [ ] Push protection блокирует коммит с тестовой строкой токена.
- [ ] Окружения `preview`, `staging`, `production` существуют, `production` требует подтверждения.
- [ ] В каждом окружении есть `CLOUDFLARE_API_TOKEN` и `CLOUDFLARE_ACCOUNT_ID`.
- [ ] У токена только перечисленные права.
- [ ] `npx wrangler whoami` показывает нужный аккаунт.
- [ ] `docs/RUNBOOK.md` описывает замену токена без значений.
