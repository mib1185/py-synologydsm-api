FROM ghcr.io/astral-sh/uv:0.13.13 AS uv
FROM mcr.microsoft.com/devcontainers/base:trixie

ARG PYTHON_VERSION=3.14

COPY --from=uv /uv /uvx /usr/local/bin/

# the uv cache and the workspace live on different filesystems, so hardlinks are not possible
ENV UV_LINK_MODE=copy

USER vscode
ENV PATH="/home/vscode/.local/bin:${PATH}"
RUN uv python install "${PYTHON_VERSION}" --default --no-cache
