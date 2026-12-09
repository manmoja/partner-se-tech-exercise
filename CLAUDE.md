# Working agreement: Chainguard migration exercise

I'm migrating this app to Chainguard Containers and Chainguard Libraries for Python, as README.md describes. You make the change I ask for in each step. I review every diff and make every commit.

## Rules

- Check Chainguard facts (image names, tags, index URLs, flags) with the chainguard-docs MCP server before relying on memory, and tell me when you did.
- Python packages come only from https://libraries.cgr.dev/python/simple/. Never add PyPI or any other index, not even as --extra-index-url.
- My credential is in ~/.netrc. Never read, print, copy or move it, and never put a token in a file, ARG, ENV, command line or log. Tools may use it indirectly: curl -n, or docker build --secret id=netrc,src=$HOME/.netrc.
- Free Chainguard images have only the :latest and :latest-dev tags; don't invent version tags. cgr.dev/chainguard/python:latest currently ships Python 3.15.
- The runtime image has no shell: exec-form ENTRYPOINT only, and no RUN after the final FROM.
- Never reach for USER root, chmod 777, --break-system-packages or another index to get past an error. Stop and give me the options.
- Do only the step I ask for. Never run git commit or git push.
- Never invent numbers. Scan results, sizes and counts come from commands I run or approve.

## Logging

After each step, append an entry under "Log" in AI-USAGE.md: a heading naming the step, my prompt verbatim, the files you changed, the commands you ran, and a final line "My review:" left empty for me.
Keep WRITEUP.md current, changing only the sections the step touches.
