# Write-up: Migrating the todo app to Chainguard Containers and Chainguard Libraries


## Results

Scanned with grype 0.122.1. Before column measured 09/12/2026.

| Metric | Before (original image) | After (Chainguard image) |
|---|---|---|
| Critical CVEs | 16 | 0 |
| High CVEs | 138 | 0 |
| Medium CVEs | 115 | 1 |
| Low CVEs | 17 | 2 |
| Negligible CVEs | 100 | 1 |
| Image size | 352MB | 150MB |
| Runs as | root (uid 0) | uid 65532 |
| Shell present | Yes | No |

## What changed and why

### Dependencies (app/requirements.txt)

- **Removed `requests` and `humanize`.** Grep shows neither is imported anywhere in the app. Unused packages still have to be fetched, scanned and patched, and they add attack surface for nothing.
- **gunicorn 21.2.0 → 23.0.0.** 21.2.0 is affected by CVE-2024-1135 (request smuggling), which 22.0.0 fixes. I chose 23.0.0 over 22.0.0 because 23.0.0 also fixes a later request-smuggling issue, CVE-2024-6827. Chainguard Libraries has both versions as `py3-none-any` wheels.
- **Flask 2.3.3 and Flask-SQLAlchemy 3.1.1 kept.** Chainguard Libraries has both as `py3-none-any` wheels, which install on Python 3.15.
- **Postgres driver: psycopg2-binary 2.9.9 → pg8000 1.31.5.** Chainguard Libraries has no Python 3.15 (`cp315`) wheel for `psycopg2-binary` in any version (wheels stop at cp314; 2.9.9 stops at cp312). psycopg2, psycopg-binary and psycopg[c] have no cp315 wheel either, and their source builds need `pg_config`. Pure-Python psycopg 3 installs, but it needs `libpq` at runtime, and the distroless `python:latest` image has none. pg8000 is pure Python and needs no `libpq`, so it runs on the unmodified distroless image, with no compiler, no root and no custom base. 1.31.5 is the newest version on the index. Its dependencies (scramp, asn1crypto, python-dateutil, six) are all `py3-none-any` wheels. The SQLAlchemy URL scheme changes to `postgresql+pg8000://` in the `app/app.py` default and in `.env.example`. docker-compose.yml still uses `postgresql://` until the Compose step, so the stack won't connect until then. The tradeoffs: pg8000 is less widely used than psycopg, and it is slower, which doesn't matter for this app.
- **Proof it resolves from Chainguard wheels.** In a throwaway build on `python:latest-dev` (Python 3.15.2), `pip wheel --only-binary=:all: --no-binary=markupsafe --index-url https://libraries.cgr.dev/python/simple/` downloaded all 16 other packages as prebuilt Chainguard wheels. Only SQLAlchemy 2.1.8 is platform-specific (`cp315-cp315-manylinux_2_28_x86_64`); the rest are pure Python. greenlet is not pulled in. An offline `pip install --no-index` from those wheels succeeded.
- **MarkupSafe 3.0.4 is built in our build stage from Chainguard's source distribution.** Chainguard Libraries has no cp315 wheel for it. The source comes from Chainguard's index, but the wheel is compiled by our builder, so **it won't count as Chainguard-built** in provenance checks. The `latest-dev` image has gcc, so it builds with its C speedups (`markupsafe-3.0.4-cp315-cp315-linux_x86_64.whl`; `markupsafe._speedups` loads and handles escaping) rather than falling back to pure Python. The runtime image will need only the built extension, not gcc.

My review:
- Checked: read `git diff app/requirements.txt`: requests and humanize removed, gunicorn 21.2.0 to 23.0.0, psycopg2-binary left pending a decision. Re-ran grep for requests and humanize across app/: no matches. 
- Kept: gunicorn 23.0.0 rather than 22.0.0. Claude Code said its CVE-2024-6827 reasoning came from memory, so I checked the Snyk advisory: only 23.0.0 and later fix it.
- Switched the Postgres driver to pg8000 (option A). The free Chainguard image only comes in Python 3.15, and no Postgres driver on Chainguard Libraries has a 3.15 wheel yet. 


### Container image (app/Dockerfile)

- **Two stages, `python:latest-dev` → `python:latest`:** pip, the shell and gcc stay in the build stage; the shipped image is distroless.
- **Venv created with `--without-pip`, filled with `pip --python /app/venv/bin/python`:** the builder's own pip installs into the venv, so pip never reaches the runtime image.
- **`--index-url https://libraries.cgr.dev/python/simple/` only, no extra index:** every package must come from Chainguard Libraries, or the build fails.
- **`--only-binary=:all: --no-binary=markupsafe`:** any package without a Chainguard wheel fails the build instead of being compiled quietly. MarkupSafe is the one named exception.
- **netrc mounted as a BuildKit secret for that one RUN (`uid/gid=65532`):** the credential never lands in a layer, ARG, ENV or image history, and the nonroot builder can read it.
- **`--no-cache-dir`:** no pip cache left in the build stage.
- **Venv copied to `/venv` with `/venv/bin` first on PATH:** the app's packages come before the system Python's.
- **ENTRYPOINT uses the absolute `/venv/bin/python -m gunicorn` (exec form):** the runtime has no shell, so `entrypoint.sh` is deleted. The absolute path doesn't depend on how PATH is looked up when the container starts.
- **gunicorn instead of `python app.py`:** the Flask dev server with `debug=True` on 0.0.0.0 exposed the Werkzeug debugger, which allows remote code execution.
- **`--workers 1 --threads 4`:** `db.create_all()` runs when `app.py` is imported, once per worker process. Several workers booting together would each run their own check-then-create against an empty database and could race, so one boot fails on a duplicate table. One worker runs it exactly once, and 4 threads still serve concurrent requests.
- **`--access-logfile -`:** access logs go to stdout, where `docker compose logs` picks them up.
- **Only `app.py`, `templates/` and `static/` copied, plus `app/.dockerignore` (`.env`, `__pycache__/`, `*.pyc`):** no Dockerfile, secrets or bytecode in the image. The copied files stay root-owned, so the app user can't modify its own code.
- **`PYTHONDONTWRITEBYTECODE=1`, `PYTHONUNBUFFERED=1`:** no `.pyc` writes into the read-only app directory, and logs appear immediately.
- **`USER 65532`:** states the nonroot user explicitly, rather than relying on the base image's default.
- **`EXPOSE 8000`:** documents the gunicorn port.
- **Removed `curl`, `vim`, `netcat-traditional`, `FLASK_ENV` and `FLASK_APP`:** the app needs none of them. The tools help an attacker after a break-in, `FLASK_ENV` is deprecated, and gunicorn doesn't read `FLASK_APP`.
- **`app.py` `__main__` debug only when `FLASK_DEBUG=1`:** running `python app.py` locally no longer turns on the debugger by default.

My review:
- Checked: read the full `git diff app/`: two stages, latest-dev to build and latest to run; pip only in the build stage, using the Chainguard index and the netrc secret mount; only app.py, templates/ and static/ copied into the runtime stage; entrypoint.sh deleted; .dockerignore added; app.py changed only in its __main__ block. grep finds no extra-index-url or pypi in the Dockerfile.
- Verified: todo:after is 150MB (352MB before) and runs as user 65532. `docker history --no-trunc` doesn't mention netrc, so the credential never reached the final image's history.
- Kept: the entrypoint uses the full path /venv/bin/python instead of relying on PATH; more explicit, same result.


### Local orchestration (docker-compose.yml)

- **Build secret `netrc` from `${HOME}/.netrc`:** `docker compose up --build` passes the credential to the Dockerfile's secret mount, so no token appears in compose, an ARG, ENV or the image.
- **Removed the `./app:/app` bind mount:** the container now runs exactly the image that was built and scanned, not host files laid over `/app`.
- **web published on `127.0.0.1:8000` only:** the app is reachable from this machine, not from the LAN.
- **Postgres port no longer published:** web reaches db on the Compose network; nothing outside it can reach a database with default credentials.
- **`DATABASE_URL` uses `postgresql+pg8000://` with `${POSTGRES_PASSWORD:-postgres}`:** this matches the new driver, and `up --build` works with no `.env`. A password with URL-special characters (`@`, `:`, `/`, `%`) would need percent-encoding in this URL.
- **db `POSTGRES_PASSWORD` from the same `${POSTGRES_PASSWORD:-postgres}`:** one variable sets both sides, so they can't drift apart.
- **db healthcheck `pg_isready -h 127.0.0.1` (exec form):** the official image's init-time server listens only on the Unix socket. A TCP check doesn't pass until the real server is up after `init.sql` has run.
- **web `depends_on: db: condition: service_healthy`:** `db.create_all()` runs at import, so web must not start before Postgres accepts connections.
- **web healthcheck with `/venv/bin/python` and `urllib`:** the distroless image has no curl or shell, so the check uses the Python that's already there to call `/healthz`.
- **`develop.watch` rebuild on `./app`:** replaces the bind-mount dev loop. `docker compose watch` (or `up --watch`) rebuilds the image when anything in `app/` changes, so development still runs the hardened image.
- **Removed `SECRET_KEY` and the `version` key:** `app.py` never reads `SECRET_KEY`, and Compose v2 ignores `version` and warns about it.
- **`.env.example` holds only `POSTGRES_PASSWORD`:** it's the only setting a developer needs to change.
- **New root `.gitignore`:** `.env`, `.netrc`, `.claude/settings.local.json`, `__pycache__/` and `*.pyc`, so local secrets and bytecode can't be committed by accident.

**Proof from a fresh volume** (`docker compose down -v`, then `docker compose up --build -d`):
- db reported healthy before web started. web reached `healthy` within about 4 s of polling.
- `GET /healthz` returned `{"status":"ok"}`.
- `POST /todos` returned `302` to `/`, and the new todo appeared once on `GET /`.
- `docker compose ps` showed both services `(healthy)`, web on `127.0.0.1:8000->8000/tcp`, and db with no published port (`5432/tcp`).
- The web log shows `Starting gunicorn 23.0.0`, `Using worker: gthread` and one booted worker. It also shows access-log lines for the healthcheck (`Python-urllib/3.15`) and the curl requests.
- **SQLAlchemy 2.1.8 with Flask-SQLAlchemy 3.1.1:** `create_all`, an insert and a query all ran without errors. That covers what this app uses; it isn't a full compatibility test.

## How I verified it

I ran all of these checks myself. The figures below are quoted exactly from their output.

- **Build:** `docker compose up --build` finished `(21/21)`. The runtime stage was based on `cgr.dev/chainguard/python:latest@sha256:132d5a4bcae283946e429b5f727acd8e13188c56d8cc0dc86a9c4e4c7be50797` and the build stage on `cgr.dev/chainguard/python:latest-dev@sha256:4ce2a816a359b0fd231a23361edaa15284143d2209bfc3e85ea4fca8a4dfc8d5`. Every Dockerfile step was `CACHED`, including the pip install, so this run didn't download from Chainguard Libraries again; the earlier builds in this write-up did. The image was named `partner-se-tech-exercise-web:latest`, config `sha256:54d3bda617d31f7b3834bd872f1c126ceea31e05e3d413b26291de91e2b234fa`. db reported `Healthy` and web `Started`.
- **Vulnerability scan (grype):** grype parsed the same image (`sha256:54d3bda617d31f7b3834bd872f1c126ceea31e05e3d413b26291de91e2b234fa`) and catalogued `48 packages`. It reported `4 vulnerability matches`: `0 critical, 0 high, 1 medium, 2 low, 1 negligible`. By status: `1 fixed, 3 not-fixed, 0 ignored`.
- **Image size:** `150MB`.
- **User:** `65532`.
- **No shell:** trying to run `sh` in the container failed with `exec: "sh": executable file not found in $PATH`.
- **Base image signature (cosign):** cosign verified the signature for `cgr.dev/chainguard/python:latest`. It reported that the cosign claims were validated, that the claims' existence in the transparency log was verified offline, and that the code-signing certificate was verified against trusted certificate authority certificates. The output doesn't show which digest was verified, so it doesn't by itself prove that the `@sha256:132d5a4b…` digest above is the one that was checked.
- **Teardown:** `docker compose down` removed both containers and the network.

## How to run it

**Prerequisites**
- Docker with Compose v2 and BuildKit (the default builder in Docker Engine 23.0 and later).
- **Your own Chainguard Libraries pull token for Python.** `docker compose up --build` fails without it, because every Python package comes from `libraries.cgr.dev`. Create one with `chainctl auth pull-token create --repository=python --name=<name> --ttl=720h`. Put it in `~/.netrc` in this three-line format, with the identity ID as the login and the token as the password:

  ```
  machine libraries.cgr.dev
  login <IDENTITY_ID>
  password <PULL_TOKEN>
  ```

  Then `chmod 600 ~/.netrc`. Compose reads that file only as a build secret; it is never copied into the repo or the image.

**Run**

```bash
cp .env.example .env    # optional; without it the password defaults to "postgres"
docker compose up --build
```

Open <http://localhost:8000>.

- `docker compose watch` rebuilds and restarts web when files in `app/` change.
- `docker compose down -v` resets the database. Do this if you change `POSTGRES_PASSWORD` after the volume exists, because Postgres keeps the password set at first init.


## AI usage

I used Claude (in claude.ai, and Claude Code with the chainguard-docs MCP server) to analyse the repo, research Chainguard's docs, plan the migration and make the changes I asked for. I reviewed and committed every change myself, and every number in this write-up comes from a tool I ran. The full account, with every prompt logged verbatim, is in [AI-USAGE.md](AI-USAGE.md).
