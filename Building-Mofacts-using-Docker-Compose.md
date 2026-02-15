# Building MoFaCTS from Source

**Last Updated:** 2026-02-15 | **For:** Developers | **Level:** Advanced | **Version:** Meteor 3.4+

Use this workflow when you changed source code and need a new deployable image.

## Prerequisites

- Docker Engine + Docker Compose plugin
- Docker registry account (Docker Hub or GHCR)
- Local checkout of main repository

## Build Steps

1. Clone and enter deploy directory:

```bash
git clone https://github.com/memphis-iis/mofacts.git
cd mofacts/svelte-app/mofacts/.deploy
```

2. Configure image coordinates:

```bash
cp .env.example .env
```

Set at minimum:

- `DOCKER_REGISTRY`
- `IMAGE_NAME`
- `IMAGE_TAG`
- `METEOR_SETTINGS_PATH` (host path for `settings.json`; Compose maps this into internal `METEOR_SETTINGS_WORKAROUND`)

3. Build:

```bash
docker compose build --no-cache
```

4. Optional push:

```bash
docker login
docker compose push
```

## Verify Local Runtime

```bash
docker compose up -d
docker compose ps
docker compose logs --tail 100 mofacts
```

## Notes

- Build context is the repository root (`../../` from `.deploy`).
- Keep tags meaningful (`staging`, `prod-YYYYMMDD`, release tags).
- Avoid using mutable tags alone for production promotion.

## See Also

- [Quick Start: Content Creation](Quick-Start-Content-Creation)
- [Remote Install](Remote-Install)
- [Getting Started: Installation](Getting-Started-Installation)
- [Settings.json Reference](Settings-json-Reference)
- [Troubleshooting](Troubleshooting)
- [Deployment Runbook](Remote-Install)
