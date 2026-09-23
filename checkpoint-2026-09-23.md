# Lúmina W - Checkpoint

> Última actualización: 2026-09-23
> Copia del checkpoint de cada repo fuente, generada por el sync. Si difiere, manda el del repo.

## blog-w

Fuente: `CHECKPOINT.md` en `dev`.

# Checkpoint — Blog Lúmina W MVP

**Last updated:** 2026-09-23
**Base commit:** `06fe09b` (`dev`, after PR #6 and PR #7 merged)

## What's Done ✅

- [x] Next.js 15 scaffold (App Router, TypeScript)
- [x] Prisma schema (`User` with `username`, `Post`, `Comment`, `Follow`,
      `Favorite`, `Notification`, `Invitation`, plus NextAuth's `Account`/
      `Session`/`VerificationToken`)
- [x] Supabase client for Storage (`src/lib/supabase.ts`) — not wired to a
      real project yet, see Pending
- [x] NextAuth.js: GitHub + Google OAuth, invite-token flow (no password)
- [x] Database migrations generated and applied against a local Postgres
      (`init` + `add_username_invitation`)
- [x] Components: `Navbar`, `Footer`, `PostCard`, `AuthorCard`,
      `CommentThread`, `ComposeForm`, `InviteForm`
- [x] Pages: home, `/posts/[slug]`, `/profile/[username]`, `/admin/compose`,
      `/auth/signin`, `/auth/invite/[token]`
- [x] API routes: `posts`, `posts/[id]`, `comments`, `favorites`,
      `follow/[userId]`, `auth/[...nextauth]`
- [x] Invite flow: `/auth/invite/[token]` (validate token → set name/username
      → server action creates the user, marks the invitation used, mints the
      session cookie directly)
- [x] Tailwind styling, colors and fonts (Poppins/Raleway) carried over 1:1
      from the previous Astro site's `global.css` — see `DESIGN.md`
- [x] `npx tsc --noEmit` passing
- [x] `npm run lint` passing (no errors or warnings)
- [x] `npm run build` passing
- [x] `vercel-build` script: the production deploy (`VERCEL_ENV=production`)
      runs `prisma migrate deploy` then `next build`; previews only build,
      so an unmerged PR never migrates a database. Migrations run against
      `DIRECT_URL` (`schema.prisma` now has a `directUrl`, separate from the
      pooled `DATABASE_URL` the app uses at runtime)
- [x] Shared git flow of the eight Lúmina W repos: CI `Lint & build` on every
      PR, commitlint on commits and PR titles, `dev -> stg -> main` base check,
      auto-merge into `dev` once required checks pass, daily `dev -> stg`
      promotion and merged-branch cleanup (see `CLAUDE.md` § Git)

## What's Pending ⏳

### Blocking for production (`blog.luminaw.co` on `main`) — Valentina's checklist
- [ ] In Vercel project settings, add `DATABASE_URL` (pooled, port 6543) and
      `DIRECT_URL` (direct, port 5432) with those **exact names**. If you
      connected Supabase via Vercel's native marketplace integration, it
      creates its own variables (`POSTGRES_URL`, `POSTGRES_PRISMA_URL`,
      etc.) — copy those same connection strings into `DATABASE_URL` /
      `DIRECT_URL`, Prisma doesn't read the other names.
- [ ] Add the rest of the env vars from `.env.local.example`: `NEXTAUTH_SECRET`
      (`openssl rand -base64 32`), `NEXTAUTH_URL` (`https://blog.luminaw.co`
      in production), `GITHUB_ID`/`GITHUB_SECRET`, `GOOGLE_CLIENT_ID`/
      `GOOGLE_CLIENT_SECRET`, `ADMIN_EMAIL`, `SUPABASE_URL`/
      `SUPABASE_ANON_KEY`/`SUPABASE_STORAGE_BUCKET`, `BREVO_API_KEY`
- [ ] Register the OAuth apps (GitHub, Google) with the production callback
      URLs (`{NEXTAUTH_URL}/api/auth/callback/github` and `/google`)
- [ ] Verify a sender domain in Brevo so the notification emails actually
      send
- [ ] Redeploy once the env vars are set — `vercel-build` takes care of the
      migrations on the production deploy, nothing to run by hand. Until then
      the production deploy fails at `prisma migrate deploy` (no `DIRECT_URL`).
      Previews no longer need these vars to build
- [ ] Insert a real `Invitation` row (no admin UI for this yet, Phase 2) and
      walk the invite-accept flow once in a browser
- [ ] Re-enter the 3 posts that existed as Markdown on the Astro site
      (`welcome`, `terracore`, `forgotten-portal-pentesting-dockerlabs`) via
      `/admin/compose`

### Known limitations
- No password reset (MVP: invite-only + OAuth, no password exists at all)
- No email verification step beyond the invite token itself
- Comment moderation: none (auto-publish)
- No rate limiting on API routes
- No analytics
- Post body renders as plain text (no Markdown/HTML parser yet)
- The invite-acceptance form (`InviteForm` → server action) was verified by
  type-check and by seeding data directly in Postgres, but not through an
  actual browser submission — no Playwright in this project yet

## Testing Status

- ✅ Build: passing
- ✅ Type check (`tsc --noEmit`): passing
- ✅ Lint: passing
- ✅ Local DB migrations: passing, applied against a real Postgres instance
- ✅ Manual smoke test against seeded data: home, `/profile/[username]`,
     `/auth/invite/[token]` (valid, expired, nonexistent)
- ⏳ No automated test suite (unit or e2e) exists yet — not part of this MVP

## Next Steps

`main` is already deployed on Vercel (`blog-w-olive.vercel.app` /
`blog.luminaw.co`), but it 500s on every page that touches the database —
see "Blocking for production" above for the exact checklist to fix that.
Once those env vars are in and the deploy is green, redo the manual smoke
test (home, a post, a profile, the invite flow) against the real site.

## Deployment Readiness

- [x] All env vars documented (`.env.local.example`)
- [x] Migrations apply automatically on the production deploy (`vercel-build`)
- [ ] Database backup procedure defined (depends on the Supabase plan chosen)
- [ ] Error monitoring (optional for MVP)
- [ ] Performance baseline (Vercel Analytics)

## luminaw-page

Fuente: `-` en `dev`.

Sin checkpoint en el repo.

## terracore-back

Fuente: `.claude/CHECKPOINT.md` en `dev`.

Estado al 2026-09-23 13:30 UTC. Cambio en curso: PR #167.

Flujo git y CI unificado en los seis repos de producto (terracore-back, terracore-front, terracore-page, okroot-back, okroot-front, okroot-page). Regla completa en CLAUDE.md § Shared git flow, bloque idéntico en los seis entre los marcadores shared-git-flow:start/end. Archivos byte-idénticos en los seis: automerge-dev.yml, commit-lint.yml, pr-title.yml, validate-pr-base.yml, delete-merged-branches.yml, promote-dev-to-stg.yml y .commitlintrc.json (tipos y scopes cerrados, scope obligatorio, 72 caracteres; seo y a11y incluidos como scopes). Sin hooks locales: lefthook y commitlint.config.js salieron de terracore-page. Dependabot excluido del auto-merge y con prefijos chore(deps)/chore(ci).

Bloqueo: el secret PROMOTE_TOKEN no existe en ningún repo. automerge-dev.yml y promote-dev-to-stg.yml lo necesitan: hasta que exista, el job enable falla con error explícito y los PR de esta unificación quedan abiertos sin auto-merge. Cuando exista, re-correr el job enable de cada PR.

Pendiente de la usuaria en Settings de cada repo (Claude no tiene permiso de admin): agregar como checks requeridos en dev "PR base must follow dev -> stg -> main" (solo terracore-back y terracore-front lo tienen hoy) y "PR title (Conventional Commits)" (ninguno lo tiene).

## terracore-front

Fuente: `.claude/CHECKPOINT.md` en `dev`.

Estado al 2026-09-23 13:30 UTC. Cambio en curso: PR #126.

Flujo git y CI unificado en los seis repos de producto (terracore-back, terracore-front, terracore-page, okroot-back, okroot-front, okroot-page). Regla completa en CLAUDE.md § Shared git flow, bloque idéntico en los seis entre los marcadores shared-git-flow:start/end. Archivos byte-idénticos en los seis: automerge-dev.yml, commit-lint.yml, pr-title.yml, validate-pr-base.yml, delete-merged-branches.yml, promote-dev-to-stg.yml y .commitlintrc.json (tipos y scopes cerrados, scope obligatorio, 72 caracteres; seo y a11y incluidos como scopes). Sin hooks locales: lefthook y commitlint.config.js salieron de terracore-page. Dependabot excluido del auto-merge y con prefijos chore(deps)/chore(ci).

Bloqueo: el secret PROMOTE_TOKEN no existe en ningún repo. automerge-dev.yml y promote-dev-to-stg.yml lo necesitan: hasta que exista, el job enable falla con error explícito y los PR de esta unificación quedan abiertos sin auto-merge. Cuando exista, re-correr el job enable de cada PR.

Pendiente de la usuaria en Settings de cada repo (Claude no tiene permiso de admin): agregar como checks requeridos en dev "PR base must follow dev -> stg -> main" (solo terracore-back y terracore-front lo tienen hoy) y "PR title (Conventional Commits)" (ninguno lo tiene).

## terracore-page

Fuente: `.claude/CHECKPOINT.md` en `dev`.

Estado al 2026-09-23 13:30 UTC. Cambio en curso: PR de chore/unify-git-ci-flow.

Flujo git y CI unificado en los seis repos de producto (terracore-back, terracore-front, terracore-page, okroot-back, okroot-front, okroot-page). Regla completa en CLAUDE.md § Shared git flow, bloque idéntico en los seis entre los marcadores shared-git-flow:start/end. Archivos byte-idénticos en los seis: automerge-dev.yml, commit-lint.yml, pr-title.yml, validate-pr-base.yml, delete-merged-branches.yml, promote-dev-to-stg.yml y .commitlintrc.json (tipos y scopes cerrados, scope obligatorio, 72 caracteres; seo y a11y incluidos como scopes). Sin hooks locales: lefthook y commitlint.config.js salieron de terracore-page. Dependabot excluido del auto-merge y con prefijos chore(deps)/chore(ci).

Bloqueo: el secret PROMOTE_TOKEN no existe en ningún repo. automerge-dev.yml y promote-dev-to-stg.yml lo necesitan: hasta que exista, el job enable falla con error explícito y los PR de esta unificación quedan abiertos sin auto-merge. Cuando exista, re-correr el job enable de cada PR.

Pendiente de la usuaria en Settings de cada repo (Claude no tiene permiso de admin): agregar como checks requeridos en dev "PR base must follow dev -> stg -> main" (solo terracore-back y terracore-front lo tienen hoy) y "PR title (Conventional Commits)" (ninguno lo tiene).

## okroot-back

Fuente: `-` en `dev`.

Sin checkpoint en el repo.

## okroot-front

Fuente: `-` en `dev`.

Sin checkpoint en el repo.

## okroot-page

Fuente: `-` en `dev`.

Sin checkpoint en el repo.

## agents

Fuente: `-` en `main`.

Sin checkpoint en el repo.
