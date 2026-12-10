# Plane system overview

Plane is an open-source project-management tool (AGPL-3.0, Community Edition). Repo is a pnpm/turbo monorepo.

## Applications (`apps/`)
| App | Tech | Role |
|---|---|---|
| `web` | React SPA | Main UI (served as static files by the proxy) |
| `admin` | React SPA | Instance admin ("god mode", at `/god-mode`) |
| `space` | React | Public/published project pages (`/spaces`) |
| `live` | Node | Real-time collaborative page editing (`/live`) |
| `api` | Django + DRF | REST API, auth (`/api`, `/auth`) |
| `proxy` | Caddy | Routes all of the above on one port, can issue HTTPS certs |

## Runtime services in the Docker Compose deployment
Source: `deployments/cli/community/docker-compose.yml`.

| Service | Image | Purpose |
|---|---|---|
| `web`, `space`, `admin`, `live` | makeplane/plane-* | Frontends and realtime |
| `api` | plane-backend | Django API |
| `worker`, `beat-worker` | plane-backend | Celery background jobs and scheduler |
| `migrator` | plane-backend | Runs DB migrations at start, then exits |
| `plane-db` | postgres:15.7-alpine | Persistent data |
| `plane-redis` | valkey 7.2 | Cache (Redis-compatible) |
| `plane-mq` | rabbitmq 3.13 | Celery message broker |
| `plane-minio` | MinIO-compatible (`pgsty/silo`) | S3-style file/attachment storage |
| `proxy` | plane-proxy (Caddy) | Public entry point on ports 80/443 |

Request routing (from `apps/proxy/Caddyfile`): `/api/*` and `/auth/*` -> api, `/live/*` -> live, `/spaces/*` -> space, `/god-mode*` -> admin, everything else -> web.

## Named volumes (data to back up)
`pgdata`, `uploads`, `rabbitmq_data`, `redisdata` (+ log and proxy cert volumes).

## Installer
End users do **not** run the repo-root `setup.sh` (that is a developer env bootstrap). The production installer is `deployments/cli/community/install.sh`, published as the release asset `setup.sh`. It generates `plane-app/docker-compose.yaml` and `plane-app/plane.env`, and provides menu actions: install, start, stop, restart, upgrade, logs, backup.

## Compose files at repo root
`docker-compose-local.yml` (dev infra), `docker-compose-test.yml` (backend tests), `docker-compose.yml` (build from source). None are used for the production install.
