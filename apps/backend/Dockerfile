# CropCapital backend (Express API)
#
# Build from the REPOSITORY ROOT (pnpm workspace lockfile lives there):
#   docker build -f apps/backend/Dockerfile -t cropcapital-backend .
#
# In Dokploy: Build Type = Dockerfile, Docker File = apps/backend/Dockerfile,
# Docker Context Path = . (repo root).

ARG NODE_VERSION=22

# ─── build ────────────────────────────────────────────────────────────────────
FROM node:${NODE_VERSION}-bookworm-slim AS build
WORKDIR /app
RUN npm install -g pnpm@9.14.4

# Manifests first so the dependency layer is cached between code changes.
COPY pnpm-lock.yaml pnpm-workspace.yaml package.json .npmrc tsconfig.base.json ./
COPY apps/backend/package.json apps/backend/
RUN pnpm install --frozen-lockfile --filter cropcapital-backend...

COPY apps/backend apps/backend
RUN pnpm --filter cropcapital-backend build

# ─── runtime ──────────────────────────────────────────────────────────────────
FROM node:${NODE_VERSION}-bookworm-slim AS runtime
WORKDIR /app
ENV NODE_ENV=production
RUN npm install -g pnpm@9.14.4

COPY pnpm-lock.yaml pnpm-workspace.yaml package.json .npmrc ./
COPY apps/backend/package.json apps/backend/
RUN pnpm install --frozen-lockfile --prod --ignore-scripts --filter cropcapital-backend... \
  && pnpm store prune

COPY --from=build /app/apps/backend/dist apps/backend/dist

WORKDIR /app/apps/backend
USER node
ENV PORT=5000
EXPOSE 5000

# "/" is the health route (it skips rate limiting and tenant checks).
HEALTHCHECK --interval=30s --timeout=5s --start-period=40s --retries=3 \
  CMD node -e "fetch('http://127.0.0.1:'+(process.env.PORT||5000)+'/').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"

CMD ["node", "dist/server.js"]
