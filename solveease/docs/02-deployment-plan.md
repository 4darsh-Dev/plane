# Deployment plan: https://work.solveease.tech

Target: VPS `srv2184010`, user `deploy`, directory `/home/deploy/apps/plane`. Existing apps must stay untouched.

## 0. Pre-checks (read-only)
Run `scripts/01-inspect-vps.sh`. Decide from the output:
- Is something already on :80/:443? (Nginx/Traefik/Caddy) -> use **Mode B**.
- Free RAM >= 8 GB and 4 vCPU? Minimum is 2 CPU / 4 GB.
- Free disk >= 50 GB.

## 1. DNS
`A  work  <VPS public IPv4>` for `work.solveease.tech`. (The requirements doc says both `work.` and `projects.`; see decision log. This plan uses `work.`.)

## 2. Install
```bash
mkdir -p /home/deploy/apps/plane && cd /home/deploy/apps/plane
curl -fsSL -o setup.sh https://github.com/makeplane/plane/releases/latest/download/setup.sh
chmod +x setup.sh
./setup.sh install      # or run ./setup.sh and choose 1) Install
```
The installer writes `plane-app/plane.env` and generates MinIO credentials. It does **not** generate `SECRET_KEY` or `LIVE_SERVER_SECRET_KEY`: check them (see step 3).

## 3. Configure `plane-app/plane.env`
Start from `deploy/plane.env.solveease.example`. Always set:
- `SECRET_KEY` and `LIVE_SERVER_SECRET_KEY`: `openssl rand -hex 32` each.
- `POSTGRES_PASSWORD`, `RABBITMQ_PASSWORD`: strong values. Set them **before the first start**; changing the DB password later needs a manual change in Postgres too.
- `APP_DOMAIN=work.solveease.tech`, `WEB_URL=https://work.solveease.tech`, `CORS_ALLOWED_ORIGINS=https://work.solveease.tech`.
- `FILE_SIZE_LIMIT` (default 5 MB) if larger attachments are needed.

### Mode A: Plane's bundled Caddy owns 80/443 (only if the VPS has nothing on those ports)
```
SITE_ADDRESS=work.solveease.tech
CERT_EMAIL=<admin email>
LISTEN_HTTP_PORT=80
LISTEN_HTTPS_PORT=443
```
Caddy issues the Let's Encrypt certificate automatically.

### Mode B: existing reverse proxy terminates TLS (likely)
```
SITE_ADDRESS=:80
LISTEN_HTTP_PORT=8088        # any free port
NUM_PROXIES=2                # bundled Caddy + your proxy, for correct client IPs
TRUSTED_PROXIES=private_ranges
```
Point the existing proxy at `127.0.0.1:8088` (template: `deploy/nginx-work.solveease.tech.conf`; for Traefik, add a router to the same backend).
**Caution:** the generated compose publishes the proxy port on all interfaces and Docker bypasses ufw. Verify with `ss -tlnp | grep 8088` and from outside; if reachable externally, restrict it (iptables `DOCKER-USER` rule, or edit the published port to bind `127.0.0.1`). Confirm this on the server before going live.

## 4. Start
```bash
./setup.sh start
docker compose -f plane-app/docker-compose.yaml --env-file plane-app/plane.env ps
```
Wait for `migrator` to exit 0 and `api` to be healthy.

## 5. First-run setup
1. Open `https://work.solveease.tech/god-mode/` and create the instance admin.
2. Set instance name, disable public sign-up if only invited staff should join, configure SMTP for invitations.
3. Create the workspace (see `04-workspace-setup.md`).

## 6. Verify
- HTTPS valid, `http://` redirects.
- Login, create project and task, upload an attachment (tests MinIO) and open a page with two browsers (tests `live`/websocket).
- Run a backup (`scripts/backup.sh`) and confirm four `.tar.gz` files exist.

## 7. Rollback
`./setup.sh stop`; remove the proxy vhost. Volumes remain, so nothing is lost. Existing apps are unaffected because Plane runs in its own Compose project (`plane-app`).
