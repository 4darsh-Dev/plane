# SolveEase – Plane deployment workspace

Everything SolveEase-specific lives in this folder. The upstream Plane source in the rest of the repo is **not modified**.

| Path | Purpose |
|---|---|
| `docs/01-system-overview.md` | How Plane works, services, and what the repo contains |
| `docs/02-deployment-plan.md` | Step-by-step deployment for the SolveEase VPS |
| `docs/05-deployment-runbook.md` | **Start here.** Exact commands, in order |
| `docs/03-operations.md` | Backup, restore, upgrade, logs, troubleshooting |
| `docs/04-workspace-setup.md` | Workspace/project/workflow structure and daily report template |
| `deploy/plane.env.solveease.example` | Env overrides to apply to `plane-app/plane.env` (no secrets) |
| `deploy/nginx-work.solveease.tech.conf` | Host reverse-proxy template (if Nginx is used) |
| `scripts/01-inspect-vps.sh` | Read-only VPS inspection |
| `scripts/02-configure-env.sh` | Fills `plane.env` with settings and generated secrets (run on VPS) |
| `scripts/03-bind-localhost.sh` | Binds Plane's port to 127.0.0.1 |
| `scripts/cloudflare-realip.sh` | Nginx real-IP allow-list for Cloudflare |
| `scripts/backup.sh` | Backup wrapper with retention |
| `records/decision-log.md` | Decisions, open questions, deviations from the requirements doc |
| `records/deployment-log.md` | Fill in as each step is actually executed on the VPS |

## Status
Hostname `work.solveease.tech` confirmed. Cloudflare in front, host Nginx, Cloudflare Origin cert. Plane port 8088, HTTPS mapping 8444 (8443 is taken). Follow `docs/05-deployment-runbook.md`.

## Rules
- Never commit real secrets (`plane.env` from the server stays on the server).
- Do not touch existing containers on the VPS.
