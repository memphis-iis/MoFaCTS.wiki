# Deployment Guide


MoFaCTS uses the root `deploy/` Docker Compose workflow. The authoritative runtime pins are in `mofacts/.meteor/release`, `mofacts/package.json`, the root Dockerfile and the selected executor. Keep them aligned rather than selecting versions from an old deployment note. Use official Meteor DDP/Rspack packages. Runtime configuration is private and mounted separately from the image.

Staging2 is the agent testing and qualification server. Production promotion goes directly from staging2 to production. Regular staging is the user's preview server; deploy or test there only when explicitly requested.

The [complete-system release procedure](https://github.com/memphis-iis/MoFaCTS/blob/main/docs/deployment/complete-system-release.md) is the authoritative sequence, check/reuse matrix and recovery contract. This page explains how to select it. Dated results belong in the execution ledger rather than in operating instructions.

Use the [maintained release commands](https://github.com/memphis-iis/MoFaCTS/blob/main/deploy/release/README.md) to generate a manifest from a private draft, freeze policy, run preflight, deploy, inspect interruption status, recover the complete unit and record acceptance. Do not assemble revision or update hashes by hand. The generated `release-policy.json` is bound to the manifest and exact candidate; all later browser and acceptance stages consume it instead of reclassifying a different checkout. The commands select application, supporting-service or settings work explicitly, verify prerequisites before mutation, and retain the existing service manifest and release-record authority. Check the [implementation and end-to-end completion reports](https://github.com/memphis-iis/MoFaCTS/blob/main/docs-developer/release-automation-status.md) before treating a new automation revision as production-qualified.

Acceptance is one agent-operated session with separate core readiness, learner, save/reload/resume, personal-export and host outcomes. Use the [dedicated production student procedure](https://github.com/memphis-iis/MoFaCTS/blob/main/deploy/functional-tests/production.md): an ordinary synthetic learner, an isolated browser, normal password login and privately retained real history downloads. Its prepared credential is encrypted for the existing operator; it does not depend on personal Chrome, personal SSO or Windows unlocking. Run its access preflight before starting a release timer. Keep this account sequential because concurrent normal logins revoke each other. The dedicated password-based production administrator has a one-time DPAPI setup outside the timed release; after that, the maintained runner uses normal login, records the exact eleven `/admin/tests` readiness rows, and logs out through the supported route without interactive browser work. The host binder validates the canonical audit artifacts and requires the carried protected receipt to match the operation's previous workstation authority. Both results include the release run, operation-manifest hash, revision, technical fingerprint, deployment window and source hashes; copied or hand-assembled pass summaries are not acceptance. For releases changing SPARC Tools or the student-assisted learning preview, run the dedicated student procedure's `-Mode features` on the same accepted production revision and retain its private targeted result before closing the timer. The protected core receipt and targeted feature observation remain distinct.

The controller derives saved-math from runtime changes and adds media for player/media, CSP/proxy, dependency/build, settings or unknown changes; known controller-only and unrelated runtime changes do not automatically repeat the media playback check. The canonical base media fixture is a packaged, project-owned synthetic MP4. YouTube is a separate targeted integration check when that path changes. Every required check must have a security, stability or functionality purpose and a stated invalidation condition for its existing evidence. The designated functional test student's own-history export may be downloaded for verification, including future repetitions; retain it privately and report only content-free results. A download starting does not establish that its contents passed.

Recovery must preserve configuration, receipts and images together, and must never restore an old persistent snapshot over possible newer learner writes.

Finish procedure and fixture setup, generated-operation validation, and required read-only cloud access before measuring a release. The [timed-run instructions](https://github.com/memphis-iis/MoFaCTS/blob/main/deploy/release/README.md#timed-end-to-end-run) provide a prepared but unstarted timer, live elapsed status, stage checkpoints and a finish check bound to actual production acceptance. Start before release preflight, retain waits and retries in the total, and identify reused CI/build evidence explicitly. If a failed check requires a corrected operation, use the timer's explicit `supersede` operation with a new immutable manifest and a nonsecret reason; retain the identical staging2 operation when only production was corrected. It retains the original start, failed checkpoints and prior operation references; repair and requalification time remains in the total. Timing is descriptive and cannot waive qualification.

Release SSH connections use explicit operation settings (`-F none`), the selected private key, strict host checking and the selected trust file. Both preflight and final image recording follow this contract; do not change personal SSH configuration permissions or broaden host trust to make recording succeed. For an isolated Windows verification checkout, explicitly retain the checkout's Git line-ending setting locally so hermetic checks do not depend on system or global Git configuration.

An end-to-end release uses one authorization at the beginning, covering its required verification, routine candidate corrections and necessary retries, image publication, staging2 qualification and requested production promotion/verification. Record each Meteor invocation and retain failed evidence; do not interrupt the approved release with per-step approval prompts. The authorization stays within the selected release and existing access, infrastructure, cost and data boundaries. Autonomous means the agent runs and supervises the release end to end under that authorization, handles routine problems and reports the outcome. It does not require a new unattended service or infrastructure redesign. Report concrete authentication or access blockers separately from release approval.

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

Choose the path before preparing a candidate:

| Requested work | Procedure |
| --- | --- |
| Application release | Freeze one clean source candidate; complete applicable source checks, authorized Meteor CI and the four operator Security jobs; build once, scan and qualify that immutable image on staging2; promote it unchanged to production with production authorization. |
| MongoDB, Redis or deployment-only release | Freeze service/deployment source separately. Retain the qualified app image and its source/CI evidence. Qualify changed services, data compatibility, persistence and the complete service image set on staging2 before production. |
| Security-sensitive release | Include the complete 70-control audit, applicable host/network measurements and independent receiver readback. An app scan alone does not qualify the database, Redis, initialization job or host. |
| Documentation change | Review documentation, links and examples. Do not rebuild or rerun Meteor solely for a documentation edit. |
| User-requested regular-staging preview | Use `C:\dev\mofacts_config\deploy staging.txt` and `deploy staging.ps1` with the identical qualified image. Verify health and identity; leave it available for the user's testing. [Preview deployment contract](https://github.com/memphis-iis/MoFaCTS/blob/main/docs/deployment/hosted-staging.md) |
| New host or traffic migration | Follow [Remote Install](Remote-Install) after candidate qualification and explicit host/cutover authorization. |

For hosted releases, use the maintained controller above with PowerShell 7.4 or newer and the repository-pinned Node runtime. The existing `C:\dev\mofacts_config\deploy production.txt` supplies operator-specific input preparation; do not run its standalone application deployment block in addition to the controller. The controller selects the declared operation, checks the candidate and evidence, captures the complete recovery unit, and performs deployment and acceptance. Supporting-service replacements follow the canonical procedure's MongoDB/Redis sections. Ignored one-off scripts are not maintained entry points.

The maintained classifier derives the required gates from the actual changes. Security-boundary and unknown changes require the full audit; eligible presentation-only changes retain normal source, image and deployed acceptance checks. Documentation-only changes have no deployment. Use [Security Audit Operations](Security-Audit-Operations) for evidence ownership, and the automation completion reports above for the current rollout boundary.

Before promotion, compare the independently selected candidate with the live staging2 image, embedded source, protected receipt and published manifest. Keep registry index, platform manifest and image configuration digests distinct. Recheck identity before mutation to detect intervening changes. Deploy the identical qualified image without a production rebuild.

Production acceptance includes health, HTTPS, authenticated **Deployment Readiness** at `/admin/tests`, ordinary learner login, lesson discovery, response, save/reload/resume, affected features and protected receipt readback. Saved SPARC math, media and personal-history export must be covered where applicable. Use the designated functional test student's normal personal export; keep downloads private and retain only content-free outcomes. Check speech/provider behavior when affected.

Observe the entire production container inventory, including completed initialization jobs. Production comprises the app, MongoDB, `mongodb-replica-init` and Redis; both optional production MCP services are retired. Match every image to its qualified manifest and all-severity scan. Check host security and the absence of retired listeners. Keep repository tooling findings visible with their actual scope; a nondeployed tool is not a running production service.

Record acceptance only after all required checks pass. Preserve startup, browser, service and full-audit evidence separately. Failures stop acceptance; the operator restores the complete previous unit or repairs and requalifies the candidate. A failed acceptance requires the explicit controller rollback or a diagnosed source correction; it is not permission to replay deployment blindly. Unchanged app CI can be reused for a service-only release; new target acceptance and changed-service checks cannot.

No release gate waits for the one-hour reset-token lifetime. Use the [bounded reset qualification](Security-Audit-Operations#use-synthetic-accounts-and-connected-reset-mail). The local watcher establishes local behavior only, not image or production acceptance.

## Host backup and recovery

Use the self-hosted backup procedure for database-scoped users and roles, private configuration, and the host's dynamic assets. From `deploy/` on the host, the backup script takes a destination directory. The restore script takes that directory and requires `CONFIRM_DESTRUCTIVE_RESTORE=restore-overwrite`. Stop writers, verify a recoverable source and target, and follow the maintained commands and post-restore checks. [Self-hosted backup and restore](https://github.com/memphis-iis/MoFaCTS/blob/main/docs/deployment/backup-restore.md#shell-operator-runbook)

## Troubleshooting and operation

Use [Troubleshooting](Troubleshooting) for settings, database, proxy, and startup symptoms. Resolve readiness errors at the owning configuration or service. Use [Remote Install](Remote-Install) for the Apache/TLS and Elastic IP sequence.

### Simulation asset response policy

When changing proxy headers, verify a main-page response and an uploaded simulation HTML response. Preserve the application-owned policy on simulation assets. [Production response-policy ownership](PhET-Simulation-Pilot#production-response-policy-ownership)
