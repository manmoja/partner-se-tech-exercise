# syntax=docker/dockerfile:1

# ---- Build stage: has pip and a shell; never shipped ----
FROM cgr.dev/chainguard/python:latest-dev AS build

WORKDIR /app

# Venv without pip, so pip never reaches the runtime image.
RUN python -m venv --without-pip /app/venv

COPY requirements.txt .

# Chainguard Libraries only. The credential exists only for this RUN, via a
# BuildKit secret, never in a layer, ARG or ENV.
# MarkupSafe has no Python 3.15 wheel yet, so it is built from Chainguard's sdist.
RUN --mount=type=secret,id=netrc,target=/home/nonroot/.netrc,uid=65532,gid=65532 \
    pip --python /app/venv/bin/python install \
      --no-cache-dir \
      --only-binary=:all: --no-binary=markupsafe \
      --index-url https://libraries.cgr.dev/python/simple/ \
      -r requirements.txt

# ---- Runtime stage: distroless, no shell, no pip ----
FROM cgr.dev/chainguard/python:latest

WORKDIR /app

COPY --from=build /app/venv /venv
COPY app.py .
COPY templates/ templates/
COPY static/ static/

ENV PATH="/venv/bin:$PATH" \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

USER 65532

EXPOSE 8000

ENTRYPOINT ["/venv/bin/python", "-m", "gunicorn", \
            "--bind", "0.0.0.0:8000", \
            "--workers", "1", "--threads", "4", \
            "--access-logfile", "-", \
            "app:app"]
