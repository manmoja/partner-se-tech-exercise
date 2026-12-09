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
