# Deployment Guide


MoFaCTS uses the root `deploy/` Docker Compose workflow for image builds and deployment. The application is pinned to Meteor 3.5.4, Node 24.22.1, and npm 11.19.1. This Node release includes Undici 7.30.1 for server HTTP requests. The pinned Meteor release supplies the official DDP and Rspack packages. Runtime configuration is private and mounted separately from the image.

## Choose a workflow

| Purpose | Guide and owner |
| --- | --- |
| Edit source and observe local rebuilds | [Local Install](Local-Install); `deploy/hotfix-local.ps1` manages one Linux Docker Meteor/Rspack watcher at port 3200; Compose also owns MongoDB |
| Build or qualify an application image | Root `Dockerfile`, `deploy/docker-compose.yml`, and CI |
| Install a server or switch AWS traffic | [Remote Install](Remote-Install); image deployment, Apache/TLS, and explicit cutover |
| Configure authentication, mail, and providers | [Settings Reference](Settings-json-Reference) and private env files |
| Maintain backups and inspect security evidence | [Host backup and recovery](#host-backup-and-recovery), [Backup archives](Admin-Reference#backup-archives), and [Security Audit Operations](Security-Audit-Operations) |

## Runtime contract

The canonical Compose stack contains the app, authenticated MongoDB, a one-time replica-set initializer, and authenticated Redis. MongoDB uses database `MoFACT-meteor3` and replica set `mofacts-rs`. A single-member replica set supplies the required database behavior; it does not supply high availability. The app waits for database, replica initialization, and Redis health.

The replica initializer waits for the local server's `hello.isWritablePrimary`
before provisioning application roles. An elected member in replica status alone
does not establish that writes are accepted. Mongo initialization source mounts
must remain readable after the official entrypoint drops to the MongoDB user;
private settings, environment files and key material retain restrictive modes.

Compose fixes Meteor reactivity to `changeStreams` and DDP transport to `sockjs`. Use the supported runtime contract rather than an older polling environment example. MongoDB and Redis are internal services. Bind the app to loopback when a host reverse proxy owns public HTTP/HTTPS.

The server validates the replica-set connection and strict Change Streams driver before serving application traffic. Polling-only configuration or a polling observer is a runtime-contract error. Deployment readiness reports this boundary; do not reconfigure to polling to bypass a failure.

`METEOR_SETTINGS_HOST_PATH` selects the private settings file, mounted read-only at `/run/mofacts/settings.json`. `METEOR_SETTINGS_FILE` tells the entrypoint where to read it. Private env and backup directories have separate mounts. Keep the encryption key, database credentials, and replica keyfile in the recovery plan. Do not put them in an image or public repository.

## Prepare configuration

Create private files from `deploy/.env.self-hosted.example` and `deploy/settings.self-hosted.example.json`. Select the intended image and public `ROOT_URL`. Set the root and application MongoDB credentials and use the application's authenticated `MONGO_URL` with `authSource=MoFACT-meteor3&replicaSet=mofacts-rs`. URL-encode credentials in that URL. Configure the Redis password, private replica-set keyfile, backup path and settings/env mounts. Set the audit-ingest secret when using the [security report receiver](Security-Audit-Operations#acquire-store-and-recover-evidence). The env template identifies each mount. [Settings reference](Settings-json-Reference#where-settings-are-used)

For an existing database, stop writers, verify a restorable backup, and use the documented standalone-to-replica-set maintenance procedure. Reusing a volume is not evidence that credentials, replica state, or indexes are correct. Review existing-data recovery separately from empty-install startup.

## Build and image verification

Hosted staging has its own `C:\dev\mofacts_config\deploy staging.txt` and
`deploy staging.ps1` entry points. They use the canonical app Compose definition
with a staging identity/storage overlay, fixed staging host checks, an immutable
image digest, and the same authenticated readiness/participant acceptance
boundary. Staging uses separate identities, private configuration and storage volumes. Routine deployments preserve those volumes; site replacement and recovery require their own explicit procedure. See the public repository's
`docs/deployment/hosted-staging.md` for deployment, deferred acceptance, and
recovery contracts. Production and MCP sidecar operations remain separate.

For the hosted production system, use the existing official `C:\dev\mofacts_config\deploy production.txt` procedure. Define its video-key preparation function and execute the complete production block in PowerShell 7.4 or newer. Native-command and PowerShell failures stop that block. Deployment pulls the published digest, starts Compose without resolving the tag again, and compares the running image ID to the digest-addressed image before recording success.

The release record also requires an operator to run authenticated Deployment Readiness at `/admin/tests` and verify login, content listing, practice/response/resume, export, and media. Check SPARC and speech providers when affected; localhost administrator keys are not transferred to production. This acceptance is explicitly recorded as operator-confirmed, not an automated readiness result. Failed command, identity, or acceptance checks stop before writing the release record; they do not automatically roll back services already changed. The separate settings-only block reuses the same video-key preparation function.

The following commands are for an explicitly authorized build/release operation. Run from root `deploy/` after preparing private configuration:

```bash
docker compose --env-file .env.self-hosted -f docker-compose.yml build mofacts
docker compose --env-file .env.self-hosted -f docker-compose.yml push mofacts
```

Use an immutable release reference and retain the prior reference for rollback. Build completion, container health, and functional readiness are separate checks. Inspect `/health`, the deployed revision, reverse-proxy HTTP and WebSocket behavior, configured authentication/mail, content upload/launch, and deployment readiness before traffic cutover. The server deployment validator supports an explicit required readiness command; see `deploy/server-deploy-validate.sh`.

The local watcher is local verification. It does not establish image compatibility, successful staging delivery, production deployment, or release acceptance. A recorded staging result applies only to its revision, environment, and checks; partial acceptance retains its stated limits.

## Host backup and recovery

Use the self-hosted backup procedure for database-scoped users and roles, private configuration, and the host's dynamic assets. From `deploy/` on the host, the backup script takes a destination directory. The restore script takes that directory and requires `CONFIRM_DESTRUCTIVE_RESTORE=restore-overwrite`. Stop writers, verify a recoverable source and target, and follow the maintained commands and post-restore checks. [Self-hosted backup and restore](https://github.com/memphis-iis/MoFaCTS/blob/main/docs/deployment/backup-restore.md#shell-operator-runbook)

## Troubleshooting and operation

Use [Troubleshooting](Troubleshooting) for settings, database, proxy, and startup symptoms. Resolve readiness errors at the owning configuration or service. Use [Remote Install](Remote-Install) for the Apache/TLS and Elastic IP sequence.

### Simulation asset response policy

When changing proxy headers, verify a main-page response and an uploaded simulation HTML response. Preserve the application-owned policy on simulation assets. [Production response-policy ownership](PhET-Simulation-Pilot#production-response-policy-ownership)
