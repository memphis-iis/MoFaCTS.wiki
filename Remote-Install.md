# Remote Install (Production Server)

**Last Updated:** 2026-02-15 | **For:** System administrators | **Version:** Meteor 3.4+

This guide is the production deployment path for MoFaCTS in `svelte-app`.

## Outcome

After completing this guide, you will have:

1. MoFaCTS running in Docker Compose.
2. HTTPS enabled with a reverse proxy.
3. Repeatable MongoDB backup/restore commands.
4. Baseline monitoring checks for uptime and logs.

## Deployment Model

- MoFaCTS app runs in container `mofacts` on port `3000`.
- MongoDB runs in container `mongodb` on the internal Docker network.
- A host-level reverse proxy (Caddy, Nginx, or Apache) terminates TLS and forwards traffic to `127.0.0.1:3000`.

Core files:

- Compose: `svelte-app/mofacts/.deploy/docker-compose.yml`
- Environment template: `svelte-app/mofacts/.deploy/.env.example`
- Runtime settings file: host path mounted to `/mofactsAssets/settings.json`

## Prerequisites

- Ubuntu server with public DNS name (example: `mofacts.example.edu`).
- Docker Engine + Docker Compose plugin installed.
- Open inbound ports `80` and `443` in firewall/security group.
- `settings.json` prepared and stored outside the git repo.

## Initial Server Setup

1. Create host directories:

```bash
sudo mkdir -p /var/www/mofacts
sudo mkdir -p /mofactsAssets
sudo mkdir -p /dynamic-assets
sudo mkdir -p /var/backups/mofacts
```

2. Place your deployment checkout under `/var/www/mofacts`.
3. Copy production `settings.json` to `/mofactsAssets/settings.json`.
4. Set strict permissions:

```bash
sudo chmod 700 /mofactsAssets
sudo chmod 600 /mofactsAssets/settings.json
```

## Configure `.env` for Production

From `svelte-app/mofacts/.deploy`:

```bash
cp .env.example .env
```

Set at minimum:

- `ROOT_URL=https://your-domain`
- `MONGO_INITDB_ROOT_PASSWORD` to a strong secret
- `MONGO_URL` with matching Mongo credentials
- `METEOR_SETTINGS_PATH=/mofactsAssets/settings.json` (or your host path to `settings.json`)
- image registry/tag values matching your release process

Important:

- Do not commit `.env`.
- Keep `MONGO_URL` and all secrets out of screenshots/shared docs.
- `METEOR_SETTINGS_PATH` is the operator variable; Compose forwards it to `METEOR_SETTINGS_WORKAROUND` inside the app container.

## Restrict App Port to Localhost

Create `svelte-app/mofacts/.deploy/docker-compose.prod.yml`:

```yaml
services:
  mofacts:
    ports:
      - "127.0.0.1:3000:3000"
```

Use this override in production commands:

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

## Reverse Proxy + HTTPS

Choose one option.

### Option A: Caddy

`/etc/caddy/Caddyfile`:

```caddyfile
your-domain.example.edu {
    reverse_proxy 127.0.0.1:3000
}
```

Reload:

```bash
sudo systemctl reload caddy
```

### Option B: Nginx + Certbot

```nginx
server {
    listen 80;
    server_name your-domain.example.edu;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

Issue certificate:

```bash
sudo certbot --nginx -d your-domain.example.edu
sudo certbot renew --dry-run
```

### Option C: Apache + Certbot

Enable modules:

```bash
sudo a2enmod proxy proxy_http proxy_wstunnel rewrite ssl headers
sudo systemctl restart apache2
```

Virtual host:

```apache
<VirtualHost *:80>
    ServerName your-domain.example.edu
    ProxyRequests Off
    ProxyPass /websocket ws://127.0.0.1:3000/websocket
    ProxyPassMatch ^/sockjs/(.*)/websocket ws://127.0.0.1:3000/sockjs/$1/websocket
    ProxyPass / http://127.0.0.1:3000/
    ProxyPassReverse / http://127.0.0.1:3000/
    ProxyPreserveHost on
</VirtualHost>
```

Issue certificate:

```bash
sudo certbot --apache -d your-domain.example.edu
sudo certbot renew --dry-run
```

## Deploy and Verify

From `svelte-app/mofacts/.deploy`:

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml pull
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
docker compose -f docker-compose.yml -f docker-compose.prod.yml ps
```

Checks:

```bash
docker compose logs --tail=100 mofacts
docker compose logs --tail=100 mongodb
curl -I https://your-domain.example.edu/
```

## Database Backup

```bash
STAMP=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="/var/backups/mofacts/mofacts_${STAMP}.archive.gz"

docker compose exec -T mongodb sh -lc \
  'mongodump --username "$MONGO_INITDB_ROOT_USERNAME" \
             --password "$MONGO_INITDB_ROOT_PASSWORD" \
             --authenticationDatabase admin \
             --db MoFACT \
             --gzip --archive' \
  > "$BACKUP_FILE"

gzip -t "$BACKUP_FILE"
echo "Backup created: $BACKUP_FILE"
```

Recommended cadence:

- Nightly backup.
- Keep at least 7 daily copies and 4 weekly copies.
- Replicate backups off-host to institutional storage.

## Database Restore

Restoring with `--drop` overwrites existing data.

```bash
BACKUP_FILE="/var/backups/mofacts/mofacts_YYYYMMDD_HHMMSS.archive.gz"

cat "$BACKUP_FILE" | docker compose exec -T mongodb sh -lc \
  'mongorestore --drop \
                --username "$MONGO_INITDB_ROOT_USERNAME" \
                --password "$MONGO_INITDB_ROOT_PASSWORD" \
                --authenticationDatabase admin \
                --db MoFACT \
                --gzip --archive'

docker compose restart mofacts
docker compose logs --tail=100 mofacts
```

## Monitoring Baseline

MoFaCTS does not currently expose a dedicated `/health` endpoint. Use:

```bash
docker compose ps
curl -fsS https://your-domain.example.edu/ >/dev/null && echo "up"
docker compose logs --since=10m mofacts
```

Operational minimum:

- Keep one uptime monitor polling homepage every 1-5 minutes.
- Keep log retention for incident review.
- Alert on repeated container restarts.

## Troubleshooting Shortlist

- `502 Bad Gateway`: proxy is up but app not reachable at `127.0.0.1:3000`.
- App starts then exits: check `settings.json` mount path and `MONGO_URL` credentials.
- TLS not issuing: verify DNS A/AAAA records and open ports `80/443`.
- DB auth failures: ensure `MONGO_URL` credentials match `MONGO_INITDB_ROOT_*` values.

## Security Reminders

- Keep MongoDB internal to Docker network.
- Use strong unique credentials for MongoDB and SMTP/OAuth secrets.
- Rotate secrets during team transitions.
- Keep host and container images patched.

## See Also

- [Quick Start: Content Creation](Quick-Start-Content-Creation)
- [Production Upgrade Checklist](Production-Upgrade-Checklist)
- [Settings.json Reference](Settings-json-Reference)
- [Getting Started: Installation](Getting-Started-Installation)
- [Local Install](Local-Install)
- [Building from Source](Building-Mofacts-using-Docker-Compose)
- [Troubleshooting](Troubleshooting)
