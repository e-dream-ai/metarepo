# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

E-dream (infinidream.ai) is a generative AI platform for creating and managing animated dream content. It's a multi-repo architecture with specialized services.

## Architecture

```
Frontend (React, main app) ─┐
                            ├──→ Backend (Node/Express) ──→ Worker (BullMQ)
Studio (React, editors) ────┘          │                         │
  both install @infinidream/shared     ↓                         ↓
  (shared repo, build branches)    Video Service ←──────── GPU Container (RunPod)
                                   (RunPod/FFmpeg)           (ComfyUI/PyTorch)
                                       │
                                       ↓
                                   Storage (R2)
```

**Data flow:** User creates dream in studio (or uploads in the main app) → backend queues job → worker submits to RunPod → gpu-container-comfy runs ComfyUI workflow → result stored in R2 → video service processes (thumbnails/filmstrips) → frontend plays it

## Repositories

| Repo                    | Stack                             | Purpose                                                |
| ----------------------- | --------------------------------- | ------------------------------------------------------ |
| `backend`               | TypeScript/Express/TypeORM/BullMQ | Main API, auth (WorkOS), Socket.IO, job orchestration  |
| `frontend`              | React/Vite/TypeScript             | Main web app: feed, playlists, dreams, web player, remote control, profile, sign-in |
| `studio`                | React/Vite/TypeScript/Zustand     | Studio web app: projects page + flow/action/enhance/deforum editors, own host |
| `shared`                | TypeScript library                | `@infinidream/shared`: API hooks, auth, socket, providers, UI, styles, strings used by both web apps |
| `video`                 | Python/FFmpeg (RunPod container)  | Video processing: thumbnails, filmstrips, transcoding  |
| `worker`                | TypeScript/Express/BullMQ         | GPU job coordinator, RunPod submission, Bull Dashboard |
| `gpu-container-comfy`   | Python/Docker/ComfyUI             | Serverless GPU container on RunPod                     |
| `python-api`            | Python                            | infinidream (formerly edream_sdk) - Python client for backend API |
| `engines`               | Python                            | Batch processing scripts (wan-i2v, uprez, qwen)        |
| `electric-sheep-engine` | Python                            | Legacy Electric Sheep playlist sync                    |
| `landing-page`          | Next.js/React/Tailwind/Biome      | Static website (infinidream.ai)                        |
| `client`                | C++                               | Native macOS desktop app/screensaver                   |

## Keeping Local Clones Fresh

**Fetch before you trust what you read.** Every repo here is a symlink to a
sibling checkout that goes stale silently — nothing warns you that the file you
just opened is months behind what is deployed. Reading a stale clone does not
produce an obvious error; it produces a confident, wrong answer about how the
running system behaves.

This is not hypothetical. `gpu-container-uprez` was once found 60 commits and 11
months behind `origin/main`. The local copy had no progress-reporting code at
all, so the honest conclusion from reading it — "this container never reports
progress" — was exactly backwards. The deployed image reports progress in four
mapped phases.

The `gpu-container-*` repos are the worst offenders: they are deployed from GHCR
to RunPod, so what runs in production is whatever image was last pushed, which
has no connection to what your working tree says. `video` and
`electric-sheep-engine` are edited rarely enough that a checkout can sit
untouched for a year.

For the drift-survey script, use the `check-repo-drift` skill.

Compare against `@{u}` (the branch's own upstream), not `origin/main`. Several
repos sit on `stage` or a feature branch, where a behind-count against `main` is
meaningless noise. `AHEAD > 0` means unpushed local commits — look before you
pull.

When an answer depends on what is actually deployed, `git fetch` and read
`origin/main` directly (`git show origin/main:path/to/file`, `git grep -n pat
origin/main`) rather than the working tree. That inspects the remote state
without touching a checkout that may hold someone's in-progress work.

## Commands by Repository

### worker

```bash
npm run dev               # Watch mode with nodemon
npm run build             # Compile TypeScript
node dist/prompt.js prompt/deforum-fish.json  # Submit job via CLI
```

Bull Dashboard: http://localhost:3000/admin (user: admin)

### gpu-container-comfy

```bash
docker build -t comfy:dev-base --target base --platform linux/amd64 .
docker-compose up         # Local dev (ComfyUI: 8188, API: 8000)
python -m unittest discover  # Run tests
```

### client (macOS)

```bash
open client_generic/MacBuild/e-dream.xcodeproj
./client_generic/MacBuild/build.py
./client_generic/MacBuild/release.py
```

## Web apps: frontend, studio and shared

The old single `frontend` was split into three repos that work together:

- **`frontend`** is the main app (feed, playlists, dreams, web player, remote
  control, profile) and the **only place with sign-in pages**.
- **`studio`** is the projects page and the four editors (flow, action, enhance,
  deforum), on its own host at the root (`/`, `/:editorId`,
  `/:editorId/:projectUuid`). It has no sign-in: `StudioGuard` sends a
  logged-out visitor to the main app's `/signin?returnTo=<studio URL>`.
  Old `/studio/...` URLs on the main host redirect to the studio host.
- **`shared`** is `@infinidream/shared`, installed from its GitHub build
  branches: API hooks and query keys, auth, socket, `SharedProviders`, `useJobTracking`, UI components, styles, and the
  strings its own code reads. It never reads `import.meta.env`; each app passes
  its config through `configureShared()`.

The two apps never import each other; anything both need goes into `shared`.
Links between them are absolute: main → studio via `studioUrl(path)`
(`VITE_STUDIO_URL`), studio → main via `MainAppLink` (`VITE_FRONTEND_URL`).

Each repo's own `AGENTS.md` has its conventions (React Query 5, styled-components 6,
Zod 4, TS settings, test layout); read it before working there.

### Changing shared code

1. Change it in `shared` (PR to `main`; `shared` has no `stage` branch). Work on
   it with `SHARED_LOCAL=1 pnpm dev` in the app: Vite reads `../shared/src`, and
   edits show at once with no build or link step. Do not use `pnpm link`.
2. Every push to `shared` compiles the branch to a matching build branch
   (`main` → `build/main`, `feat/xyz` → `build/feat/xyz`). Before merging, test
   the app against the real build:
   `pnpm add "github:e-dream-ai/shared#build/feat/xyz"`. App CI rejects merging
   that, so switch back to `#build/main` once `shared` is merged.
3. Each app's lockfile pins one exact build commit. After a merge to `shared`,
   its `bump apps` workflow opens a PR into `stage` in both apps
   (`Update shared to <commit>`), which merges itself when the checks pass. If a
   change breaks an app, that PR stays open: fix it with a PR in the app that has
   both the update (`pnpm up @infinidream/shared`) and the app's changes.
   Production still needs a `stage` → `main` release in each app; merge it with a
   merge commit, not squash, or the next release has conflicts.

With `SHARED_LOCAL=1`, type checks and builds still use the installed `shared`,
and the dev server refuses to start if the peer versions differ. Upgrade peer
packages (React, React Query, ...) in `shared` first. Urgent production fixes use
`hotfix/*` branches; see the `shared` README.

A fix to shared code is not live until each app's lockfile has been updated
**and** the app deployed. The installed version (`x.y.z-build.g<commit>`) names
the `shared` commit; check the lockfile on the app's `stage` or `main` when
asking "is this fix deployed?". npm is only for outside users: a merge to
`shared` does not publish there, the `publish` workflow is run by hand.

### Toolchain

All three need Node 26 and pnpm 12. `devEngines.runtime` makes pnpm download and
use Node 26 for scripts; `npm`/`npx` fail with `EBADDEVENGINES` on other Node
versions, so use `pnpm exec <tool>`. CI on each repo runs lint, type-check,
prettier:check, test and build (plus a served smoke test for the apps).

## Local Development (backend + web apps)

The `.env` files in `backend/` and `frontend/` are pre-configured to point at **staging** services (AWS RDS Postgres at `edream-postgres-db-staging...`, Upstash Redis). No local Postgres/Redis is needed — both dev servers connect directly to staging. Make sure `backend`, `frontend` and `studio` are on the `stage` branch so code matches the data (`shared` only has `main`). `presign-service` is no longer needed.

### Migrations: pulling one does not mean running one

**Do not run `pnpm run migration:run` locally as a reflex after `git pull`.**

Because `backend/.env` points at the shared **staging** RDS (above), the database
you connect to is the same one Heroku deploys against. Backend deploys on push to
`stage` (and `main` for alpha), and every deploy applies pending migrations in the
Heroku release phase (`release:` in `backend/Procfile`, `npm run migration:release`)
before the new version goes live; a failed migration aborts the deploy. So by the
time a migration file reaches your working tree, that migration has almost always
already been applied to staging. Pulling the file gives you the *source* for a
schema change the DB already has. Production no longer needs a manual
`migration:run` before pushing to `main` either.

Running it anyway is not a no-op you can shrug off: it is a write against shared
staging that every other developer and the deployed stage frontend are also using.

The dev server will not do it for you either: the app never runs migrations on
boot (`migrationsRun: false` in `app-data-source.ts`; the old
`TYPEORM_MIGRATIONS_RUN` variable is gone) and `TYPEORM_SYNCHRONIZE=false`.

Check instead of assuming (read-only, ~30s, connects to staging):

```bash
cd backend && pnpm run migration:show   # [X] = applied, [ ] = pending
```

Only run `migration:run` when that shows a genuinely pending `[ ]` — normally just
after *you* generated a migration that has not been deployed yet.

**Corollary for schema questions:** an entity may carry indexes TypeORM refuses to
manage, e.g. `@Index("IDX_USER_EMAIL_LOWER", { synchronize: false })` on
`User.entity.ts` — a functional index on `lower(email)` that TypeORM cannot express.
It exists *only* because a migration created it, and it is invisible to schema-sync
tooling. Read `src/migrations/` for the real schema, not just the entities.

### Start the servers

```bash
cd backend  && pnpm run dev   # tsx watch, serves on :8080
cd frontend && pnpm run dev   # vite, serves on :5173
cd studio   && pnpm run dev   # vite, serves on :5174 (only needed for editor work)
```

To bring up all three with local `shared`, and fast-forward whichever repo is on
`stage`/`main` (leaving feature branches alone), use the `dev-up` skill.

Frontend `.env` sets `VITE_BACKEND_URL=http://localhost:8080/api`, so the local frontend talks to the local backend.

For studio locally:

- `studio/.env` needs `VITE_BACKEND_URL`, `VITE_SOCKET_URL`, `VITE_BUGSNAG_API_KEY`
  (without it the page is blank) and `VITE_FRONTEND_URL` (dev falls back to
  `http://localhost:5173`). Studio's README says
  `cp .env.example .env`, but no `.env.example` is committed; copy the values from
  `frontend/.env`.
- The backend only accepts origins it knows (`ORIGINS = [FRONTEND_URL, STUDIO_URL]`),
  so `backend/.env` needs `STUDIO_URL=http://localhost:5174`.
- Sign in on :5173; the main app sends you back to studio. A frontend build
  needs `VITE_STUDIO_URL` (dev falls back to `http://localhost:5174`); a studio
  build needs `VITE_FRONTEND_URL`.

### Healthy startup signals (grep these in logs)

- **backend** — `Worker NNNN: Connected with postgres` then `e-dream.ai api 0.0.1 started on port 8080`. Note: no "listening"/"ready" string — match on `started on port`.
- **frontend** — `VITE vX.Y.Z  ready in NNN ms` and `Local:   http://localhost:5173/`.
- **studio** — same Vite banner with `Local:   http://localhost:5174/`.
- **Sanity check:** `curl -o /dev/null -w '%{http_code}\n' http://localhost:8080/api/v1` → `200`, same for `http://localhost:5173` (and `:5174`).

### Repo layout gotcha

Inside `metarepo/`, each repo is a symlink to a sibling directory (e.g. `metarepo/backend → ../backend`). `node_modules` and any `pnpm install` run against the real path (`/Users/spot/e-dream-ai/backend/`), not the metarepo path. Error stack traces will show the real path — that's expected, not a misconfiguration.

### Common failure: `Cannot find module 'bullmq'` (or similar) on backend start

Means backend deps are stale / out of sync with the lockfile. Fix:

```bash
cd backend && pnpm install        # if prompted to wipe node_modules, accept
```

(pnpm sometimes asks to reinstall node_modules from scratch when the store/lockfile version drifted; safe to accept since contents come from the registry.)

## Real-time Progress & Preview

During rendering, progress streams via Socket.IO `/remote-control` namespace:

```
job:progress event → { status, progress (0-100), countdown_ms, preview_frame (base64 JPEG) }
```

| Component             | Location                                                            |
| --------------------- | ------------------------------------------------------------------- |
| Worker captures frame | `worker/src/services/status-handler.service.ts:storePreviewFrame()` |
| Redis storage         | `job:preview:{dreamUUID}` (3hr TTL)                                 |
| Backend endpoint      | `GET /v1/dream/{uuid}/preview`                                      |
| Frontend hook         | `frontend/src/api/dream/mutation/useGetDreamPreview.ts`             |
| Progress broadcaster  | `backend/src/services/job-progress.service.ts`                      |

Preview works for Deforum, Wan, Qwen, Enhance. Not yet implemented for AnimateDiff.

## Deployment

| Service             | Platform   | Trigger                       |
| ------------------- | ---------- | ----------------------------- |
| backend             | Heroku     | Push to `stage`/`main`        |
| frontend            | Cloudflare | Push to `stage`/`main`        |
| studio              | Cloudflare | Push to `stage`/`main` (own Pages projects) |
| shared              | GitHub build branches | Push updates `build/<branch>`; apps must update their lockfile to pick it up |
| video               | RunPod     | Docker Hub via GitHub Actions |
| worker              | Heroku     | Push to `stage`/`main`        |
| landing-page        | Cloudflare | Static export                 |
| gpu-container-comfy | RunPod     | Docker Hub via GitHub Actions |

## Shared SDK (infinidream)

The `infinidream` package (python-api repo, renamed from `edream_sdk`) is used by video, engines, and electric-sheep-engine for backend API communication. For install, algorithms, and the test script, use the `edream-sdk` skill.

## Web app gotchas

Anti-rationalization tables for store/upload/hook work live in `.claude/rules/frontend-gotchas.md` (auto-loaded for `frontend/**`, `studio/**` and `shared/**`; read it when working via the real paths `../frontend`, `../studio`, `../shared`). The editor stores (keyframes, transitions, uploads) it mostly talks about now live in `studio/src/stores`.

## Package Managers

- **Node repos:** Use `pnpm` (not npm/yarn); the web apps and `shared` need pnpm 12 / Node 26 (see above)
- **Python repos:** Use `pip` with virtualenv/pyenv

## Design Documents

- `doc/2026-01-30-visual-creator-workflows-design.md` - Creator workflows, preview system, batch processing

## GPU Container CD Pipeline

Images build to GHCR on push to `main`; the RunPod endpoint must then be pointed at the new image. Use the `gpu-container-deploy` skill for the steps.
