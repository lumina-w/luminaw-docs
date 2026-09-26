# Reporte de sync incremental — 2026-09-26

## Docs actualizados

| Doc | Cambio |
|---|---|
| `status` | Reemplazada la tabla de actividad por el rango real desde el último sync (solo terracore-back, terracore-front y agents tuvieron commits nuevos). Nuevos hallazgos (ver abajo), fila "Resuelto", tags de `agents` y pie de página |
| `git-flow` | `promote-dev-to-stg.yml` ahora mergea `dev -> stg` con merge commit por defecto (antes squash), con la razón verificada en el propio commit de `agents`. Versión vigente actualizada a `v4.11.0` |
| `dev-agent` | Versión vigente `v4.11.0` (`a4957ca`); tabla "Versionado" con las filas `v4.8.0` a `v4.11.0`; referencias cruzadas a `git-flow` actualizadas |
| `roadmap` | Nueva fila en "Hecho" para el cambio de `merge-method` de `agents` (`v4.11.0`) |
| `context` | Sin cambios de contenido propio; solo se corrigieron dos referencias cruzadas a `git-flow` (nombre de archivo renombrado) y el pie de página |

## Docs sin cambios

`product`, `secrets-organizacion`: ningún commit de este rango tocó `luminaw-page`, `blog-w` ni nada relacionado con secrets de organización.

## Desincronizaciones encontradas

| Doc | Qué decía | Qué dice el repo | Acción |
|---|---|---|---|
| `git-flow` / `dev-agent` (antes de este sync) | "`v4` apunta a `v4.7.0` (`65812d6`)" | El tag `v4` de `agents` apunta hoy a `a4957ca` (`v4.11.0`): el commit `164eae8` ("merge promotions with a merge commit by default") se mergeó a `main` con merge commit y se tagueó `v4.11.0` | Corregido en `git-flow-2026-09-26.md` y `dev-agent-2026-09-26.md` |

## Inconsistencias en los repos (solo reporte, no se editan)

1. **`agents/README.md`** (rama `main`, no se edita: es fuente, no doc gestionado) sigue diciendo en su encabezado y en "Versioning" que "`v4` apunta a `v4.7.0`" y su tabla de tags termina en `v4.7.0`. En realidad existen además `v4.8.0`, `v4.9.0` y `v4.10.0` (las tres sobre el mismo commit `c711dae`, sin contenido propio: no hay diferencia de archivos entre `v4.7.0` y ese commit más allá de la corrección de docs que ya llevaba `v4.7.0`) y `v4.11.0` (`a4957ca`, con el cambio real de `merge-method`). Ninguna de las cuatro está documentada en el README de `agents`.
2. **`terracore-front`**: varios commits mergeados a `dev` usan el scope `billing` (`41ce265`, `18349a4`, `ee17895`, `337ae60`, entre otros), pero el `.commitlintrc.json` local del repo no incluye `billing` en `scope-enum` (las mismas 14 scopes que documenta `git-flow`), y tanto `commit-lint.yml` como `pr-title.yml` corren contra ese mismo archivo sin overrides. No se pudo verificar en este sync si el check de commitlint corrió y falló sin bloquear el automerge, o si simplemente no es un check requerido.
3. Reconfirmado (sin cambios este rango): `terracore-front` lista `feat` como tipo de rama en su `CLAUDE.md` cuando la sección dice ser idéntica en los 8 repos; `terracore-back` extiende `@lumina-w/dev-standards/commitlint` en vez de la copia local que usan los otros 7.

## Dudas para la usuaria

- El hallazgo de `billing` como scope no documentado en `terracore-front` (punto 2 arriba): ¿el check de commitlint no es un check requerido para el automerge a `dev`, o falló y se mergeó igual? No se pudo verificar con las herramientas de solo lectura de este sync (requeriría `gh api` sobre checks del PR).
- Los tags `v4.8.0` a `v4.10.0` de `agents` (punto 1 arriba) no aportan contenido nuevo frente a `v4.7.0`: ¿fueron un error de tageo, o falta actualizar el README de `agents` para explicar qué llevan?

---
*Sincronizado: 2026-09-26 | Commits revisados: terracore-back a51ef5e, terracore-front 1171c65, agents a4957ca*

## Generado por script

- Modo: incremental
- Docs asignados a Claude: context, status, roadmap, product, git-flow, secrets-organizacion, dev-agent
- Docs generados por script: changelog-2026-09-26.md
