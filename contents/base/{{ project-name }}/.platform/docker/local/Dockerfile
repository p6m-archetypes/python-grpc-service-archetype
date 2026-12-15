# local/Dockerfile — for building the image on a workstation. Identical to prd/Dockerfile below
# this header, so a local build is what CI ships; change both together.
#
# One Dockerfile for any Python gRPC service built with pip or uv, whatever its layout (src/ or
# flat, one package or several). It decides where the build installs, so nothing depends on the
# application's build happening to write somewhere this file expects:
#   - The builder activates a virtual environment at /opt/venv before the build runs, so
#     `pip install .`, `uv pip install .` and `uv sync` all install into it.
#   - The gRPC stubs are generated into the package wherever the build put it (in /opt/venv, or
#     in /app for an editable install), so the step doesn't assume a src/ layout.
#   - A check step makes sure the entrypoint was installed into that environment, and fails the
#     build with a message naming it if it wasn't.
#   - The runtime stage copies /opt/venv and the repo (/app). It never copies the builder's
#     /usr/local.
# The build context is the repo root; .dockerignore keeps host state (.venv, caches) out of it.
# Lines a team may need to change are marked `CHANGE:`.

# ── Builder: install the application into /opt/venv ──────────────────────────────────────────────
# CHANGE: the Python version. Keep the builder and the runtime on the same minor version; the
# environment links to the interpreter.
FROM python:3.12-slim AS builder
WORKDIR /app
# CHANGE: system packages your dependencies compile against at install time.
RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc \
    && rm -rf /var/lib/apt/lists/*
RUN pip install --no-cache-dir uv
# The environment the build installs into, active for everything below. uv honors VIRTUAL_ENV for
# `uv pip` and UV_PROJECT_ENVIRONMENT for `uv sync`; pip follows PATH.
ENV VIRTUAL_ENV=/opt/venv \
    UV_PROJECT_ENVIRONMENT=/opt/venv \
    UV_LINK_MODE=copy \
    UV_COMPILE_BYTECODE=1 \
    PATH=/opt/venv/bin:$PATH
RUN python -m venv /opt/venv
# The whole repo, so the build sees whatever layout the project has (src/ or flat, a uv.lock or
# not).
COPY . .
# CHANGE: the build. It runs from the repo root and must install into the active environment, so
# don't pass --system or --target. Equivalents: `pip install --no-cache-dir .`, or
# `uv sync --locked --no-dev` for a project that commits uv.lock.
RUN uv pip install --no-cache .

# ── Stubs: generate the gRPC code into the installed package ─────────────────────────────────────
# The generator (grpc_tools bundles protoc) gets its own environment at /opt/codegen, so it is never
# shipped, and is held to the protobuf version the build installed, so the stubs it writes are
# never newer than the runtime that loads them. The step asks Python where the build put the
# package and writes the stubs there (`-P` keeps /app off the path, so a flat layout's source copy
# isn't mistaken for the installed package). grpc_tools emits a top-level `import <name>_pb2` in each
# *_pb2_grpc.py; the sed rewrites it to a package-relative import (as the Makefile's `proto` target
# does), or the server fails to start with ModuleNotFoundError. Fails the build naming what's
# missing rather than shipping without stubs.
# CHANGE: PROTO_DIR is where the .proto files live; PROTO_PACKAGE is the Python package the stubs
# belong to. Delete this step if your repo commits its generated stubs.
ARG PROTO_DIR=proto
ARG PROTO_PACKAGE={{ project_name }}
RUN pkg_dir="$(python -P -c 'import importlib.util, sys; s = importlib.util.find_spec(sys.argv[1]); print((s and s.submodule_search_locations or [""])[0])' "$PROTO_PACKAGE")"; \
    if [ -z "$pkg_dir" ]; then \
      echo "p6m: package '$PROTO_PACKAGE' (PROTO_PACKAGE) isn't importable after the build step, so there is nowhere to generate the gRPC stubs." >&2; \
      exit 1; \
    fi; \
    protos="$(find "$PROTO_DIR" -name '*.proto' 2>/dev/null)"; \
    if [ -z "$protos" ]; then \
      echo "p6m: no .proto files under '$PROTO_DIR' (PROTO_DIR)." >&2; \
      exit 1; \
    fi; \
    protobuf="$(python -c 'import importlib.metadata as m; print(m.version("protobuf"))')" && \
    python -m venv /opt/codegen && \
    /opt/codegen/bin/pip install --no-cache-dir --quiet grpcio-tools "protobuf==$protobuf" && \
    /opt/codegen/bin/python -m grpc_tools.protoc -I "$PROTO_DIR" \
      --python_out="$pkg_dir" --grpc_python_out="$pkg_dir" $protos && \
    find "$pkg_dir" -name '*_pb2_grpc.py' \
      -exec sed -i -E 's/^import ([A-Za-z0-9_]+_pb2) /from . import \1 /' {} +

# ── Check: the entrypoint was installed into the environment ─────────────────────────────────────
# Fails the build naming the entrypoint, instead of failing later on a missing file. The name is
# the console script in pyproject.toml's [project.scripts].
# CHANGE: keep in step with ENTRYPOINT below if you rename the console script.
RUN entry="$(command -v '{{ project-name }}' || true)"; \
    case "$entry" in \
      /opt/venv/*) ;; \
      "") echo "p6m: entrypoint '{{ project-name }}' was not installed by the build step. Declare it under [project.scripts] in pyproject.toml, or change ENTRYPOINT to match." >&2; \
          echo "p6m: console scripts in /opt/venv/bin: $(ls /opt/venv/bin | grep -vE '^(python|pip|activate|Activate|deactivate)' | tr '\n' ' ')" >&2; \
          exit 1 ;; \
      *) echo "p6m: entrypoint '{{ project-name }}' resolved to $entry, outside /opt/venv. The build step must install into the active environment (drop --system / --target)." >&2; \
         exit 1 ;; \
    esac

# ── Runtime: the environment and the repo, nothing else from the builder ─────────────────────────
# CHANGE: keep in step with the builder's Python version.
FROM python:3.12-slim
WORKDIR /app

# CHANGE: system packages the service needs at runtime.
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*

# Non-root user.
RUN addgroup --system --gid 1001 appgroup && \
    adduser --system --uid 1001 --gid 1001 appuser

ENV VIRTUAL_ENV=/opt/venv \
    PATH=/opt/venv/bin:$PATH \
    PYTHONUNBUFFERED=1
COPY --from=builder /opt/venv /opt/venv
# The repo too: editable installs (`uv sync`'s default) and run-from-source apps resolve against it,
# and for those the generated stubs live here.
COPY --from=builder /app /app

USER appuser

EXPOSE {{ service_port }} {{ management_port }}

# CHANGE: the console script that starts the service (see the check step above).
ENTRYPOINT ["{{ project-name }}"]
