# Getting Started: Installation Guide

**Last Updated:** 2026-03-04 | **For:** Administrators and developers | **Version:** Current

This page helps you choose the right installation path for current MoFaCTS deployments.

## Choose Your Path

### Local development

Use this when you want fast edit/run/test cycles on one machine.

- Guide: [Local Install](Local-Install)
- Best for: development, debugging, content prototyping

### Production server

Use this for real student/instructor traffic.

- Guide: [Remote Install](Remote-Install)
- Best for: stable hosted deployment with HTTPS and backups

### Build custom image from source

Use this when you changed code and need a new image artifact.

- Guide: [Building from Source](Building-Mofacts-using-Docker-Compose)

## Current Deployment Model

MoFaCTS deploys from `svelte-app/mofacts/.deploy` in the main repository.

- Main repo: https://github.com/memphis-iis/mofacts
- Runtime settings reference: [Settings-json-Reference](Settings-json-Reference)
- Security policy: https://github.com/memphis-iis/mofacts/blob/main/svelte-app/SECURITY.md

## Minimum Prerequisites

- Linux host (Ubuntu 22.04+ recommended for production)
- Docker Engine and Docker Compose plugin
- Public DNS name for production HTTPS
- A valid `settings.json` stored outside version control

## High-Level Checklist

1. Clone repository to host.
2. Configure `svelte-app/mofacts/.deploy/.env`.
   - Keep `MONGO_URL` on the canonical `MoFACT-meteor3` database name. Current deploy startup rejects other DB names to avoid accidental extra Mongo databases.
3. Create `.deploy/settings.json` from `example.settings.json`.
4. Optionally set `METEOR_SETTINGS_PATH` override (otherwise app uses `/app/settings.json`).
4. Start containers with `docker compose`.
5. Put reverse proxy + TLS in front of app.
6. Validate logs and backup workflow.

## Verification

From `svelte-app/mofacts/.deploy`:

```bash
docker compose ps
docker compose logs --tail 100 mofacts
docker compose logs --tail 100 mongodb
```

Then confirm app URL loads and login works.

## References

- [Local Install](Local-Install)
- [Remote Install](Remote-Install)
- [Building from Source](Building-Mofacts-using-Docker-Compose)
- [Settings.json Reference](Settings-json-Reference)
- [Troubleshooting](Troubleshooting)

