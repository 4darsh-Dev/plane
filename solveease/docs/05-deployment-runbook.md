# Runbook: deploy Plane at https://work.solveease.tech

Server facts (from `ss -tln` on the VPS): host Nginx on 80/443; **in use:** 22, 80, 443, 3009, 5678, 8089, 8110, 8443, 18000, 65529.
Plane gets **8088** (HTTP, localhost only) and **8444** (unused HTTPS mapping, localhost only). Both are free.

> The prompt in your output showed host `srv2105585`, but the requirements doc says `srv2184010`. Confirm you are on the intended server before step 1.

Where things live on the VPS:
| File | Path |
|---|---|
| Installer | `/home/deploy/apps/plane/setup.sh` |
| **Environment file (secrets)** | `/home/deploy/apps/plane/plane-app/plane.env` |
| Compose file (generated) | `/home/deploy/apps/plane/plane-app/docker-compose.yaml` |
| Nginx vhost | `/etc/nginx/sites-available/work.solveease.tech`, symlinked in `sites-enabled` |
| Cloudflare origin cert/key | `/etc/ssl/cloudflare/work.solveease.tech.{pem,key}` |

`plane.env` only exists on the server and is never committed. I cannot edit it from here; `solveease/scripts/02-configure-env.sh` does it for you on the server.

## 1. Cloudflare
1. DNS: `A work -> <VPS IPv4>`, proxied (orange cloud).
2. SSL/TLS > Origin Server > Create Certificate for `work.solveease.tech` (or `*.solveease.tech`). Save the certificate and private key text.
3. SSL/TLS > Overview: mode **Full (strict)**.
4. WebSockets are on by default (needed for live page editing).

## 2. Install the certificate on the VPS
```bash
sudo mkdir -p /etc/ssl/cloudflare
sudo nano /etc/ssl/cloudflare/work.solveease.tech.pem   # paste certificate
sudo nano /etc/ssl/cloudflare/work.solveease.tech.key   # paste private key
sudo chown root:root /etc/ssl/cloudflare/work.solveease.tech.*
sudo chmod 644 /etc/ssl/cloudflare/work.solveease.tech.pem
sudo chmod 600 /etc/ssl/cloudflare/work.solveease.tech.key
```

## 3. Get the SolveEase files onto the VPS
Copy this repo's `solveease/` folder (e.g. `scp -r solveease deploy@<vps>:~/solveease`).

## 4. Install Plane (does not start it)
```bash
mkdir -p /home/deploy/apps/plane && cd /home/deploy/apps/plane
curl -fsSL -o setup.sh https://github.com/makeplane/plane/releases/latest/download/setup.sh
chmod +x setup.sh
./setup.sh install
```
If it offers to start services, do not start yet. If it has already started, run `./setup.sh stop`.

## 5. Fill in the environment file
```bash
~/solveease/scripts/02-configure-env.sh 8088
```
It sets the domain, URLs, ports, proxy settings and generates `SECRET_KEY`, `LIVE_SERVER_SECRET_KEY`, `POSTGRES_PASSWORD` and `RABBITMQ_PASSWORD` (never printed). Existing non-default secrets are kept.
Manual alternative: edit `plane-app/plane.env` using `deploy/plane.env.solveease.example`, with `openssl rand -hex 32` for each secret.
Then store a copy of `plane.env` in your password manager: losing `POSTGRES_PASSWORD` or the MinIO keys makes restores painful.
Optional but recommended: set SMTP in the admin panel after first login.

## 6. Bind Plane to localhost
```bash
~/solveease/scripts/03-bind-localhost.sh
```

## 7. Nginx (sites-available + symlink, like your other sites)
```bash
sudo ~/solveease/scripts/cloudflare-realip.sh
sudo cp ~/solveease/deploy/nginx-work.solveease.tech.conf /etc/nginx/sites-available/work.solveease.tech
sudo ln -s /etc/nginx/sites-available/work.solveease.tech /etc/nginx/sites-enabled/work.solveease.tech
sudo nginx -t          # must pass before reloading; existing sites are unaffected
sudo systemctl reload nginx
```
If `nginx -t` fails, remove the link (`sudo rm /etc/nginx/sites-enabled/work.solveease.tech`), do not reload, and send me the error.

## 8. Start and verify
```bash
cd /home/deploy/apps/plane && ./setup.sh start
docker compose -f plane-app/docker-compose.yaml --env-file plane-app/plane.env ps
ss -tlnp | grep -E ':(8088|8444)'          # must show 127.0.0.1 only
curl -sI http://127.0.0.1:8088/ | head -1  # 200
curl -sI https://work.solveease.tech/ | head -1
```
Then open `https://work.solveease.tech/god-mode/` and create the admin account.

## 9. Backups and cron
```bash
cp ~/solveease/scripts/backup.sh /home/deploy/apps/plane/backup.sh
crontab -e   # add: 15 2 * * * /home/deploy/apps/plane/backup.sh >> /home/deploy/apps/plane/backup.log 2>&1
```
Copy `plane-app/backup/` off the server (rsync/rclone) as well.

## After every `./setup.sh upgrade`
Re-run `03-bind-localhost.sh` (the upgrade re-downloads the compose file) before starting.
