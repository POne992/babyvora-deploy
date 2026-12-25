# babyvora-deploy

Docker setup and the `bv` helper script for the Babyvora workspace. Expects the
other repos checked out next to it:

```
Babyvora/
├── babyvora-backend/    NestJS API        (Dockerfile: dev + prod targets)
├── babyvora-admin/      Angular admin     (Dockerfile: dev + prod targets, nginx)
├── babyvora-frontend/   Ionic mobile app  (Dockerfile: dev target only, browser preview)
├── babyvora-website/    Astro public site (Dockerfile: dev + prod targets, nginx)
└── babyvora-deploy/     this repo: compose.yml, bv, backups/
```

## Requirements

- Docker Desktop
- `babyvora-backend/.env.dev`: the stack reads DB credentials from it (see below)
- Node + Xcode (iOS) or Android Studio (Android) only for the native mobile commands

## Usage

```sh
./bv                  # interactive menu (shows "Local: n/5 running" at the top)
./bv up               # or run a command directly
./bv help             # full list of commands
./bv restart api      # rebuild + restart one service (DB is started if needed;
                      # the others keep running). `./bv api` still works.
./bv mysql            # MySQL prompt on the local dev DB
./bv clean            # free Docker disk space (unused images + build cache only)
```

The menu shows the everyday commands. Rare ones are typed only: `shell`, `xcode`, `studio`,
`build:prod`, `deploy`. `migrate` / `migration:generate` show up in the menu
(as `m` / `g`) once the backend has migration scripts.

Tip: `alias bv="$HOME/Documents/Projects/Babyvora/babyvora-deploy/bv"` so it works from any folder.

| Service    | URL                     | Notes                                                |
|------------|-------------------------|------------------------------------------------------|
| API        | http://localhost:3000   | Also on the LAN IP, so a phone can reach it          |
| Admin      | http://localhost:4200   | `ng serve` with hot reload                           |
| Mobile web | http://localhost:8100   | Browser preview of the Ionic app                     |
| Website    | http://localhost:4321   | `astro dev` with hot reload (public marketing site)  |
| MySQL      | 127.0.0.1:3307          | Loopback only; `DB_HOST_PORT=xxxx ./bv up` to change |

## How config works

`compose.yml` is run with `--env-file ../babyvora-backend/.env.dev`, so there is one
source of truth for dev credentials:

- MySQL is initialised with `MYSQL_ROOT_PASSWORD=$DATABASE_PASSWORD` and
  `MYSQL_DATABASE=$DATABASE_NAME` (so `DATABASE_USERNAME` must be `root` for dev).
- The API gets the whole `.env.dev`, with `DATABASE_HOST=db` / `DATABASE_PORT=3306`
  overridden to point at the container.

MySQL only reads these on the **first** start of an empty volume. To change the
password later, change it inside MySQL, or wipe the dev DB with
`docker compose -p babyvora down -v` (deletes all local data, so back up first).

## Moving existing local data into Docker

```sh
mysqldump -uroot -p babyvora > ~/babyvora-local.sql   # from your old local MySQL
./bv db
./bv restore ~/babyvora-local.sql
```

## Dependencies & hot reload

Source folders are bind-mounted, so edits reload live. `node_modules` live inside
the containers (Linux builds of native modules like `bcrypt`), so after changing a
`package.json`, run `./bv up` again: it rebuilds the image and refreshes them.

## Backups

`./bv backup` writes `backups/babyvora-<timestamp>.sql` plus
`backups/babyvora-<timestamp>.uploads.tar.gz` (the `uploads` volume: diaper photos,
which live on disk, not in the DB). Both are mode 600 and gitignored.
`./bv restore` restores the matching photo archive along with the dump when one exists.
They contain users' and babies' data: keep them local, never commit or share them.
`./bv migrate` always takes a backup first.

## Migrations

Not set up yet: the backend uses TypeORM `synchronize: true`. `./bv migrate` and
`./bv migration:generate` start working as soon as the backend has
`migration:run` / `migration:generate` npm scripts. Switch to migrations before
the first production deploy, because `synchronize` can drop columns on a real database.

## Staging (PoneDev server)

A home server reachable only over Tailscale, with test data only; it is not production.
`staging/` holds its `compose.yml`, `Caddyfile` and `.env.example`; on the server they
live in `/opt/ponedev/stacks/babyvora/`, next to `src/<repo>` (committed `HEAD` of each
repo, copied with `git archive`) and the hand-written `.env` (mode 600, never copied off
the server). Data is in `/opt/ponedev/data/babyvora/{mysql,uploads}`. Every container port
binds to `127.0.0.1`; `tailscale serve` adds HTTPS for the tailnet only:

- `https://ponedev.tail2ec1f8.ts.net/`: admin panel, API under `/api/` (Caddy)
- `https://ponedev.tail2ec1f8.ts.net:8443/`: marketing website

The mobile app targets it with `./bv mobile:staging` (or `npm run ios:staging` in
`babyvora-frontend`); the phone needs the Tailscale app connected. `./bv mobile:build`
builds for the local API. Both sync iOS and open Xcode. `./bv android:staging` and
`./bv android:build` do the same for Android and open Android Studio.

`./bv staging:open` opens the staging apps on this Mac (Tailscale must be connected):
the admin panel and website in the browser, straight from the server, plus the mobile
app at `http://localhost:8101`. The mobile app is served natively from your working copy
with live reload, but uses the staging API and data. Ctrl+C stops it. It doesn't need
Docker and can run next to `./bv up`.

Everyday staging commands, all over SSH with one sudo password prompt each:
`./bv staging:status` (containers + the same health check as a deploy),
`./bv staging:logs [api|db|admin|caddy|website]` (Ctrl+C to stop) and
`./bv staging:mysql` (MySQL prompt as the app user `babyvora`; edits apply at once,
so back up first).

`./bv deploy:staging [api admin website]` (default: all three) deploys **committed
`HEAD` only**: it shows the commit of each repo, warns about uncommitted changes, and
asks for confirmation. It then copies each repo with `git archive` + `rsync --delete`,
plus `staging/compose.yml` and `Caddyfile` from this repo's `HEAD` (so commit `staging/`
first). In one SSH session it takes a staging backup, rebuilds, runs `docker compose up -d`,
restarts Caddy, and checks the admin panel, `/api` and the website. sudo asks for the
server password once.

`./bv staging:backup` connects over SSH (sudo asks for the server password) and writes
`db-<timestamp>.sql.gz`, `uploads-<timestamp>.tar.gz` and `env-<timestamp>` to
`/opt/ponedev/backups/babyvora/` on the server (root-only, files mode 600). Backups stay
on the server. `./bv staging:restore [db-<timestamp>.sql.gz]` lists them, asks for
confirmation, restores the DB and matching photos, and restarts the API; it never
restores `.env`. Set `BV_STAGING_HOST` to override `ponedev@100.97.103.40`.
There is no nightly staging backup; `deploy:staging` always takes one first.

## Deploy

Production is not configured. `./bv build:prod` already builds the production images
(`babyvora-api:local`, `babyvora-admin:local`) so the Dockerfiles stay verified.
Before `./bv deploy` can be implemented, decide:

- **Where**: VPS over SSH, or a managed container host.
- **How images get there**: build on the server (`git pull && docker compose up --build`)
  or push to a registry (e.g. GHCR) and pull.
- **Domain + HTTPS**: required for production (a reverse proxy such as Caddy in
  front of `api` and `admin`, serving the API under `/api`).
- **Admin API URL**: done; the admin production build uses `environment.prod.ts`
  with the relative `/api/`, so it needs the API on the same origin under `/api/`.
- **Secrets**: production env lives on the server only, never in an image or repo.
