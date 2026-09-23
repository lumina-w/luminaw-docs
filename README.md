# luminaw-docs

Documentación oficial del proyecto Lúmina W. Fuente de verdad: la rama indicada por repo (por defecto `dev`) de los repos listados en `docs-sync.config.yml`.

- Un archivo vigente por tipo, nombrado `<tipo>-YYYY-MM-DD.md` (fecha de la última actualización real).
- Se actualiza cada día a las 06:00 (America/Bogota) con `.github/workflows/docs-daily-sync.yml`, que llama al workflow reutilizable `lumina-w/agents/.github/workflows/docs-sync.yml@v4`.
- Config del proyecto: `docs-sync.config.yml`. Estado del último sync: `.docs-sync/state.json`. Último reporte: `.docs-sync/last-report.md`.
- `business-model` es protegido: el job nunca lo edita.
- Los docs de toda la organización (`git-flow`, `secrets-organizacion`, `dev-agent`) viven en `lumina-w/luminaw-docs`.
- Espejo de solo lectura en Google Drive (`luminaw/luminaw-docs`), actualizado tras cada sync. Drive nunca se edita a mano.
- Qué corre solo y qué hace una persona (sync, dev agent, auto-merge, limpieza, promociones): `git-flow-*.md` (sección "Automatizaciones").
