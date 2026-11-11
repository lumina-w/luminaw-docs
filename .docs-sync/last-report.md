# Reporte de sync incremental: 2026-11-11

## Docs

| Doc | Resultado |
|---|---|
| git-flow | Actualizado (`git-flow-2026-11-11.md`): tipo de rama `feat`, excepción de terracore-front retirada, referencia a dev-standards 0.6.2 |
| status | Actualizado (`status-2026-11-11.md`): actividad, pendiente de `leads.sql`, `BRANCH_PROTECTION_TOKEN`, hallazgo de `feat` resuelto |
| roadmap | Actualizado (`roadmap-2026-11-11.md`): pendiente de alinear `supabase/leads.sql` |
| dev-agent | Actualizado (`dev-agent-2026-11-11.md`): `repo-sync` con 12 repos, rama por defecto, `allow_auto_merge`, `extra_required_checks`; `start-postgres` con instalación por apt |
| context | Sin cambios |
| secrets-organizacion | Sin cambios (no menciona `BRANCH_PROTECTION_TOKEN`; ver dudas) |
| business-model | Protegido, no tocado |

## Desincronizaciones

| Doc | Qué decía | Qué dice el repo | Acción |
|---|---|---|---|
| git-flow | Tipos de rama con `feature`; `terracore-front` como excepción con `feat` | Los 8 `shared-git-flow.md` (dev-standards 0.6.2) listan `feat` | Corregido |
| dev-agent | `repo-sync` aplica a 8 repos | `repo-sync.config.yml` lista 12 (suma 4 Kairo) | Corregido |
| dev-agent | `start-postgres` sin detalle de runners | `ubuntu-latest` ya no trae PostgreSQL 16; la acción lo instala con apt | Corregido |
| status | Hallazgo abierto sobre `feat` en terracore-front | Resuelto por 0.6.2 | Movido a resuelto |

## Inconsistencias en los repos (solo reporte)

- El texto compartido de git flow declara once repos y la frase "8 repos" sigue en otros docs y en `agents` (README y comentarios), mientras los repos Kairo no están entre las fuentes de este sync.
- `agents/.github/repo-sync.config.yml` incluye `kairo-docs`, pero el `shared-git-flow.md` lista solo `kairo-back`, `kairo-front` y `kairo-page`.
- El pendiente de `leads.sql` está en luminaw-page y okroot-page; en terracore-page no hay commit equivalente en este rango (no verificado).
- Los commits de `agents` `7a8e94b`, `c6317a8` y `94900c7` (2026-11-10) cambian la lista de repos de `repo-sync`, pero la tabla de callers del dev agent y `git-flow` siguen en 8 repos de código (los Kairo no tienen caller todavía, según el comentario de la config).

## Dudas para la usuaria

1. ¿Documentamos los repos Kairo (`kairo-back`, `kairo-front`, `kairo-page`, `kairo-docs`) en `context` y `git-flow`? Hoy no están entre las fuentes de este sync y no verifiqué nada de ellos.
2. ¿`BRANCH_PROTECTION_TOKEN` debe aparecer en `secrets-organizacion`? Hoy solo lo describe el README de `agents`.
3. ¿Ya se aplicó `supabase/leads.sql` en producción? Sigue como no verificado.

## Generado por script

- Modo: incremental
- Docs asignados a Claude: context, status, roadmap, git-flow, secrets-organizacion, dev-agent
- Docs generados por script: changelog-2026-11-11.md
