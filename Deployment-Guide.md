
# MoFaCTS Deployment Guide

**Last Updated:** 2026-03-19 | **For:** Administrators, developers, all users | **Level:** All

This is the single, canonical guide for onboarding and deploying MoFaCTS in all environments: local development, staging, and production.

---

## Deployment Orientation & Checklist

This page helps you choose the right installation path and walks you through all steps for current MoFaCTS deployments.

### Choose Your Path

- **Local development & production deployment:** Use this guide for all local, development, and production deployment scenarios. It covers:
   - Fast edit/run/test cycles on one machine
   - Stable hosted deployment with HTTPS and backups
   - Building custom images from source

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
5. Start containers with `docker compose`.
6. Put reverse proxy + TLS in front of app.
7. Validate logs and backup workflow.

## Verification

From `svelte-app/mofacts/.deploy`:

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
| ROOT_URL              | `http://localhost:3000`           | `https://mofacts.optimallearning.org`|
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
   cd mofacts/svelte-app/mofacts
   ```
2. Install dependencies:
   ```bash
   npm ci
   ```
3. Create local settings:
   ```bash
   cp example.settings.json settings.local.json
   # Edit as needed for local dev
   ```
4. Copy and edit .env:
   ```bash
   cd .deploy
   cp .env.example .env.local
   # Edit as needed for local dev
   ```
5. Start with Docker Compose:
   ```bash
   docker compose -f docker-compose.local.yml --env-file .env.local up -d
   ```
   Or, for native Meteor:
   ```bash
   meteor run --settings settings.local.json
   ```

---

### Windows-Specific LAN Access & Firewall Checklist

If you want to access your MoFaCTS server from other devices on your LAN (not just localhost) on Windows:

1. **Docker Compose Configuration**
   - Ensure your `docker-compose.local.yml` includes:
     - A `mofacts` service with `build`, `ports: ["3000:3000"]`, and correct `environment`.
     - A `mongodb` service and a shared `networks` section.

2. **Firewall Configuration**
   - Open Windows Defender Firewall with Advanced Security (`wf.msc`).
   - Create an inbound rule for TCP port 3000, allowing all profiles (Domain, Private, Public) and all remote addresses.
   - Check for and disable any "Block" rules for Docker (for example, "Docker Desktop Backend" rules). These can override your allow rule and block LAN access.

3. **Network Profile**
   - Set your active network to "Private" in Windows network settings.

4. **VPN/Security Software**
   - Disconnect from VPNs and temporarily disable third-party security software if LAN access fails.

5. **Restart Docker Compose**
   - From the `.deploy` directory, run:
     ```
     docker compose -f docker-compose.local.yml down
     docker compose -f docker-compose.local.yml up -d
     ```

6. **Test LAN Access**
   - Access from another device on your LAN using:  
     `http://<your-windows-ip>:3000` (e.g., http://192.168.50.44:3000)

If you still have issues, check for router "AP isolation" or "client isolation" settings, and confirm you can ping your Windows machine from another LAN device.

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

## Settings Reference
- See [Settings.json Reference](Settings-json-Reference) for all field meanings, required/optional keys, and security notes.

---

## Troubleshooting
- See [Troubleshooting](Troubleshooting)

---

## Related Guides
- For deeper local development setup, see [Local Install](Local-Install).
- For the full production server runbook, see [Remote Install](Remote-Install).
- For advanced Docker image building, see scripts in `.deploy/`.
- For custom settings paths, set `METEOR_SETTINGS_PATH` in your `.env` file.
