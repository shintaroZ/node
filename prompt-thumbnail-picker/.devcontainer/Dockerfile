FROM mcr.microsoft.com/devcontainers/javascript-node:1-22-bookworm

USER root

# Radius CLI installation
RUN apt-get update \
    && apt-get install -y --no-install-recommends curl ca-certificates \
    && curl -fsSL https://raw.githubusercontent.com/radius-project/radius/main/deploy/install.sh | /bin/bash \
    && rm -rf /var/lib/apt/lists/*

# Check versions
RUN node --version \
    && npm --version \
    && rad version

USER node