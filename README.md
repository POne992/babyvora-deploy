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
- Node + Xcode only for the native mobile commands

## Usage

```sh
./bv              # interactive menu
./bv up           # or run a command directly
./bv help         # list of commands
./bv api          # rebuild + restart only the backend (DB is started if needed;
                  # admin, mobile web and website keep running)
```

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

## Deploy

Not configured. `./bv build:prod` already builds the production images
(`babyvora-api:local`, `babyvora-admin:local`) so the Dockerfiles stay verified.
Before `./bv deploy` can be implemented, decide:

- **Where**: VPS over SSH, or a managed container host.
- **How images get there**: build on the server (`git pull && docker compose up --build`)
  or push to a registry (e.g. GHCR) and pull.
- **Domain + HTTPS**: required for production (a reverse proxy such as Caddy in
  front of `api` and `admin`, serving the API under `/api`).
- **Admin API URL**: `babyvora-admin/src/environments/environment.ts` hardcodes a
  LAN IP; the production build needs the real API URL (or a relative `/api/`).
- **Secrets**: production env lives on the server only, never in an image or repo.
