# Sync 2026-09-24 (full)

## Docs

| Doc | Resultado |
|---|---|
| context | Creado con contenido verificado (antes placeholder). `context-2026-09-25.md` renombrado a `context-2026-09-24.md` |
| status | Creado con contenido verificado (antes placeholder). `status-2026-09-25.md` renombrado a `status-2026-09-24.md` |
| git-flow | Actualizado |
| secrets-organizacion | Actualizado |
| dev-agent | Actualizado |
| product | Actualizado |
| roadmap | Actualizado |
| design | Actualizado |

No se tocaron `changelog`, `checkpoint`, `business-model` ni el README.

## Desincronizaciones corregidas

| Doc | Qué decía | Qué dice el repo | Acción |
|---|---|---|---|
| dev-agent, git-flow | Turnos 40/20 | `dev-agent.yml`: `max_turns` 80, `small_max_turns` 40 | Corregido |
| dev-agent, git-flow | Versión `v4` sin detalle | `v4` = `v4.6.0` (`ff97ba2`) | Tabla de tags agregada |
| git-flow | 4 workflows compartidos | 14 workflows más la acción `start-postgres`, con callers por repo | Tabla ampliada |
| git-flow | commitlint de terracore-back/front solo extiende `config-conventional`; terracore-page usa `commitlint.config.js` | 7 repos con `.commitlintrc.json` completo (con `seo` y `a11y`); terracore-back extiende `@lumina-w/dev-standards` | Corregido |
| git-flow | Promoción y `validate-pr-base` fuera de terracore sin verificar | Callers en los 8 repos | Marcado como verificado |
| dev-agent | Modo fix no existe porque luminaw-page no tiene `CI` | luminaw-page tiene `CI`; falta `workflow_run` en su `claude.yml` | Corregido |
| dev-agent | Checkpoint lo actualiza el agente | Lo escribe el agente en un temporal y lo commitea el workflow con `PROMOTE_TOKEN`; PR en draft hasta `gh pr ready` | Corregido; 9 capas |
| dev-agent, secrets | `docs-sync.yml` "con espejo a Drive" y `GOOGLE_SERVICE_ACCOUNT_KEY` en uso | Espejo retirado (`v4.2.0`); ningún workflow usa el secret | Corregido |
| secrets | Sin `DEV_STANDARDS_DEPLOY_KEY`; `PROMOTE_TOKEN` sin el dev agent | Los referencian terracore-back y `dev-agent.yml` | Agregados |
| product | Formulario guarda en `contact_submissions` | `public.leads` compartida, consentimiento, códigos, duplicados, solo producción | Reescrita la sección |
| product, roadmap | `CHECKPOINT.md` de blog-w en la raíz | `.claude/CHECKPOINT.md` | Ruta corregida |
| design | `.surface-dark` redefine 4 tokens | Redefine 8 | Corregido; casilla de consentimiento y `Providers` agregados |

## Inconsistencias en los repos (solo reporte)

- agents: README y `CONTRIBUTING.md` dicen que `v4` apunta a `v4.5.0`; el tag apunta a `v4.6.0`. El README ubica el gitleaks de terracore-front en `["self-hosted","build","terracore-front"]`; `ci.yml` usa `lumina-w`.
- terracore-page: `commit-lint.yml` usa `@feat/self-hosted-runner-support`, no `@v4`. Si se borra esa rama, el workflow se rompe.
- "Shared git flow" (8 repos): dice que `.commitlintrc.json` es idéntico en los 8, pero el de terracore-back es distinto. terracore-front usa `feat` como tipo de rama; los otros 7 usan `feature`.
- luminaw-page: `DESIGN.md`, `CLAUDE.md`, `AGENTS.md` y `README.md` tienen tokens viejos y mencionan un video que ya no existe. Los tokens `@theme` no coinciden con `:root`. `CLAUDE.md` dice que no hay `box-shadow`, pero el CSS tiene 3 anillos.
- blog-w: el README dice "agents v4.3.0".
- Placeholders `context`, `status` y `business-model` se crearon con fecha 2026-09-25, pero el commit `b1e429d` es del 2026-09-24 21:32 hora de Bogotá.

## Dudas para la usuaria

1. `GOOGLE_SERVICE_ACCOUNT_KEY` ya no lo usa ningún workflow. ¿Lo borramos de la organización y quitamos la cuenta de servicio de Drive?
2. `DEV_STANDARDS_DEPLOY_KEY`: ¿es secret de organización o de terracore-back? ¿`GITLEAKS_LICENSE` ya está en el almacén de secrets de Dependabot?
3. ¿Ya se aplicó `supabase/leads.sql` en Supabase de producción?
4. `business-model-2026-09-25.md` es protegido y sigue sin contenido. El nombre tiene fecha 2026-09-25 (ver arriba). ¿Lo renombras a mano?

## Generado por script

- Modo: full
- Docs asignados a Claude: context, status, roadmap, product, design, git-flow, secrets-organizacion, dev-agent
- Docs generados por script: changelog-2026-09-24.md, checkpoint-2026-09-24.md
