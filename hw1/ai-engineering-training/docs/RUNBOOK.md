# Runbook

## Ротация токена Cloudflare

**Когда:** по истечении срока токена, при подозрении на утечку, при уходе человека, у которого был доступ.

**Где хранится:** в секретах GitHub репозитория `andor-cassian/aic`: `CLOUDFLARE_API_TOKEN` и `CLOUDFLARE_ACCOUNT_ID`. В репозитории, в `.env`, `.dev.vars` и на машинах токена нет (SEC-01). Account ID при ротации не меняется.

### Шаги

1. **Создать новый токен.** dash.cloudflare.com/profile/api-tokens → Create Token → шаблон «Edit Cloudflare Workers». Account policy: Include → наш аккаунт. Zone policy: Include → All zones from an account → наш аккаунт. Continue to summary → Create Token. Токен показывается один раз.
2. **Сразу заменить секрет.** GitHub → `aic` → Settings → Secrets and variables → Actions → `CLOUDFLARE_API_TOKEN` → Update → вставить → Update secret. Либо `gh secret set CLOUDFLARE_API_TOKEN --repo andor-cassian/aic` со скрытым вводом. Токен никуда больше не вставлять.
3. **Проверить.** Перезапустить последнее развёртывание: Actions → workflow → Re-run. Если workflow ещё нет, проверить, что новый токен в списке API Tokens в статусе Active.
4. **Отозвать старый токен.** API Tokens → старый токен → ⋯ → Delete.
5. **Убрать следы.** Очистить буфер обмена и убедиться, что токен не сохранён в файлах, заметках или истории терминала.
6. **Записать** дату, исполнителя и причину ротации в описании PR или в журнале команды.

### При утечке

Порядок другой: сначала отозвать старый токен (шаг 4), затем шаги 1–3. Проверить Cloudflare → Manage Account → Audit Log на действия с утёкшим токеном и записать находку в `docs/REGISTERS.md`.
