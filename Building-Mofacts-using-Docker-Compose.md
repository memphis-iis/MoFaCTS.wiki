# Building MoFaCTS using Docker Compose

**Last Updated:** 2026-03-04 | **For:** Developers and operators | **Level:** Advanced

Use this workflow when you need a deployable image and runnable stack for the current application.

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
- `MONGO_URL=mongodb://mongodb:27017/MoFACT-meteor3`
- `EXPECTED_MONGO_DB_NAME=MoFACT-meteor3`

3. Prepare runtime settings file used by the app image:

```bash
cd ..
cp example.settings.json .deploy/settings.json
cd .deploy
```

4. Optional runtime override:
- By default, app settings are loaded from `/app/settings.json` in the image.
- To override the settings path at runtime, set `METEOR_SETTINGS_PATH` in `.env`.
- Compose forwards this to app runtime as `METEOR_SETTINGS_WORKAROUND`.

5. Build:

```bash
docker compose build --no-cache
```

6. Optional push:

```bash
docker login
docker compose push
```

## Run and Verify

```bash
docker compose up -d
docker compose ps
docker compose logs --tail 100 mofacts
```

Verify:
- app container is not restarting
- Mongo container is healthy
- login page loads at configured `ROOT_URL`
- required settings (owner/admin contact, auth, email mode) behave as expected

## Notes

- Build context is the repository root (`../../` from `.deploy`).
- App startup waits for Mongo connectivity before launching.
- App startup also validates that `MONGO_URL` points to `MoFACT-meteor3`; it exits instead of silently creating a second Mongo database.
- Keep tags meaningful (`staging`, `prod-YYYYMMDD`, release tags).
- Avoid using mutable tags alone for production promotion.

## See Also

- [Remote Install](Remote-Install)
- [Settings.json Reference](Settings-json-Reference)
- [Production Upgrade Checklist](Production-Upgrade-Checklist)
- [Troubleshooting](Troubleshooting)

