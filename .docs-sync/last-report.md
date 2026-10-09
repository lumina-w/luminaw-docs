# Reporte de sync 2026-10-09 (incremental)

## Docs
| Doc | Resultado |
|---|---|
| status | Actualizado y renombrado a `status-2026-10-09.md`: actividad de terracore-back (#272) y terracore-front (#237), pie con los nuevos SHAs |
| context, roadmap, product, git-flow | Sin cambios: los cambios de terracore (perfil propio) no afectan su contenido |

## Desincronizaciones
| Doc | Qué decía | Qué dice el repo | Acción |
|---|---|---|---|
| status | Mencionaba "solo el admin cambia su `full_name`" (sync anterior) | Ahora también `phone` y `position` son solo admin, y el correo lo edita cualquier rol | Agregado en la actividad del 2026-10-09; el texto histórico se conserva |

## Inconsistencias en los repos (solo reporte)
- terracore-back `docs/API.md` sigue diciendo que "Mismas reglas que `register/`" aplica a cargo y teléfono, aunque ahora solo el admin los cambia (no es contradicción, solo contexto).
- Siguen abiertas las del status; ninguna nueva.

## Dudas
- Solo se leyeron los diffs de `CLAUDE.md`, `docs/API.md`, `views.py`, `serializers_users.py` y los del front en `ProfileModal.tsx`, `email.ts` y `login-page.tsx`; los tests no se revisaron.
- El pie de status usa los SHAs de terracore del manifest; los SHAs de okroot en el pie anterior (`daa56e5`, `8611039`, `765d773`) difieren de los del manifest (`d7cc29f`, `392f1db`, `f19c377`). No los cambié porque no hubo commits de okroot en este rango; ¿confirmas cuál es el correcto?

## Generado por script

- Modo: incremental
- Docs asignados a Claude: context, status, roadmap, product, git-flow
- Docs generados por script: changelog-2026-10-09.md
