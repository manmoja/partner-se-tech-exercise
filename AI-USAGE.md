# AI usage

## Tools

- **Claude in claude.ai:** analysed the repo, researched Chainguard's docs, and drafted the migration plan, CLAUDE.md and the prompts I give Claude Code.
- **Claude Code with the chainguard-docs MCP server:** makes the changes, one step per prompt, and checks Chainguard facts (image names, tags, index URLs, flags) against Chainguard's docs.
- **Run by me, not by AI:** grype, chainctl and cosign.

## How I separate AI work from my judgment

- Claude Code never commits or pushes.
- I review each diff and commit it myself, with an `Assisted-by: Claude Code` trailer.
- Every prompt I give Claude Code is logged verbatim below.
- Every number (scan results, sizes, counts) comes from a tool I ran.

## Log

### Step 0: Plan-mode review of required changes

**Prompt:**

```text
/plan Read README.md, everything under app/, docker-compose.yml, db/init.sql and .env.example. Using the chainguard-docs MCP server for any Chainguard facts, list every change needed to meet the README's requirements and interviewer notes. For each: file and line, the problem, why it matters, the fix, and a priority of must, should or later. Then propose an order of work in small steps. Don't edit anything.
```

**Files changed:** none in the repo. The plan was written to Claude Code's plan file outside the repo (`~/.claude/plans/`).

**Commands run (all read-only):**

- `git ls-files && ls -la`
- `cat -n` on app/Dockerfile, app/entrypoint.sh, app/requirements.txt, app/app.py, docker-compose.yml, db/init.sql, .env.example, app/templates/*.html, .mcp.json, .claude/settings.json; `wc -l app/static/style.css`; `ls AI-USAGE.md WRITEUP.md` (neither existed)
- `grep -rnE "requests|humanize|gunicorn|SECRET_KEY|psycopg" app/` (only hits were in requirements.txt: `requests` and `humanize` are never imported)
- `docker --version`, `docker compose version`
- chainguard-docs MCP: 8 `search_docs` queries (Libraries index and netrc, multi-stage Python builds, BuildKit secret mounts, Postgres image, upstream fallback, psycopg2/libpq) and 2 `find_image_equivalent` lookups (`python:3.11-slim`, `postgres:15`; neither has a dfc mapping)

**Decisions I made when asked:** WRITEUP audience is the technical interview panel. Migrating Postgres to Chainguard is later/optional. The dev loop stays as rebuilding with `docker compose up --build`, with no hot-reload override. I rejected the plan's hand-off to implementation ("i will do it myself").

**My review:**

### Step 1: Create WRITEUP.md and AI-USAGE.md

**Prompt:**

```text
Create two files at the repo root.

WRITEUP.md, with these sections: Summary; Results (a before/after table of CVEs by severity, image size, user, and whether a shell is present); What changed and why; Risks reduced; Tradeoffs; How I verified it; Next steps in a real customer engagement; How to run it; AI usage (two or three sentences linking to AI-USAGE.md). Fill only the Before column, from what I measured with grype 0.122.1 on 09/12/2026: 

16 Critical
    138 High
     17 Low
    115 Medium
    100 Negligible

, image size 352MB, runs as root (uid 0), shell present. Leave the other sections as one-line TODOs.

AI-USAGE.md, with three sections. Tools: Claude in claude.ai analysed the repo, researched Chainguard's docs, and drafted the migration plan, CLAUDE.md and the prompts I give you; Claude Code with the chainguard-docs MCP server makes the changes; I run grype, chainctl and cosign myself. How I separate AI work from my judgment: you never commit; I review each diff and commit it with an "Assisted-by: Claude Code" trailer; every prompt is logged verbatim; every number comes from a tool I ran. Log: add entries for the plan-mode review I asked for and for this prompt, following CLAUDE.md.
```

**Files changed:** WRITEUP.md (new), AI-USAGE.md (new).

**Commands run:** none. No chainguard-docs MCP queries were needed, because this step states no Chainguard facts.

**My review:**

### Step 2: Dependencies (stopped at item 4, driver decision pending)

**Prompt:**

```text
Step: dependencies. Update app/requirements.txt so every package resolves from Chainguard Libraries for Python 3.15, with no other index.
1. Confirm with grep that requests and humanize are unused, then remove them.
2. Move gunicorn to a release of 22.0.0 or later, which fixes CVE-2024-1135.
3. For each remaining pin, check what Chainguard has built for cp315 on linux x86_64, using curl -sSLn against https://libraries.cgr.dev/python/simple/<package>/ or a throwaway docker build that runs pip download with --secret id=netrc,src=$HOME/.netrc. Keep a pin Chainguard has; otherwise move to the nearest version it has.
4. If psycopg2-binary or any transitive dependency has no Python 3.15 wheel at all, stop and give me the options with their tradeoffs. Don't choose one.
Show me what you checked and the final file, then update "What changed and why" in WRITEUP.md.
```

**Files changed:** app/requirements.txt (removed `requests` and `humanize`; gunicorn 21.2.0 → 23.0.0; `psycopg2-binary==2.9.9` left unchanged pending a decision), WRITEUP.md ("What changed and why").

**Commands run:**

- `grep -rnwE "requests|humanize"` over *.py, *.html, *.sh and Dockerfile (no matches), and `grep` for the import lines in app/app.py
- `curl -sSLn https://libraries.cgr.dev/python/simple/<pkg>/` (credentials from ~/.netrc via `-n`; only filenames printed) for: flask, flask-sqlalchemy, gunicorn, psycopg2-binary, werkzeug, jinja2, markupsafe, itsdangerous, click, blinker, sqlalchemy, greenlet, typing-extensions, packaging, psycopg, psycopg-binary, psycopg-c, psycopg2, pg8000, scramp, asn1crypto, python-dateutil, six
- Throwaway `docker build --no-cache --progress=plain --secret id=netrc,src=$HOME/.netrc .` from a scratch Dockerfile outside the repo, based on `cgr.dev/chainguard/python:latest-dev` (it reported Python 3.15.2). It runs `pip download --index-url https://libraries.cgr.dev/python/simple/` for the base pins plus each driver candidate, with wheels only and then with source distributions allowed. The netrc is mounted at /home/nonroot/.netrc with uid/gid 65532.
- `docker run --rm --entrypoint /usr/bin/python cgr.dev/chainguard/python:latest -c "..."` to look for libpq in the runtime image (none found)

**Key findings:** no cp315 wheel for psycopg2-binary, psycopg2, psycopg-binary, psycopg-c or MarkupSafe. psycopg2 and psycopg[c] source builds fail without `pg_config`. The runtime image has no libpq. SQLAlchemy 2.1.8 has a cp315 wheel. pg8000 and its dependencies are all pure-Python wheels.

**Note:** gunicorn 23.0.0 rather than 22.0.0 was Claude's choice. The reason it gave, that 23.0.0 also fixes CVE-2024-6827, came from model memory and was not checked with a tool.

#### Step 2, continued: driver decision (option A, pg8000)

**Prompt:**

```text
I'm choosing option A, pg8000. Replace psycopg2-binary with pg8000 at the newest version Chainguard has for Python 3.15, and change the database URL scheme to postgresql+pg8000:// in the default in app/app.py and in .env.example. Leave docker-compose.yml for the Compose step. Re-run the throwaway build using pip wheel with --only-binary=:all: --no-binary=markupsafe, to prove everything else resolves as Chainguard wheels and to show whether MarkupSafe builds with its C speedups or falls back to pure Python. Record in WRITEUP.md that MarkupSafe is built in our build stage from Chainguard's source and won't count as Chainguard-built, and that the SQLAlchemy 2.1.8 and Flask-SQLAlchemy 3.1.1 pairing still has to be proven when the app runs. Remove the leftover untagged image, and update this step's log entry.
```

**Files changed:** app/requirements.txt (`psycopg2-binary==2.9.9` → `pg8000==1.31.5`), app/app.py (default `DATABASE_URL` scheme → `postgresql+pg8000://`), .env.example (same scheme change), WRITEUP.md ("What changed and why": driver, wheel proof, MarkupSafe provenance, SQLAlchemy pairing still to be proven). docker-compose.yml was not touched.

**Commands run:**

- Throwaway `docker build --no-cache --progress=plain --secret id=netrc,src=$HOME/.netrc -t probe-tmp:delete-me .` from a scratch Dockerfile outside the repo, on `cgr.dev/chainguard/python:latest-dev`, with a copy of app/requirements.txt. Inside it:
  - `pip wheel --no-cache-dir --only-binary=:all: --no-binary=markupsafe --index-url https://libraries.cgr.dev/python/simple/ -r requirements.txt -w w`, with the netrc mounted at /home/nonroot/.netrc, uid/gid 65532, and URLs filtered from the output
  - `python -m venv v && v/bin/pip install --no-index --find-links w -r requirements.txt`, then a check for `markupsafe._speedups` and `pip list --format=freeze`
- `docker run --rm --entrypoint /home/nonroot/v/bin/python probe-tmp:delete-me -c "..."` to confirm that `markupsafe._escape_inner` comes from the compiled `_speedups` module
- `docker image rm probe-tmp:delete-me sha256:ba12c600…` to remove this step's probe image and the leftover untagged image from the first probe. A follow-up `docker image ls --filter dangling=true` showed none left.

**Key findings:** pip saved 16 prebuilt wheels from the Chainguard index: Flask 2.3.3, Flask-SQLAlchemy 3.1.1, pg8000 1.31.5, gunicorn 23.0.0, blinker 1.9.0, click 8.5.1, itsdangerous 2.2.0, Jinja2 3.1.6, python-dateutil 2.9.0.post0, scramp 1.4.8, asn1crypto 1.5.1, six 1.17.0, SQLAlchemy 2.1.8 (cp315 manylinux_2_28_x86_64), typing_extensions 4.16.0, Werkzeug 3.1.9 and packaging 26.3. MarkupSafe 3.0.4 was built from source (`/usr/local/bin/gcc` is present in latest-dev) as `markupsafe-3.0.4-cp315-cp315-linux_x86_64.whl`, with its C speedups active. The offline install succeeded.

**Note:** for the WRITEUP sentence about the SQLAlchemy pairing, Claude first wrote Flask-SQLAlchemy's exact `sqlalchemy` version requirement from memory, then replaced it with "its declared requirements" because no tool had shown the number.

**My review:**

### Step 3: Two-stage Dockerfile

**Prompt:**

```text
Step: Dockerfile. Rewrite app/Dockerfile as a two-stage build.
Build stage, cgr.dev/chainguard/python:latest-dev: create a venv at /app/venv with --without-pip; install requirements with pip --python /app/venv/bin/python, --no-cache-dir, --only-binary=:all: and --no-binary=markupsafe (MarkupSafe has no Python 3.15 wheel yet), from --index-url https://libraries.cgr.dev/python/simple/ only, with the credential mounted for that one RUN as --mount=type=secret,id=netrc,target=/home/nonroot/.netrc,uid=65532,gid=65532.
Runtime stage, cgr.dev/chainguard/python:latest: copy the venv to /venv and put /venv/bin first on PATH; copy only app.py, templates/ and static/; set PYTHONDONTWRITEBYTECODE=1 and PYTHONUNBUFFERED=1; USER 65532; EXPOSE 8000; an exec-form ENTRYPOINT that runs python -m gunicorn on 0.0.0.0:8000 with 1 worker, 4 threads and the access log on stdout.
No curl, vim, netcat or FLASK_ENV. Delete app/entrypoint.sh, add app/.dockerignore listing .env, __pycache__/ and *.pyc, and in app.py change only the __main__ block so debug is on only when FLASK_DEBUG=1.
Build with: docker build --pull --secret id=netrc,src=$HOME/.netrc -t todo:after app/
Then show me the image size and the configured user, and add one line per decision to WRITEUP.md, including why one worker avoids the db.create_all() race.
```

**Files changed:** app/Dockerfile (rewritten as two stages), app/.dockerignore (new), app/app.py (`__main__` block only: `debug=os.getenv('FLASK_DEBUG') == '1'`), app/entrypoint.sh (deleted), WRITEUP.md (new "Container image (app/Dockerfile)" subsection under "What changed and why").

**Commands run:**

- `cat app/entrypoint.sh && rm app/entrypoint.sh && git status --short`
- `docker build --pull --secret id=netrc,src=$HOME/.netrc -t todo:after app/` (output filtered to drop URLs). It succeeded: 16 Chainguard wheels downloaded, and MarkupSafe 3.0.4 built from source as a cp315 wheel.
- `docker image ls todo:after --format ...` reported 150MB. In the same listing, `todo:before` is 352MB.
- `docker image inspect todo:after -f '{{.Config.User}} ...'` reported user `65532`, the exec-form entrypoint as written, and workdir `/app`
- `docker run --rm --entrypoint /venv/bin/python todo:after -c "import flask, flask_sqlalchemy, sqlalchemy, pg8000, gunicorn, markupsafe._speedups; ..."` printed `imports ok 2.1.8`. This checks imports only; it doesn't prove the app runs.
- No chainguard-docs MCP queries this step. The image names, `latest`/`latest-dev`, nonroot uid 65532, the secret-mount form and the `--without-pip` + `pip --python` pattern were checked with the MCP in Steps 0 and 2.

**Note:** the prompt said "python -m gunicorn". Claude used the absolute `/venv/bin/python`, so the entrypoint doesn't depend on how PATH is resolved when the container starts.

**My review:**

### Step 4: Compose

**Prompt:**

```text
Step: Compose. Update docker-compose.yml:
- Remove the version key, the ./app:/app bind mount, SECRET_KEY, and the published Postgres port.
- web: pass the credential as a build secret named netrc, from a top-level secret with file: ${HOME}/.netrc; publish 127.0.0.1:8000:8000; build DATABASE_URL with the postgresql+pg8000:// scheme from ${POSTGRES_PASSWORD:-postgres}; depends_on db with condition: service_healthy; a healthcheck that calls /healthz with python and urllib, because the image has no curl; a develop.watch rebuild on ./app.
- db: keep postgres:15; take POSTGRES_PASSWORD from ${POSTGRES_PASSWORD:-postgres}; add an exec-form healthcheck running pg_isready -h 127.0.0.1, so the init-time server doesn't count as ready.
Make .env.example hold only POSTGRES_PASSWORD, and add a root .gitignore listing .env, .netrc, .claude/settings.local.json, __pycache__/ and *.pyc.
Then prove it from a fresh volume: docker compose down -v, docker compose up --build -d, wait until web is healthy, curl /healthz, add one todo with curl, show docker compose ps and the last web log lines, then docker compose down. Update WRITEUP.md, including How to run it: a reviewer needs their own Chainguard pull token in ~/.netrc, in the same three-line format, before docker compose up --build will work.
```

**Files changed:** docker-compose.yml (rewritten), .env.example (now only `POSTGRES_PASSWORD=change-me`), .gitignore (new), WRITEUP.md (new "Local orchestration" subsection with the proof results, and a re-added "How to run it" section).

**Commands run:**

- chainguard-docs MCP: 2 `search_docs` queries to confirm the `~/.netrc` format (`machine libraries.cgr.dev` / `login <IDENTITY_ID>` / `password <PULL_TOKEN>`) and the `chainctl auth pull-token create --repository=python` command
- `cat -n docker-compose.yml .env.example`, `git status --short`, and `docker compose ps -a` (the old stack's db was running and web had exited)
- `docker compose config --quiet` (valid)
- `docker compose down -v`, which removed the old containers, the network and the `partner-se-tech-exercise_postgres_data` volume
- `docker compose up --build -d` (output filtered to drop URLs): db became healthy, then web started
- A loop polling `docker inspect -f '{{.State.Health.Status}}'` on the web container: `healthy` after about 4 s
- `curl -sS http://127.0.0.1:8000/healthz` returned `{"status":"ok"}`
- `curl -X POST -d 'title=Compose proof' -d 'description=added by curl' http://127.0.0.1:8000/todos` returned `302` to `/`. `curl / | grep -c 'Compose proof'` returned `1`.
- `docker compose ps`: both services `(healthy)`; web on `127.0.0.1:8000->8000/tcp`; db shows `5432/tcp` with no host port
- `docker compose logs --tail 20 web`: gunicorn 23.0.0 with the gthread worker, one worker booted, and access-log lines
- `docker compose down`, leaving 0 containers. The volume was kept.

**Note:** healthcheck intervals, timeouts and retries were Claude's choices; they're configuration, not measurements. Claude ran the proof only after you approved the plan.

**My review:**

### Step 5: Results

**Prompt:**

````text
Step: results. Below is output from commands I ran myself. Fill the After column of the Results table and the "How I verified it" section of WRITEUP.md from this output only, quoting numbers exactly. If anything here contradicts a claim already in WRITEUP.md, tell me instead of changing the claim.



[+] Building 3.1s (21/21) FINISHED                                                                                                                                 
 => [internal] load local bake definitions                                                                                                                    0.0s
 => => reading from stdin 640B                                                                                                                                0.0s
 => [internal] load build definition from Dockerfile                                                                                                          0.0s
 => => transferring dockerfile: 1.34kB                                                                                                                        0.0s
 => resolve image config for docker-image://docker.io/docker/dockerfile:1                                                                                     0.6s
 => CACHED docker-image://docker.io/docker/dockerfile:1@sha256:572cebbc2b15e6f84c077742952674889cb63cd5e9b80abdffcbe587b6f19183                               0.1s
 => => resolve docker.io/docker/dockerfile:1@sha256:572cebbc2b15e6f84c077742952674889cb63cd5e9b80abdffcbe587b6f19183                                          0.1s
 => [internal] load metadata for cgr.dev/chainguard/python:latest                                                                                             0.7s
 => [internal] load metadata for cgr.dev/chainguard/python:latest-dev                                                                                         0.7s
 => [internal] load .dockerignore                                                                                                                             0.0s
 => => transferring context: 64B                                                                                                                              0.0s
 => [internal] load build context                                                                                                                             0.0s
 => => transferring context: 233B                                                                                                                             0.0s
 => [stage-1 1/6] FROM cgr.dev/chainguard/python:latest@sha256:132d5a4bcae283946e429b5f727acd8e13188c56d8cc0dc86a9c4e4c7be50797                               0.1s
 => => resolve cgr.dev/chainguard/python:latest@sha256:132d5a4bcae283946e429b5f727acd8e13188c56d8cc0dc86a9c4e4c7be50797                                       0.1s
 => [build 1/5] FROM cgr.dev/chainguard/python:latest-dev@sha256:4ce2a816a359b0fd231a23361edaa15284143d2209bfc3e85ea4fca8a4dfc8d5                             0.1s
 => => resolve cgr.dev/chainguard/python:latest-dev@sha256:4ce2a816a359b0fd231a23361edaa15284143d2209bfc3e85ea4fca8a4dfc8d5                                   0.1s
 => CACHED [stage-1 2/6] WORKDIR /app                                                                                                                         0.0s
 => CACHED [build 2/5] WORKDIR /app                                                                                                                           0.0s
 => CACHED [build 3/5] RUN python -m venv --without-pip /app/venv                                                                                             0.0s
 => CACHED [build 4/5] COPY requirements.txt .                                                                                                                0.0s
 => CACHED [build 5/5] RUN --mount=type=secret,id=netrc,target=/home/nonroot/.netrc,uid=65532,gid=65532     pip --python /app/venv/bin/python install         0.0s
 => CACHED [stage-1 3/6] COPY --from=build /app/venv /venv                                                                                                    0.0s
 => CACHED [stage-1 4/6] COPY app.py .                                                                                                                        0.0s
 => CACHED [stage-1 5/6] COPY templates/ templates/                                                                                                           0.0s
 => CACHED [stage-1 6/6] COPY static/ static/                                                                                                                 0.0s
 => exporting to image                                                                                                                                        0.4s
 => => exporting layers                                                                                                                                       0.0s
 => => exporting manifest sha256:efc62eb6dc442babf09cc3e8d950007a942ec77e68342cebdcbb6d5b4e26f7d5                                                             0.0s
 => => exporting config sha256:54d3bda617d31f7b3834bd872f1c126ceea31e05e3d413b26291de91e2b234fa                                                               0.0s
 => => exporting attestation manifest sha256:09ca5d268d5ecd4dd02bb5b522183258a93f8b0e70c35ff6e646e968155988c9                                                 0.0s
 => => exporting manifest list sha256:0782d8ad6c1662d8c28f024c426550aac625c8f94d2d338f26c8cba68bb16cf6                                                        0.0s
 => => naming to docker.io/library/partner-se-tech-exercise-web:latest                                                                                        0.0s
 => => unpacking to docker.io/library/partner-se-tech-exercise-web:latest                                                                                     0.0s
 => resolving provenance for metadata file                                                                                                                    0.0s
[+] up 4/4
 ✔ Image partner-se-tech-exercise-web       Built                                                                                                              3.4s
 ✔ Network partner-se-tech-exercise_default Created                                                                                                            0.0s
 ✔ Container partner-se-tech-exercise-db-1  Healthy                                                                                                            5.8s
 ✔ Container partner-se-tech-exercise-web-1 Started                                                                                                            6.2s
 ✔ Loaded image                                                                                                               partner-se-tech-exercise-web:latest
 ✔ Parsed image                                                                           sha256:54d3bda617d31f7b3834bd872f1c126ceea31e05e3d413b26291de91e2b234fa
 ✔ Cataloged contents                                                                            5d0a74b9ea40d9915dad11efc9695658cd33f532c3d95b9f9f6ee46cecd970ad
   ├── ✔ Packages                        [48 packages]  
   ├── ✔ Executables                     [151 executables]  
   ├── ✔ File metadata                   [1,897 locations]  
   └── ✔ File digests                    [1,897 files]  
 ✔ Scanned for vulnerabilities     [4 vulnerability matches]  
   ├── by severity: 0 critical, 0 high, 1 medium, 2 low, 1 negligible
   └── by status:   1 fixed, 3 not-fixed, 0 ignored 

      2 Low
      1 Medium
      1 Negligible
150MB
65532
OCI runtime exec failed: exec failed: unable to start container process: exec: "sh": executable file not found in $PATH
False
Unable to find image 'cgr.dev/chainguard/cosign:latest' locally
latest: Pulling from chainguard/cosign
aec145734a18: Pull complete 
8657ab5cd799: Pull complete 
ed75dd17b744: Pull complete 
c8610f6b4aed: Pull complete 
11fe3396aaed: Pull complete 
472b84057050: Pull complete 
4f32004d9781: Pull complete 
bb46be6c6209: Pull complete 
Digest: sha256:116d440c7e3dcc00600e675c39c647a26d856433e97ad5aef8d78068c477f13a
Status: Downloaded newer image for cgr.dev/chainguard/cosign:latest

Verification for cgr.dev/chainguard/python:latest --
The following checks were performed on each of these signatures:
  - The cosign claims were validated
  - Existence of the claims in the transparency log was verified offline
  - The code-signing certificate was verified using trusted certificate authority certificates
signature verified
[+] down 3/3
 ✔ Container partner-se-tech-exercise-web-1 Removed                                                                                                            1.1s
 ✔ Container partner-se-tech-exercise-db-1  Removed                                                                                                            0.4s
 ✔ Network partner-se-tech-exercise_default Removed
````

**Files changed:** WRITEUP.md (After column of the Results table; new "How I verified it" section placed before "How to run it").

**Commands run:** none against Docker or the network. Claude ran a `grep` on WRITEUP.md to cross-check existing claims, a short `python3` script that replaced the eight `TODO` cells in the table, and `sed` to print the table. Every value came from the pasted output.

**Not used:** the line `False` in the output. The command that produced it wasn't shown, so Claude left it out rather than guess what it means.

**My review:**
