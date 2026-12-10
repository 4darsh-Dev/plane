# Decision log

| # | Decision / finding | Reason |
|---|---|---|
| 1 | Use Plane Community Edition via the official release `setup.sh` (= `deployments/cli/community/install.sh`) | Upstream-supported, no licence key |
| 2 | Do not modify the Plane source | Keeps upgrades simple; SolveEase config is env + proxy only |
| 3 | Prefer Mode B (existing reverse proxy) if the VPS already uses 80/443 | Avoid conflicts with existing apps |

## Corrections to the requirements document
- **Architecture is larger than PostgreSQL + Redis.** Plane also needs RabbitMQ (job broker) and a MinIO-compatible object store (attachments), plus `api`, `worker`, `beat-worker`, `migrator`, `web`, `admin`, `space`, `live` and a Caddy `proxy`. About 12 containers. Re-check RAM with that in mind.
- **Hostname conflict:** the doc uses `work.solveease.tech` in one place and `projects.solveease.tech` in another. Plan uses `work.` ; confirm.
- **Repo-root `setup.sh` is not the installer.** It only creates dev `.env` files. The doc's release-download URL is the correct one.
- **Secrets:** the installer does not generate `SECRET_KEY`, `LIVE_SERVER_SECRET_KEY`, DB or RabbitMQ passwords. Defaults are insecure and must be set before first start.
- "Keep database and Redis private": satisfied by default (no published ports). The proxy port is published on all interfaces; see the plan's caution.

## Open questions
1. Which reverse proxy runs on the VPS (Nginx, Traefik, Caddy)? Where are certificates managed?
2. Final hostname: `work.` or `projects.`?
3. SMTP provider for invitations and notifications?
4. Where do off-server backups go?
5. Should public sign-up be disabled? (recommended)

## Update: ports and TLS (after VPS `ss -tln`)
- Hostname confirmed: `work.solveease.tech`.
- TLS: Cloudflare proxied, mode Full (strict), Cloudflare Origin Certificate on host Nginx. Bundled Caddy serves plain HTTP only.
- Ports in use on VPS: 22, 80, 443, 3009, 5678, 8089, 8110, 8443, 18000, 65529. Chosen for Plane: 8088 (HTTP) and 8444 (unused HTTPS mapping), both bound to 127.0.0.1. The earlier draft used 8443, which conflicts.
- Open: the shell prompt showed `srv2105585`, the requirements doc says `srv2184010`. Confirm the target server.
- Open: Nginx assumed to run on the host (listening on 80/443). If it runs in a container, `127.0.0.1:8088` will not be reachable from it; tell me and I will switch to a shared Docker network.
