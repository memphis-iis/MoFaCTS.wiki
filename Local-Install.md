# Local Install (Development)


`deploy/hotfix-local.ps1` owns the single localhost application: the Linux Docker Meteor/Rspack source watcher at `http://localhost:3200`. Docker Compose owns the watcher, MongoDB and replica-set initialization. Source edits rebuild and reload automatically.

## On this page

- [Prerequisites](#prerequisites)
- [Private local configuration](#private-local-configuration)
- [Start and manage the watcher](#start-and-manage-the-watcher)
- [Local HTTPS](#local-https)
- [Verification](#verification)
- [Troubleshooting](#troubleshooting)

## Prerequisites

- Git, PowerShell and the existing MoFaCTS checkout
- Docker Desktop using Linux containers, with Docker Compose 2.24.4 or later. The local service definition uses `!override`. [Docker Compose file merge](https://docs.docker.com/reference/compose-file/merge/#replace-value)

The container launcher validates the pins in `mofacts/.meteor/release` and
`mofacts/package.json` against the configured Linux image. Use those source
files and `deploy/docker-compose.local.yml` for current versions.
No host Meteor installation is required. Locked dependencies and generated
caches live in Linux Docker volumes. Application integration belongs in
`mofacts/`; pedagogical engines and models belong in `learning-components/`.

## Private local configuration

From the repository's `deploy/` directory, create private files from templates for a new setup:

```powershell
Copy-Item .env.local.example .env.local
Copy-Item settings.local.example.json settings.local.json
```

If private files already exist, review them in place; do not replace working configuration with templates. Replace placeholders before startup and keep credentials out of commits.

`METEOR_SETTINGS_HOST_PATH` must identify an existing private settings file with the configured owner for local administrator bootstrap. `.env.local` supplies `MONGO_URL` using `mongodb:27017` and the configured replica-set identity. Keep the database and replica-set configuration consistent with the launcher.

The private MongoDB member keyfile must exist at `MONGO_REPLICA_SET_KEYFILE_HOST_PATH`. For initial local setup use:

```powershell
.\New-MongoReplicaSetKeyfile.ps1
```

Converting an existing standalone database requires the documented maintenance procedure and a restorable backup. Starting from templates is not authorization to reinitialize a database. The launcher validates configuration and database readiness before starting Meteor.

After primary election, the initializer ensures the application account has the
`mofactsReadDefaultConcern` role. It permits only `getDefaultRWConcern`, the
read-only command Meteor uses to inspect consistency defaults. Existing database
roles are preserved; learner records and passwords are not changed. The step is
restartable for new and existing installations and rejects a conflicting role
definition. See the repository deployment guide's Security Notes for rollback.

## Start and manage the watcher

From `deploy/`:

```powershell
.\hotfix-local.ps1 -Action start
.\hotfix-local.ps1 -Action status
```

Open `http://localhost:3200`. Compose owns the Linux Meteor/Rspack container and its descendants. Use the same owner for lifecycle actions:

```powershell
.\hotfix-local.ps1 -Action logs -LogTail 120
.\hotfix-local.ps1 -Action restart
.\hotfix-local.ps1 -Action stop
```

Ordinary source edits do not require a restart. Use restart for changes that require a new process or after diagnosing a failed development run. Stop manages the application process tree; it does not delete database volumes or learner data.

Do not start a second native or containerized localhost application, patch generated bundles, or replace source watching with a manual build loop. Docker retains bounded logs; status reports container ownership and readiness.

## Local HTTPS

The HTTPS helper puts Caddy in front of the same watcher. Both the start and stop scripts terminate every running `caddy` process on the host. Use them only on a development machine without another Caddy service. Set `MOFACTS_CADDY_EXE` to the full path of the executable.

```powershell
$env:MOFACTS_CADDY_EXE = 'C:\Path\To\caddy.exe'
.\start-lan-https.ps1
```

The tracked `Caddyfile.local` serves `https://localhost:3000` and proxies to `127.0.0.1:3200`. Its configured hostname is localhost. Access from another device requires a deliberately configured hostname or address, suitable certificate trust, and network access; the helper's name does not make localhost a phone-accessible endpoint.

Clients must trust the internal certificate authority that issued the site's certificate. Caddy stores the root certificate under `pki/authorities/local/root.crt` in its data directory, normally `%AppData%\Caddy` on Windows. [Caddy data directories](https://caddyserver.com/docs/conventions#data-directory)

On an iPhone with a manually installed certificate profile, enable TLS trust under **Settings → General → About → Certificate Trust Settings**. Verify the actual host and certificate when diagnosing microphone access. [Apple certificate instructions](https://support.apple.com/en-us/102390)

Use the paired stop helper when finished. It stops both Caddy and the localhost watcher.

```powershell
.\stop-lan-https.ps1
```

## Verification

The manager checks stable MongoDB primary/authentication readiness, app health, browser bundle, HMR and active Change Streams. Docker owns process lifetime and bounded logs. Startup failures remain visible without an automatic restart loop.

From `deploy/`, run checks inside the managed Linux container:

```powershell
docker compose --env-file .env.local -f docker-compose.yml -f docker-compose.local.yml exec -T mofacts meteor npm run typecheck
docker compose --env-file .env.local -f docker-compose.yml -f docker-compose.local.yml exec -T mofacts meteor npm run lint
```

Run the full app typecheck for TypeScript changes and lint for lintable TypeScript, JavaScript, or Svelte changes. Schema changes also require `npm run generate:schemas` and inspection of generated diffs. Required failures must be resolved or explicitly accepted before staging, committing, or pushing.

Run Meteor integration tests in CI or another supported Linux Meteor environment. The watcher establishes local verification. Use the [Compose release workflow](Deployment-Guide#build-and-image-verification) for image verification. Contributor verification and authorization rules are in the [application repository guide](https://github.com/memphis-iis/MoFaCTS/blob/main/AGENTS.md#verification-matrix).

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Missing settings or MongoDB URL | Review `.env.local` and its existing private settings path. |
| MongoDB not ready | Inspect authenticated access and the configured replica-set primary; do not substitute another database. |
| Port occupied | Use launcher status to identify ownership and preserve unrelated listeners. |
| Source edits do not rebuild | Inspect watcher and Rspack status/logs; do not patch compiled output. |
| Wrong tool version | Match `package.json` and `.meteor/release`. |
| Microphone fails on another device | Verify the HTTPS host, certificate trust, permissions, and network route. |

Process ownership and readiness details live in the repository's `deploy/hotfix/README.md`. Server operation is covered in [Remote Install](Remote-Install); runtime configuration is covered in [Settings.json Reference](Settings-json-Reference).
