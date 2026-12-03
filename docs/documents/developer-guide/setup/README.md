# Setup and development

How to configure, start and develop the app locally.

> **Source**: `Makefile`, `compose.yaml`, `.githooks/pre-commit`, `.github/workflows/ci.yml`, `backend/docker-entrypoint.sh`, `backend/alembic.ini`
> **Last update**: 2026-12-03 · **Scope**: local stack, commands, checks, worktrees, migrations, dependencies · **Markers**: none

## Prerequisites

- Docker with Docker Compose
- [uv](https://docs.astral.sh/uv/): installs the Python version of `backend/.python-version` (3.14)
- Node 26 (`frontend/.nvmrc`), only for the browser tests on the host
- OpenSpec CLI: `npm install --global @fission-ai/openspec`
- [gh](https://cli.github.com/), signed in with `gh auth login`, for pull requests

## First setup

Run once per clone:

```bash
cp example.env .env   # optional: the defaults work without it
make hooks            # installs the pre-commit hook of .githooks/
cd backend && uv sync # the backend environment for lint, format and type checks on the host
```

On Windows, enable symlinks before cloning: `CLAUDE.md` and `.claude/skills` are symlinks.

```bash
git config --global core.symlinks true
```

## Start the stack

```bash
make up   # builds and starts Postgres, API and web app
```

- Web app: `http://<host-address>:3200` (on the development machine, `http://127.0.0.1:3200`)
- API: http://127.0.0.1:8200 (`/docs`, `/health`); the web app reaches it under `/api` ([ADR-0004](../../architecture/adr/0004-web-app-ships-as-its-own-image-and-reaches-the-api-under-api.md))
- Postgres: `127.0.0.1:5434`

The development UI port is published on all host interfaces. Use the host firewall and LAN network policy to control access from other devices.

Other stack commands:

```bash
make ps     # services and ports
make logs   # follow the logs
make down   # stop everything; the volumes are kept
```

### Create the first admin

Every API route needs a session, so a new database has no way in. Create the first admin once, with the stack up:

```bash
make create-admin   # asks for first name, last name, email and password
```

The command refuses an email already in use and a password outside 8 to 128 characters. The admin then signs in on the web app and adds players and invite links.

### Commands on the API host

The API image installs the `atletico-hub` command. It has three subcommands, and each asks for its input on the terminal. The password is read without echo.

| Subcommand | What it does | Fails when |
|---|---|---|
| `create-admin` | Creates a player with an admin account. Asks for first name, last name, email and password. | The email is in use, or the password is outside 8 to 128 characters. |
| `promote` | Gives the admin role to the account with an email, even when no admin is left. Cancels the open invite links of that player. | No account has the email. |
| `reset-password` | Sets a new password for the account with an email. Ends the sessions of the account and clears a login lockout. | No account has the email, or the password is outside 8 to 128 characters. |

On a failure the command prints `Error: <reason>`, changes nothing and exits with status 1.

`reset-password` is the only way to reset the password of an admin: the web app never makes an invite link for an admin account.

On the local stack, use the `make` targets, which run the command in the `api` container:

```bash
make create-admin
make promote          # asks for the email
make reset-password   # asks for the email and the new password
```

On a deployed host, run the command in the API container. The `-it` flags are needed for the prompts:

```bash
docker exec -it <api-container> atletico-hub promote
docker exec -it <api-container> atletico-hub reset-password
```

`atletico-hub --help` lists the subcommands.

### Notes

- Edits to `backend/src/atletico_hub/` reload the API without a rebuild. Edits to `frontend/` reload the web app.
- After a new backend dependency or a change to `backend/alembic.ini`, run `docker compose up -d --build api`: the image holds both.
- The `api` container applies the database migrations before it starts (`MIGRATE_DB=true` in `compose.yaml`). A failed migration stops the container: read it with `docker compose logs api`.
- To start from an empty database, run `docker compose down -v`: it also deletes the volumes.
- `example.env` lists the variables you can set.
- `AUTH_COOKIE_SECURE` sets the `Secure` flag of the session cookie. It defaults to `true`. `compose.yaml` sets it to `false`, because the local stack runs on plain HTTP and Safari drops `Secure` cookies there. Keep it `true` on any deploy behind HTTPS.
- `API_DOCS_ENABLED` turns on `/docs`, `/redoc` and `/openapi.json`. It defaults to `false`, so a deployed API shows no documentation page. `compose.yaml` sets it to `true`, because `make ui-gen-api` reads `/openapi.json` from the local stack. Keep it `false` on any deploy.
- When the web app does not reload on file changes, set `VITE_POLLING=1` in `.env`.

## Technology stack

- **Backend**: Python 3.14, FastAPI, Pydantic, uv; Postgres through SQLAlchemy 2 and psycopg 3, Alembic migrations ([ADR-0005](../../architecture/adr/0005-database-access-through-sqlalchemy-and-alembic.md)); pytest, ruff, ty ([ADR-0002](../../architecture/adr/0002-backend-on-python-fastapi-and-postgres.md))
- **Web app**: React, TypeScript, Vite, TanStack Router and Query, Tailwind CSS, `openapi-fetch`; Vitest, Playwright, ESLint, Prettier ([ADR-0003](../../architecture/adr/0003-web-app-is-a-react-spa-on-vite.md))
- **Tooling**: OpenSpec for specs, Docker Compose for the local stack, GitHub Actions for CI

## Commands and checks

| Scope | Command | Description |
|---|---|---|
| start stack | `make up` | Build and start Postgres, API and web app |
| backend tests | `make test` | pytest with coverage in a one-off `api` container; fails below 90% |
| backend lint | `make lint` | ruff check |
| backend lint fix | `make lint-fix` | ruff check with the safe fixes |
| backend format | `make autoformat` | ruff format |
| backend types | `make typecheck` | ty check |
| backend layers | `make lint-imports` | import-linter layer contracts ([ADR-0006](../../architecture/adr/0006-layered-feature-packages-in-the-api.md)) |
| first admin | `make create-admin` | Create the first admin account ([details](#create-the-first-admin)) |
| promote | `make promote` | Give the admin role to an account ([details](#commands-on-the-api-host)) |
| reset password | `make reset-password` | Set a new password for an account ([details](#commands-on-the-api-host)) |
| lock | `make lock` | Regenerate `backend/uv.lock` ([details](#backend-dependencies)) |
| specs | `make validate` | `openspec validate --all --strict` |
| web app checks | `make ui-checks` | Type check, lint, format check, unit tests and build |
| web app format | `make ui-format` | Rewrite the web app files with Prettier |
| browser tests | `make ui-e2e` | Playwright, on the host |
| API types | `make ui-gen-api` | Regenerate the web app's API types ([details](#web-app-development)) |

`lint`, `lint-fix`, `autoformat`, `typecheck` and `lint-imports` need only uv. The `ui-*` targets other than `ui-e2e` run in the `ui` container, so the stack must be up. `ui-e2e` needs no stack.

### Pre-commit hook

`make hooks` installs it once per clone. It runs the checks of the areas a commit touches:

- `openspec/`: `make validate`
- `backend/`: ruff lint with the safe fixes, ruff format, ty, import-linter
- `frontend/`: lint, format check, unit tests and build
- `backend/` or `frontend/`: `schema.d.ts` matches the API

The backend and web app checks need the stack up. The hook is a last-chance safety net: run the checks of the [Definition of Done](../../../../CONTRIBUTING.md#definition-of-done) before committing. Skip it once with `git commit --no-verify`.

### Running a subset of the backend tests

```bash
docker compose run --rm -e MIGRATE_DB=false api pytest tests/unit
docker compose run --rm -e MIGRATE_DB=false api pytest tests -k "health" -v
```

Test layout and rules: [CODE_GUIDELINES.md](../../../../CODE_GUIDELINES.md#tests).

Integration and system tests get the fixtures of `backend/tests/conftest.py`: `db_engine`, a database of their own per test run and worker (`<DB_DATABASE>_test_<run>_<worker>`), migrated once and dropped at the end, and `db_session`, a session whose changes are rolled back after each test. Two runs on the shared stack do not collide. A run killed before its end leaves its databases; with no test run in progress, this drops them and keeps the dev data:

```bash
docker compose exec -T db psql -U atletico -d atletico -Atc \
  "select format('DROP DATABASE %I WITH (FORCE);', datname) from pg_database where datname like 'atletico\_test\_%'" \
  | docker compose exec -T db psql -U atletico -d atletico
```

### CI

`.github/workflows/ci.yml` runs on every pull request and on pushes to `develop`, `release/**` and `v*` tags. A paths filter runs only the jobs of the areas a change touches:

| Job | Runs on changes to | Does |
|---|---|---|
| `openspec-validate` | `openspec/` | `openspec validate --all --strict` |
| `backend-checks` | `backend/` | ruff check, ruff format check, ty, import-linter |
| `backend-tests` | `backend/` | pytest with coverage, against a Postgres service |
| `ui-checks` | `frontend/` | type check, lint, format check, unit tests, build |
| `ui-e2e` | `frontend/` | Playwright on the production build, in the Playwright image of the locked version |
| `ui-api-types` | `backend/` or `frontend/` | `schema.d.ts` matches the API's OpenAPI document |
| `images` | `backend/` or `frontend/` | builds the API and web app images |
| `ci-ok` | always | fails when any job failed or was cancelled |

`ci-ok` is the only required check of the branch protection: a change to documents only runs no job, and `ci-ok` still passes.

## Worktrees

A Git worktree gives a second checkout of the repository, with two branches open at once. Create one from `develop` with `git worktree add ../atletico-hub-<topic> -b <type>/<topic> origin/develop`. After the merge, remove it with `git worktree remove ../atletico-hub-<topic>`, `git worktree prune` and `git branch -d <type>/<topic>` (use `-D` when the squash merge leaves the branch looking unmerged).

Each worktree needs its own `.env`: the file is ignored by Git, copy it from the main checkout. The stack is shared: `compose.yaml` fixes the project name (`atletico-hub`) and the published ports (3200, 8200, 5434), so the host runs one stack at a time.

- `make up` in a second worktree recreates the services on the sources of that worktree. The data stays.
- `make down` stops the stack from any worktree.
- Lint, format and type checks, and `make validate`, need only the worktree itself.

## Database migrations

Alembic owns the database schema ([ADR-0005](../../architecture/adr/0005-database-access-through-sqlalchemy-and-alembic.md)). Migrations live in `backend/src/atletico_hub/db/migrations/versions/`. Run the commands in the running `api` container, with the stack up:

```bash
docker compose exec api alembic revision --autogenerate -m "<what changes>"  # write a migration from the models
docker compose exec api alembic upgrade head                                 # apply every pending migration
docker compose exec api alembic downgrade -1                                 # undo the last migration
docker compose exec api alembic current                                      # show the applied revision
docker compose exec api alembic check                                        # fail when the models need a new migration
```

- Use `exec`, not `run`: a new `api` container applies every migration before its command (`MIGRATE_DB=true`), so `run` would undo a downgrade first.
- A downgrade lasts until the `api` container starts again, which applies the migrations again. To drop a migration, downgrade it, then delete its file before the next start: a container whose database holds a revision with no file fails to start.
- The dev database is shared by every branch and worktree. Before switching to a branch without one of your migrations, downgrade it: otherwise the `api` container of that branch fails to start with `Can't locate revision identified by '<rev>'`.
- A new models module is imported in `backend/src/atletico_hub/db/migrations/env.py`, so autogenerate sees its tables.
- Read every autogenerated migration before committing it: autogenerate misses some changes, such as renames. Alembic runs ruff on each new file, so it passes the backend checks as written.
- The sources are mounted, so a new migration file appears in the repository: commit it with the model change.
- `tests/integration/db/test_migrations.py` runs `alembic check` and fails when a model changed without a migration.

## Web app development

The web app calls the API on its own origin, under `/api` ([ADR-0004](../../architecture/adr/0004-web-app-ships-as-its-own-image-and-reaches-the-api-under-api.md)). In development the Vite server proxies `/api` to the `api` container.

- Routes are files in `frontend/src/routes/`. The Vite plugin regenerates `frontend/src/routeTree.gen.ts`: commit it.
- API calls go through `frontend/src/lib/api/client.ts`, typed by `frontend/src/lib/api/schema.d.ts`. After changing a route of the API, run `make ui-gen-api` and commit the result.
- After changing `frontend/package.json`, the `ui` container installs the dependencies again on its next start (`docker compose restart ui`).

The image builds with `docker build -t atletico-hub-web frontend`. `API_UPSTREAM` is the API's origin only: scheme, host and port, no path.

## Backend dependencies

`backend/pyproject.toml` declares the dependencies and the development tools. `backend/uv.lock` is the only lock, used by the host, the images and CI. After changing dependencies, run:

```bash
make lock
cd backend && uv sync
docker compose build api
```
