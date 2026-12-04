# CropCapital frontend (Vite + React SPA, served by nginx)
#
# Build from the REPOSITORY ROOT:
#   docker build -f apps/frontend/Dockerfile \
#     --build-arg VITE_API_BASE_URL=https://api.example.com/api \
#     -t cropcapital-frontend .
#
# In Dokploy: Build Type = Dockerfile, Docker File = apps/frontend/Dockerfile,
# Docker Context Path = . (repo root).
#
# VITE_* values are baked into the JavaScript at BUILD time. In Dokploy put
# them under Environment → "Build-time Arguments" (not only runtime env), and
# redeploy after changing them.

ARG NODE_VERSION=22

# ─── build ────────────────────────────────────────────────────────────────────
FROM node:${NODE_VERSION}-bookworm-slim AS build
WORKDIR /app
RUN npm install -g pnpm@9.14.4

COPY pnpm-lock.yaml pnpm-workspace.yaml package.json .npmrc tsconfig.base.json ./
COPY apps/frontend/package.json apps/frontend/
RUN pnpm install --frozen-lockfile --filter agro...

COPY apps/frontend apps/frontend

ARG VITE_API_BASE_URL
ARG VITE_PLATFORM_ROOT_DOMAIN
ENV VITE_API_BASE_URL=${VITE_API_BASE_URL} \
    VITE_PLATFORM_ROOT_DOMAIN=${VITE_PLATFORM_ROOT_DOMAIN}

RUN test -n "$VITE_API_BASE_URL" || (echo "ERROR: VITE_API_BASE_URL build arg is required" && exit 1)
RUN pnpm --filter agro build

# ─── runtime ──────────────────────────────────────────────────────────────────
FROM nginx:1.27-alpine AS runtime
COPY apps/frontend/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/apps/frontend/dist /usr/share/nginx/html
EXPOSE 80

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD wget -q -O /dev/null http://127.0.0.1/ || exit 1
