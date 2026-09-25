# Lúmina W - Changelog

> Última actualización: 2026-09-25
> Generado por el sync desde `git log` de la rama de cada repo fuente.

## 2026-09-25

| Repo | PR | Cambio |
|---|---|---|
| blog-w | #24 | ci(ci): run the gh-based workflows on the ephemeral lumina-w runner |
| blog-w | #23 | ci(ci): run ci jobs on the ephemeral lumina-w runner |
| luminaw-page | #17 | ci(ci): run the gh-based workflows on the ephemeral lumina-w runner |
| luminaw-page | #16 | ci(ci): run ci jobs on the ephemeral lumina-w runner |
| terracore-back | #193 | ci(ci): run the gh-based workflows on the ephemeral lumina-w runner |
| terracore-back | #191 | ci(ci): run commitlint on the ephemeral lumina-w runner |
| terracore-front | #154 | ci(ci): run the gh-based workflows on the ephemeral lumina-w runner |
| terracore-page | #115 | ci(ci): run ci jobs on the ephemeral lumina-w runner |
| okroot-back | #48 | ci(ci): run the gh-based workflows on the ephemeral lumina-w runner |
| okroot-back | #47 | ci(ci): run ci jobs on the ephemeral lumina-w runner |
| okroot-front | #49 | ci(ci): run ci jobs on the ephemeral lumina-w runner |
| okroot-page | #36 | ci(ci): run the gh-based workflows on the ephemeral lumina-w runner |
| okroot-page | #35 | ci(ci): run ci jobs on the ephemeral lumina-w runner |
| agents | - | docs(docs): point the version notes at v4.7.0 |
| agents | - | feat(ci): lint dependabot commits without the header length rules |

## 2026-09-24

| Repo | PR | Cambio |
|---|---|---|
| blog-w | #22 | ci(ci): call shared CI/CD workflows from lumina-w/agents |
| blog-w | #20 | docs(docs): mark readme review with agents version |
| blog-w | #18 | docs(docs): add last-revised date to readme |
| luminaw-page | #15 | feat(api): migrate leads to shared database |
| luminaw-page | #14 | ci(ci): call shared CI/CD workflows from lumina-w/agents |
| luminaw-page | #12 | docs(docs): add last reviewed date to readme |
| terracore-back | #189 | ci(ci): run ci jobs on the ephemeral lumina-w runner |
| terracore-back | #184 | chore(config): adopt @lumina-w/dev-standards for commitlint and hooks |
| terracore-back | #185 | ci(ci): call shared CI/CD workflows from lumina-w/agents |
| terracore-back | #182 | fix(ci): grant actions read to the promotion check wait |
| terracore-back | #181 | ci(ci): remove obsolete claude code review workflow |
| terracore-back | #178 | docs(docs): update vps address, test count and workflow list |
| terracore-back | #180 | docs(docs): add last revision date to readme |
| terracore-back | #177 | chore(docs): update checkpoint after statement retrieve fix |
| terracore-back | #176 | fix(security): deny statement retrieve for facility scoped users |
| terracore-back | - | 1 actualizaciones de dependencias |
| terracore-front | #153 | ci(ci): run commitlint on the ephemeral lumina-w runner |
| terracore-front | #152 | ci(ci): run ci jobs on the ephemeral lumina-w runner |
| terracore-front | #146 | chore(ci): add .nvmrc and use feat as the branch type |
| terracore-front | #147 | ci(ci): call shared CI/CD workflows from lumina-w/agents |
| terracore-front | #144 | feat(ui): cover every sidebar module in the navigation tour |
| terracore-front | #140 | fix(ci): grant actions read to the promotion check wait |
| terracore-front | #138 | ci(ci): remove obsolete claude code review workflow |
| terracore-front | #132 | chore(deploy): promote dev to stg |
| terracore-front | #136 | docs(docs): add last-reviewed date to readme |
| terracore-front | #100 | chore(release): promote dev to stg |
| terracore-page | - | test(ci): try shared commitlint from the agents branch |
| terracore-page | #111 | feat(api): migrate leads to shared database |
| terracore-page | #108 | docs(config): point the landing staging domain at www-stg |
| terracore-page | #101 | feat(api): send the lead email notification through brevo |
| terracore-page | #102 | ci(ci): call shared CI/CD workflows from lumina-w/agents |
| terracore-page | #99 | docs(config): document where each env var comes from per environment |
| terracore-page | #104 | fix(ui): align data export promise with the 90-day download window |
| terracore-page | #103 | fix(ui): load vercel web analytics and speed insights in the browser |
| terracore-page | #96 | fix(ci): grant actions read to the promotion check wait |
| terracore-page | #94 | ci(ci): remove obsolete claude code review workflow |
| terracore-page | #86 | chore(deploy): promote dev to stg |
| terracore-page | #93 | ci(ci): run lighthouse on dev and stg pull requests |
| terracore-page | #92 | docs(docs): add last-reviewed date to readme |
| terracore-page | #90 | docs(docs): drop nonexistent analytics test from jsdom example |
| terracore-page | - | 1 actualizaciones de dependencias |
| okroot-back | #46 | ci(ci): call shared CI/CD workflows from lumina-w/agents |
| okroot-front | #48 | ci(ci): call shared CI/CD workflows from lumina-w/agents |
| okroot-page | #34 | feat(api): migrate leads to shared database |
| okroot-page | #33 | ci(ci): call shared CI/CD workflows from lumina-w/agents |
| okroot-page | - | 1 actualizaciones de dependencias |
| agents | - | fix(ci): stop the docs-sync report from contradicting itself |
| agents | - | docs(docs): correct callers, fix mode, codeql and docs-sync claims |
| agents | - | feat(ci): skip the header length check on dependabot pr titles |
| agents | - | feat(ci): add a start-postgres action for runners without docker |
| agents | - | fix(ci): raise the incremental docs-sync turn limit to 70 |
| agents | - | feat(ci): support the ephemeral lumina-w runners in every workflow |
| agents | - | docs(docs): document every workflow, its callers and the dev agent |
| agents | - | feat(ci): accept runner label arrays and repo commitlint deps |
| agents | - | feat(ci): add shared CI/CD reusable workflows |
| agents | - | fix(ci): raise the dev agent turn limit to 80 |
| agents | - | feat(ci): commit the dev agent checkpoint outside claude |
| agents | - | fix(ci): let the dev agent edit its checkpoint and ban em dashes |
| agents | - | docs(docs): document the v4.Y.Z tagging and rollback rule |
| agents | - | fix(ci): quote dev agent summary step and raise small turn limit |
| agents | - | ci(docs-sync): remove Google Drive mirror |

## 2026-09-23

| Repo | PR | Cambio |
|---|---|---|
| blog-w | - | Primer sync: estado base en `d57e36f` |
| luminaw-page | - | Primer sync: estado base en `d0d4fd0` |
| terracore-back | - | Primer sync: estado base en `1e630e4` |
| terracore-front | - | Primer sync: estado base en `2fd0aad` |
| terracore-page | - | Primer sync: estado base en `abbfd15` |
| okroot-back | - | Primer sync: estado base en `9b9f4ee` |
| okroot-front | - | Primer sync: estado base en `5349806` |
| okroot-page | - | Primer sync: estado base en `5c961c8` |
| agents | - | Primer sync: estado base en `27b69c7` |

