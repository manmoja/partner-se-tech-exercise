# Write-up: Migrating the todo app to Chainguard Containers and Chainguard Libraries


## Results

Scanned with grype 0.122.1. Before column measured 09/12/2026.

| Metric | Before (original image) | After (Chainguard image) |
|---|---|---|
| Critical CVEs | 16 | TODO |
| High CVEs | 138 | TODO |
| Medium CVEs | 115 | TODO |
| Low CVEs | 17 | TODO |
| Negligible CVEs | 100 | TODO |
| Image size | 352MB | TODO |
| Runs as | root (uid 0) | TODO |
| Shell present | Yes | TODO |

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


## AI usage

I used Claude (in claude.ai, and Claude Code with the chainguard-docs MCP server) to analyse the repo, research Chainguard's docs, plan the migration and make the changes I asked for. I reviewed and committed every change myself, and every number in this write-up comes from a tool I ran. The full account, with every prompt logged verbatim, is in [AI-USAGE.md](AI-USAGE.md).
