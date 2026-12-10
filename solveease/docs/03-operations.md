# Operations

All commands from `/home/deploy/apps/plane`.

| Task | Command |
|---|---|
| Start / stop / restart | `./setup.sh start|stop|restart` |
| Logs | `./setup.sh logs` then pick a service |
| Backup | `./setup.sh backup` (services must be running), or `solveease/scripts/backup.sh` |
| Upgrade | Re-download `setup.sh` first, then `./setup.sh upgrade`. Back up before. |
| Restore | Download `restore.sh` from the release, install+start+stop Plane once, then `./restore.sh <backup dir>` (needs `jq`) |

## Backups
Upstream backup writes `pgdata.tar.gz`, `uploads.tar.gz`, `rabbitmq_data.tar.gz`, `redisdata.tar.gz` under `plane-app/backup/<timestamp>`. `scripts/backup.sh` runs it daily via cron and keeps 14 days. Copy backups **off the VPS** (a backup on the same disk does not survive disk loss). Test a restore on a scratch machine once before go-live.

Cron example (as `deploy`): `15 2 * * * /home/deploy/apps/plane/backup.sh >> /home/deploy/apps/plane/backups/cron.log 2>&1`

## Upgrade notes
- Pinned to `APP_RELEASE=stable` by default. Read the release notes before upgrading.
- Upgrades run DB migrations automatically via `migrator`.

## Troubleshooting
- 502 from proxy: `docker ps` to see if `api`/`web` restarted; check `./setup.sh logs` for `api`.
- Login redirect loops or CORS errors: `WEB_URL` / `CORS_ALLOWED_ORIGINS` must exactly match the public https URL.
- Uploads fail: check `plane-minio` is up and `AWS_*` keys in `plane.env` were not changed after first start.
- Real-time editing fails: the outer proxy must forward WebSocket upgrade headers.
