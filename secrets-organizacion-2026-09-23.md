# Secrets de GitHub a nivel de organización

> Vive en `lumina-w/luminaw-docs` (aplica a toda la organización).

> Última actualización: 2026-09-23. Niveles verificados el 2026-09-18 con `gh secret list`; los secrets nuevos desde entonces solo se verificaron como **referenciados** en los workflows de `origin/dev` (no su nivel).

Registro de los secrets de GitHub Actions que viven en la organización
`lumina-w` y no en cada repo. Aquí solo van **nombres y ubicación**, nunca
valores.

## GITLEAKS_LICENSE

| Campo | Valor |
|---|---|
| Nivel | Organización `lumina-w` (no repositorio) |
| Repos que lo heredan | `terracore-back`, `terracore-front` |
| Lo consume | Job `gitleaks` de `.github/workflows/ci.yml` en ambos repos, vía `secrets.GITLEAKS_LICENSE` |
| Estado | **Confirmado**, 2026-09-18 |

### Por qué existe

`gitleaks/gitleaks-action@v3` exige una licencia cuando el repo pertenece a
una organización. Sin ella el job `Secret scan (gitleaks)` falla en cada PR.
Al definirlo una sola vez en la organización, los dos repos lo reciben sin
duplicarlo y rotarlo es un único cambio.

### Cómo se confirmó (2026-09-18)

1. `gh secret list -R lumina-w/terracore-back` y
   `gh secret list -R lumina-w/terracore-front`: `GITLEAKS_LICENSE` **no**
   aparece como secret de repositorio en ninguno de los dos.
2. El job `Secret scan (gitleaks)` terminó en `success` en la última
   ejecución verde de `CI` de ambos repos. Si el secret no llegara desde
   ningún lado, ese job fallaría.
3. Ningún job de gitleaks declara `environment:`, así que tampoco puede venir
   de un secret de entorno. La única fuente restante es la organización.

`gh secret list --org lumina-w` devuelve 403 con el token local (requiere
rol de org admin o el scope `admin:org`), así que la verificación directa en
la organización se hace desde la UI:
`github.com/organizations/lumina-w/settings/secrets/actions`.

### Reglas

- No crear un `GITLEAKS_LICENSE` a nivel de repo: taparía el de la
  organización y habría dos valores que rotar.
- Si se crea un repo nuevo en la organización que corra gitleaks, revisar que
  la política de acceso del secret (all repositories o selected
  repositories) lo incluya.
- Si el job de gitleaks empieza a fallar por licencia, revisar primero la
  política de acceso del secret en la organización, después su vigencia.

## Secrets que NO son de organización (referencia)

Para no confundirlos: estos viven a nivel de repositorio (verificado
2026-09-18 con `gh secret list`).

| Repo | Secret | Uso |
|---|---|---|
| terracore-back | `HOSTINGER_SSH_KEY` | Deploy SSH a producción (`cd-production.yml`; `deploy-on-dispatch.yml` corre en el runner self-hosted y no usa secrets) |
| terracore-back | `HOSTINGER_SSH_KEY_STG` | Deploy SSH a staging (`cd-staging.yml`) |
| terracore-front | `TERRACORE_BACK_DISPATCH_TOKEN` | `repository_dispatch` hacia terracore-back tras publicar imagen |
| terracore-front | `VITE_API_URL`, `VITE_GOOGLE_OAUTH_CLIENT_ID`, `VITE_WOMPI_PUBLIC_KEY`, `VITE_WOMPI_BASE_URL` | Build args de la imagen en GHCR |

## Secrets referenciados en workflows, nivel sin verificar (2026-09-23)

Encontrados con `git grep 'secrets\.'` en `.github/` de `origin/dev`. No se pudo confirmar si viven a nivel de repo o de organización (sin `gh` desde este entorno). Confirmar con `gh secret list -R lumina-w/<repo>`.

| Secret | Repos que lo usan | Uso |
|---|---|---|
| `CLAUDE_CODE_OAUTH_TOKEN` | terracore-back, terracore-front, terracore-page | `claude.yml` (agente `dev-ft-ready`) y `claude-code-review.yml` |
| `PROMOTE_TOKEN` | terracore-back, terracore-front, terracore-page | `promote-dev-to-stg.yml` (el `GITHUB_TOKEN` no dispara checks de PR) |
| `GH_READ_TOKEN` | terracore-back | `docs-sync.yml`: checkout de los 3 repos |
| `GOOGLE_SERVICE_ACCOUNT_KEY` | terracore-back | `docs-sync.yml`: escritura en Google Drive |

## Secrets que necesita el sync diario de docs (por crear)

| Secret | Dónde | Uso |
|---|---|---|
| `CLAUDE_CODE_OAUTH_TOKEN` | organización `lumina-w` (recomendado, así lo heredan todos los `<proyecto>-docs`) | `claude-code-action` en `docs-daily-sync` |
| `DOCS_SOURCES_READ_TOKEN` | organización `lumina-w` | Token de solo lectura (fine-grained PAT o GitHub App, permiso `contents: read`) sobre los repos de código de cada proyecto |
