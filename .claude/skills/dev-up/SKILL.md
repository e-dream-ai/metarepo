---
name: dev-up
description: Start the backend, frontend and studio dev servers with local shared source, first fast-forwarding each repo (shared too) to origin only when it is sitting on stage/main and clean. Use for "start the servers", "restart the servers", "bring up dev", or after pulling work that touches several repos.
---

# Bring up backend + frontend + studio, with local shared

The backend points at **staging** infrastructure (AWS RDS, Upstash Redis), see
AGENTS.md. Nothing here runs a migration.

| Repo | Main line | Server |
| --- | --- | --- |
| `backend` | `stage` | :8080 |
| `shared` | `main` (it has no `stage`) | none, the apps read its `src` |
| `frontend` | `stage` | :5173 |
| `studio` | `stage` | :5174 |

## 1. Decide per repo whether to update

They are separate checkouts and are often on different branches.

```bash
for r in backend shared frontend studio; do
  d=/Users/spot/e-dream-ai/$r
  git -C "$d" fetch -q
  b=$(git -C "$d" rev-parse --abbrev-ref HEAD)
  dirty=$(git -C "$d" status --porcelain --untracked-files=no)
  behind=$(git -C "$d" rev-list --count 'HEAD..@{u}' 2>/dev/null)
  printf '%-9s %-32s behind %-4s %s\n' "$r" "$b" "${behind:-?}" "${dirty:+DIRTY}"
done
```

Then, for each:

| State | Action |
| --- | --- |
| on `stage` or `main`, clean | `git -C "$d" pull --ff-only` |
| on `stage` or `main`, dirty | **do not pull.** Report the modified files and carry on with what is there |
| on any other branch | **leave it alone.** Report the branch name, and say so if its PR is already merged (`gh pr list --head <branch> --state merged`): the checkout is then stale |
| `pull --ff-only` fails | the branch has diverged: report it, do not merge or rebase |

Only ever fast-forward. A merge, a rebase or a branch switch is a decision the
user makes, not something a startup routine does on their behalf.

## 2. Install

Run this in all four repos. It takes a few seconds when nothing changed:

```bash
for r in backend shared frontend studio; do
  (cd /Users/spot/e-dream-ai/$r && CI=true pnpm install --frozen-lockfile)
done
```

`shared` needs its own `node_modules` too. `CI=true` stops pnpm from prompting.
`Cannot find module 'bullmq'` (or similar) on startup means this was skipped.

## 3. Do not run migrations

`backend/.env` points at **shared staging**, which the Heroku deploy has
almost certainly already migrated. Never run `migration:run` as a reflex here.
See AGENTS.md for the full reasoning and the read-only `migration:show` check.

## 4. Check the local settings studio needs

```bash
grep '^STUDIO_URL=' /Users/spot/e-dream-ai/backend/.env                   # http://localhost:5174
sed -n 's/=.*//p' /Users/spot/e-dream-ai/studio/.env                      # names only
```

Without `STUDIO_URL` the backend refuses studio's requests (CORS). If
`studio/.env` is missing, copy `VITE_BACKEND_URL`, `VITE_SOCKET_URL`,
`VITE_BUGSNAG_API_KEY`, `VITE_GA_MEASUREMENT_ID` and `VITE_GTM_ID` from
`frontend/.env` and add `VITE_FRONTEND_URL=http://localhost:5173`. Without the
Bugsnag key studio is a blank page (`No Bugsnag API Key set` in the console),
although it still answers `200`. A change to `backend/.env` needs a backend
restart.

## 5. Start whatever is not already up

Check first, since restarting a healthy server costs the user their warm state:

```bash
lsof -nP -iTCP:8080 -iTCP:5173 -iTCP:5174 -sTCP:LISTEN
```

Start each missing one in the background, as its own task:

```bash
cd /Users/spot/e-dream-ai/backend  && pnpm run dev                 # tsx watch, :8080
cd /Users/spot/e-dream-ai/frontend && SHARED_LOCAL=1 pnpm run dev  # vite, :5173
cd /Users/spot/e-dream-ai/studio   && SHARED_LOCAL=1 pnpm run dev  # vite, :5174
```

`SHARED_LOCAL=1` makes Vite read `../shared/src`, so an edit in `shared` shows
in both apps at once, with no build, link or install step.

- **The app uses whatever branch `shared` is on**, not the build its lockfile
  pins. To see exactly what will be deployed, start the app without
  `SHARED_LOCAL=1`.
- **`../shared does not match this app`** on startup: the two repos have
  different versions of a peer package. One checkout is stale, or its install
  was skipped. Report it; do not change versions to get past it.
- Type checks and builds always use the installed `shared`, never the local one.

All three watch their sources, so running servers pick up a pull on their own.
After a change to a lockfile, `.env` or `vite.config.ts`, restart that server.

## 6. Confirm they are actually up

Wait on the log markers rather than guessing. Note the backend prints no
"listening"/"ready" string, so match `started on port`:

- **backend**: `Worker NNNN: Connected with postgres`, then
  `e-dream.ai api 0.0.1 started on port 8080`
- **frontend**, **studio**: `VITE vX.Y.Z  ready in NNN ms`

Then check that they respond, that studio may call the backend, and that the
apps really use the local `shared`:

```bash
for p in 8080/api/v1 5173 5174; do curl -so /dev/null -w "$p %{http_code}\n" http://localhost:$p; done
curl -si -H 'Origin: http://localhost:5174' http://localhost:8080/api/v1 | grep -i access-control-allow-origin
for p in 5173 5174; do curl -s http://localhost:$p/src/shared-config.ts | grep -o '/@fs/[^"]*/shared/src/' | head -1; done
```

Expect three `200`s, the studio origin, and a `/@fs/.../shared/src/` path from
each app.

## 7. Report

One line per repo: branch, whether it was updated (and to what) or why it was
skipped, and whether its server was started or was already running.
