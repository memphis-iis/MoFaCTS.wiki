
# MoFaCTS Deployment Guide

**Last Updated:** 2026-05-27 | **For:** Administrators and deployers; developers who support deployments | **Level:** Advanced

Audience: Administrators and deployers. This is not a student, teacher, or researcher workflow page.

This is the canonical guide for deploying MoFaCTS in staging and production. Developers doing local source work should start with [Local Install](Local-Install) and use this page only when they are responsible for deployment behavior.

---

## Deployment Orientation & Checklist

This page helps you choose the right installation path and walks you through all steps for current MoFaCTS deployments.

### Choose Your Path

- **Production and staging deployment:** Use this guide for hosted deployments and deployment validation. It covers:
   - Stable hosted deployment with HTTPS and backups
   - Building custom images from source

## Current Deployment Model

MoFaCTS deploys from root `deploy/` in the main repository. This Docker Compose workflow is the canonical build and deployment path for release-confidence validation.

- Main repo: https://github.com/memphis-iis/mofacts
- Runtime settings reference: [Settings-json-Reference](Settings-json-Reference)
- Security policy: https://github.com/memphis-iis/mofacts/blob/main/SECURITY.md
- Periodic production evidence: [Security Audit Operations](Security-Audit-Operations)

## Minimum Prerequisites

- Linux host (Ubuntu 22.04+ recommended for production)
- Docker Engine and Docker Compose plugin
- Public DNS name for production HTTPS
- A valid `settings.json` stored outside version control

## High-Level Checklist

1. Clone repository to host.
2. Configure `deploy/.env`.
    - Keep `MONGO_URL` on the canonical `MoFACT-meteor3` database name. Current deploy startup rejects other DB names to avoid accidental extra Mongo databases.
3. Create private `deploy/settings.json` using the fields in [Settings-json Reference](Settings-json-Reference).
4. Optionally set `METEOR_SETTINGS_PATH` override (otherwise app uses `/app/settings.json`).
5. Start containers with `docker compose`.
6. Put reverse proxy + TLS in front of app.
7. Validate logs and backup workflow.

## Verification

Content media uploaded through the separate media panel retains the selected
lesson's stimulus-set identifier type. Application startup repairs the earlier
numeric/text mismatch for uploads with an unambiguous recorded lesson link; no
extra deploy command or package re-upload is needed. Check the
`[Content media identity repair] scan status` log for pending or unresolved records,
then reload Content and open the affected media panel. The bounded scan,
verification steps, and reviewed rollback procedure are documented in
[Content media identity and repair](https://github.com/memphis-iis/mofacts/blob/main/docs/content-media-identity.md).

From root `deploy/`:

```bash
docker compose ps
docker compose logs --tail 100 mofacts
docker compose logs --tail 100 mongodb
```

Then confirm app URL loads and login works.

---

## Table of Contents
- [Deployment Modes: Local vs Production](#deployment-modes-local-vs-production)
- [Local Development](#local-development)
- [Production Deployment](#production-deployment)
- [Settings Reference](#settings-reference)
- [Troubleshooting](#troubleshooting)

---

## Deployment Modes: Local vs Production

| Aspect                | Local Development                | Production Deployment                |
|-----------------------|----------------------------------|--------------------------------------|
| Compose File          | `docker-compose.local.yml`        | `docker-compose.yml`                 |
| .env File             | `.env.local`                      | `.env.production` or `.env`          |
| Settings File         | `settings.local.json`             | `settings.json`                      |
| ROOT_URL              | `http://localhost:3000` (standard) / `https://<LAN-IP>:3000` (advanced phone testing) | `https://mofacts.optimallearning.org`|
| Email/OAuth           | Disabled/test                     | Enabled/real                         |
| MTurk Sandbox         | true                              | false                                |
| Secrets               | Local/test only                   | Real secrets, never committed        |
| Mongo URL             | Local/test DB                     | Production DB                        |

- All field meanings: see [Settings.json Reference](Settings-json-Reference)
- Never commit secrets to the repository

---

## Local Development

1. Clone repository:
   ```bash
   git clone https://github.com/memphis-iis/mofacts.git
   cd mofacts/deploy
   ```
2. Use the local config files:
   - `.env.local`
   - `settings.local.json`
   - `docker-compose.local.yml`
3. Start standard local Docker:
   ```bash
   docker compose --env-file .env.local -f docker-compose.yml -f docker-compose.local.yml up --build -d
   ```
4. Open:
   - `http://localhost:3000`
5. Stop when finished:
   ```bash
   docker compose --env-file .env.local -f docker-compose.yml -f docker-compose.local.yml down
   ```

For a more detailed local walkthrough, including the optional native Meteor path, see [Local Install](Local-Install).

---

### Windows Advanced Option: LAN HTTPS for Phones and Speech Recognition

Use this only when another device on your LAN must open MoFaCTS directly and use microphone-dependent features such as speech recognition.

Why this exists:

- `http://localhost:3000` is enough for same-machine development.
- `http://<LAN-IP>:3000` is often enough for simple page loading from another device.
- microphone APIs on phones generally require a secure context, so LAN speech-recognition testing needs `https`.

Recommended pattern:

- Caddy handles HTTPS on `https://<LAN-IP>:3000`
- Docker app runs behind it on local port `3100`

Current local helper files:

- `Caddyfile.local`
- `start-lan-https.ps1`
- `stop-lan-https.ps1`

Start:

```powershell
powershell -ExecutionPolicy Bypass -File .\start-lan-https.ps1
```

Stop:

```powershell
powershell -ExecutionPolicy Bypass -File .\stop-lan-https.ps1
```

Test from another device:

- `https://<your-windows-ip>:3000`

Certificate trust is required on phones and tablets. Install and trust Caddy's local root certificate before testing speech input:

- `C:\Users\<your-user>\AppData\Roaming\Caddy\pki\authorities\local\root.crt`

If LAN HTTPS still fails:

1. Set the active Windows network profile to Private.
2. Disconnect VPNs or security software that intercepts local traffic.
3. Confirm the device can reach your Windows host on the local network.
4. Check for router AP isolation / client isolation.

---

## Production Deployment

1. Prepare production host (see below for AWS/Apache specifics)
2. Copy production settings and .env files (never commit secrets):
   - `.env.production` (or `.env`)
   - `settings.json`
3. Start with Docker Compose:
   ```bash
   docker compose --env-file .env.production -f docker-compose.yml up -d
   ```
4. Validate:
   - App responds at `ROOT_URL`
   - Mongo is healthy
   - Email/OAuth work as expected

### AWS/Apache/Elastic IP Cutover
- For the full production server runbook, see [Remote Install](Remote-Install).

---

## Advanced: Build a Custom Image

Use this only when you need to build and optionally push a deployable image yourself instead of using a published one.

From root `deploy/`:

1. Create the runtime env file:
   ```bash
   cp .env.local .env
   ```
2. Set at minimum:
   - `DOCKER_REGISTRY`
   - `IMAGE_NAME`
   - `IMAGE_TAG`
   - `MONGO_URL=mongodb://mongodb:27017/MoFACT-meteor3`
   - `EXPECTED_MONGO_DB_NAME=MoFACT-meteor3`
3. Prepare runtime settings:
   ```bash
   # Create settings.json with the required fields from Settings-json Reference.
   # Do not commit this file.
   ```
4. Build:
   ```bash
   docker compose build --no-cache
   ```
5. Optional push:
   ```bash
   docker login
   docker compose push
   ```
6. Verify:
   ```bash
   docker compose up -d
   docker compose ps
   docker compose logs --tail 100 mofacts
   docker compose logs --tail 100 mongodb
   ```

Notes:

- Build context is the repository root relative to `deploy/`.
- The app startup validates that `MONGO_URL` points to `MoFACT-meteor3`.
- Keep tags meaningful and avoid relying on mutable tags alone for promotion.

---

## Settings Reference
- See [Settings.json Reference](Settings-json-Reference) for all field meanings, required/optional keys, and security notes.

---

## Troubleshooting
- See [Troubleshooting](Troubleshooting)

---

## Related Guides
- For deeper local development setup, see [Local Install](Local-Install).
- For the full production server runbook, see [Remote Install](Remote-Install).
- For advanced Docker image building, see scripts in `deploy/`.
- For custom settings paths, set `METEOR_SETTINGS_PATH` in your `.env` file.
