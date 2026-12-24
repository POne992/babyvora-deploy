# CLAUDE.md — babyvora-deploy

Docker Compose dev stack and the `bv` ops script for the Babyvora workspace. Sibling repos are referenced as `../babyvora-backend`, `../babyvora-admin`, `../babyvora-frontend`, `../babyvora-website`; their Dockerfiles (with `dev` / `prod` targets) live in those repos. Workspace-wide privacy rules are in the parent `CLAUDE.md`.

- `bv` is plain bash that must run on macOS's bash 3.2 (no associative arrays, `mapfile`, `${var,,}`). Every command is available as `./bv <command>`; the numbered menu (grouped Local / Local database / Staging / Mobile / Maintenance) holds only everyday ones, and rare ones (`shell`, `xcode`, `studio`, `build:prod`, `deploy`) are typed only. When you add a command, update `main`, `usage` and README together, and `menu` if it's an everyday one. Menu numbers are user-facing, so append rather than renumber when possible.
- Always call compose through the `compose()` helper: it passes `--env-file ../babyvora-backend/.env.dev`, which is the single source of DB credentials.
- Never print secrets. Don't run `docker compose config` without `--quiet` (it prints interpolated passwords); pass the MySQL password via the container's own env (`sh -c 'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" mysql ...'`), never on the host command line.
- `backups/` holds real user and baby data: gitignored, directory mode 700, files mode 600. Never read, commit or upload them.
- Production env files are off-limits for Claude; ask the user to handle them.
- Production deploy is intentionally unconfigured until a server/domain exists — see README "Deploy". Staging (Tailscale-only PoneDev server, test data) lives in `staging/` and `./bv staging:*`; see README "Staging". Docker on that server needs sudo, so remote commands go through `staging_run` (`ssh -t`); the server's `.env` is written by the user, never read or copied by Claude.
