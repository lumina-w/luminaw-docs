# Reporte de sync: 2026-09-25 (incremental)

## Docs actualizados

| Doc | Cambio principal |
|---|---|
| `git-flow-2026-09-25.md` | Los 8 repos de código migraron todos sus callers compartidos (y el job propio de `ci.yml`) al runner efímero self-hosted `[self-hosted, build, lumina-w]`; tabla de "sigue en ubuntu-latest" reescrita con lo que verifiqué por `grep` directo (no por las tablas de cada `CLAUDE.md`, que estaban desactualizadas en varios repos). `v4` pasa de `v4.6.0` a `v4.7.0` (`65812d6`): `shared-commitlint.yml` ahora exime a los commits de `dependabot[bot]` del límite de largo de cabecera, igual que ya hacía `shared-pr-title.yml`. terracore-page ya no llama `shared-commitlint.yml` desde una rama, sino desde `@v4`. |
| `dev-agent-2026-09-25.md` | Versión vigente `v4.7.0`; el input `runner-label` ya no dice "ningún caller lo pasa hoy", los 8 lo pasan; agregada la fila `v4.7.0` a la tabla de versionado. |
| `context-2026-09-25.md` | La afirmación "todos corren en `ubuntu-latest`" para luminaw-page y blog-w ya no es cierta: los 9 workflows de ambos repos corren en el runner efímero desde el 2026-09-25 (PR #16/#17 luminaw-page, #23/#24 blog-w). |
| `status-2026-09-25.md` | Actividad del ciclo (commits y PRs de los 9 repos fuente), tags de `agents` hasta `v4.7.0`, dos hallazgos resueltos (versión en README/CONTRIBUTING.md de agents; `commit-lint.yml` de terracore-page apuntando a una rama) y un hallazgo nuevo (sección de ejemplo del README de agents describe la adopción de runners efímeros como parcial, ya no lo es). |
| `roadmap-2026-09-25.md` | Dos filas nuevas en "Hecho": migración a runners efímeros y exención de Dependabot en commitlint. |

## Sin cambios

`secrets-organizacion-2026-09-24.md`: ningún workflow cambiado en este ciclo agrega, quita o referencia un secret distinto a los ya documentados. No se tocó.

## Desincronizaciones encontradas y corregidas

| Doc | Qué decía | Qué dice el repo | Acción |
|---|---|---|---|
| `git-flow` | Runners efímeros solo en terracore-back, terracore-front y un caller de prueba de terracore-page | Los 8 repos de código los usan en (casi) todos sus callers y en `ci.yml` | Reescrita la sección "Runners" con la lista verificada de lo que sigue en `ubuntu-latest` |
| `git-flow` / `dev-agent` | `v4` apunta a `v4.6.0` (`ff97ba2`) | Los tags muestran `v4` = `v4.7.0` = `65812d6` | Actualizado en ambos docs |
| `git-flow` | terracore-page llama `shared-commitlint.yml@feat/self-hosted-runner-support` | Ahora llama `@v4` (PR #115) | Quitada la nota de excepción |
| `status` | agents README/CONTRIBUTING.md decían "`v4` apunta a `v4.5.0`" | Corregido en agents#22 a `v4.7.0` | Movido de "hallazgos abiertos" a "resuelto" |

## Inconsistencias en los repos (solo reporte, no se editó código fuente)

- **agents/README.md**: sigue diciendo que el gitleaks de terracore-front usa el runner `["self-hosted", "build", "terracore-front"]`; el workflow real usa `["self-hosted", "build", "lumina-w"]`. No corregido en este ciclo (no era parte del diff).
- **agents/README.md**: la sección de ejemplo (líneas ~76-94) sigue describiendo a terracore-page llamando `shared-commitlint.yml` desde la rama `feat/self-hosted-runner-support` y la adopción de runners efímeros como algo parcial (solo terracore-back/front). Ambas cosas cambiaron el 2026-09-25 y el README de agents no se actualizó en ese punto.
- Las inconsistencias ya reportadas en ciclos anteriores sobre `.commitlintrc.json` (terracore-back vs. el resto) y el tipo de rama `feat` vs. `feature` en terracore-front siguen abiertas; no cambiaron en este ciclo.

## Dudas para la usuaria

Ninguna.

---
*Sincronizado: 2026-09-25 | Commits revisados: agents c711dae, blog-w 1d11dd6, luminaw-page 5f46c61, terracore-back d2056df, terracore-front 2fc9c65, terracore-page a5e37fe, okroot-back daa56e5, okroot-front 8611039, okroot-page 765d773*

## Generado por script

- Modo: incremental
- Docs asignados a Claude: context, status, roadmap, git-flow, secrets-organizacion, dev-agent
- Docs generados por script: changelog-2026-09-25.md
