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

## Secrets de organización vigentes (2026-09-23)

Lista y visibilidad tomadas de la configuración de la organización (Settings > Secrets and variables > Actions). Solo nombres, nunca valores.

| Secret | Visibilidad | Lo usa | Notas |
|---|---|---|---|
| `CLAUDE_CODE_OAUTH_TOKEN` | Todos los repos | Dev agent (`agents/dev-agent.yml`), Claude review y sync de docs (`agents/docs-sync.yml`) | Token de la suscripción de Claude |
| `DOCS_SOURCES_READ_TOKEN` | 11 repos (8 de código + 3 `*-docs`) | Sync de docs (lee los repos de código) y dev agent (lee `<proyecto>-docs`) | Fine-grained PAT, Contents: Read-only, sobre los 8 repos de código, `agents` y los 3 `*-docs`. Rotar antes de que expire |
| `PROMOTE_TOKEN` | 8 repos de código | `automerge-dev` y `promote-dev-to-stg` | PAT o App token: con el `GITHUB_TOKEN` el push a `dev` no dispararía workflows |
| `GOOGLE_SERVICE_ACCOUNT_KEY` | 3 repos `*-docs` | Espejo de solo lectura en Drive del sync de docs | JSON de la cuenta de servicio `projects-docs-sync@lumina-w.iam.gserviceaccount.com` (proyecto de GCP `lumina-w`), editor de las carpetas `terracore/terracore-docs`, `okroot/okroot-docs` y `luminaw/luminaw-docs` en Drive (verificado 2026-09-23) |
| `GITLEAKS_LICENSE` | 2 repos (terracore-back, terracore-front) | Job gitleaks de CI | Ver sección arriba |

Eliminado el 2026-09-23: `GH_READ_TOKEN` (solo lo usaba el sync viejo a Drive de terracore-back, retirado en el PR #170).

Incidente 2026-09-23: `GOOGLE_SERVICE_ACCOUNT_KEY` de organización se borró por una indicación errónea. Se recreó el mismo día con una cuenta de servicio nueva en el proyecto de GCP `lumina-w` (`projects-docs-sync`); la cuenta anterior (`terracore-docs-sync-428`, proyecto `terracore-495322`) ya no tiene acceso a las carpetas de Drive.

---
*Última actualización: 2026-09-23*
