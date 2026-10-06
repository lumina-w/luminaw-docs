# Reporte de sync 2026-10-06 (incremental)

## Docs

| Doc | Resultado |
|---|---|
| status | Actualizado y renombrado a `status-2026-10-06.md`: actividad de terracore-back (4 commits) y terracore-front (4 commits), y 5 puntos marcados como resueltos |
| context, roadmap, product, git-flow | Sin cambios: los cambios del rango no los afectan |
| business-model | Protegido, no editado |

## Desincronizaciones

| Doc | Qué decía | Qué dice el repo | Acción |
|---|---|---|---|
| Ninguna | | | |

## Inconsistencias en los repos (solo reporte)

- terracore-front sigue mergeando commits con scope `billing` (`29d63ad`, #226) y su `.commitlintrc.json` local no lo incluye; el hallazgo ya abierto en `status` sigue vigente.
- Los commits terracore-back#263 a #266 y terracore-front#226 a #229 están firmados como `Co-authored-by: Claude`; no es una inconsistencia de código, solo se anota.

## Dudas para la usuaria

- Los cambios de terracore son de producto (billing, auth, nginx) y su documentación vive en `terracore-docs`; aquí solo entran en `status`. ¿Se desea reflejar algo más en `roadmap`? No verificado.

## Generado por script

- Modo: incremental
- Docs asignados a Claude: context, status, roadmap, product, git-flow
- Docs generados por script: changelog-2026-10-06.md
