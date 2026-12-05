# Troubleshooting


Start with the error or the task that failed. Follow the linked procedure for the account, lesson, or deployment involved.

## Students and teachers

| Problem | Where to start |
| --- | --- |
| Cannot sign in | [Sign in and reset a password](Student-Overview#sign-in). Participants should keep the full study link supplied by the researcher. |
| Page keeps loading | Read the startup message and send its wording and the site URL to support if it persists. |
| Class or assignment is missing | [Class access for learners](Enrolled-Students#if-a-class-or-assignment-is-missing) · [Assignment checks for teachers](Class-Setup-and-Assignment-Workflow#when-an-assignment-is-missing) |
| Microphone does not work | [Enable speech input](Student-Overview#speech-recognition) |
| Image, audio, or video is missing | Report the lesson and visible error. Authors can use [media reference rules](Stimulus-files-(content)#media-reference-rules). |
| Progress cannot resume | Record the lesson and error for support. [Review content changes and saved attempts](Quick-Start-Content-Creation#updating-content-that-has-existing-attempts) |
| Upload fails | [Package upload and validation](Quick-Start-Content-Creation#step-4-upload-the-package) |
| Download is empty or unavailable | [Data Download permissions](Data-Output#overview) |

Include the time, lesson name, action, and error text when contacting support. Keep credentials and private learner records out of the report.

## Administrator and developer diagnostics

Core libraries are served from the MoFaCTS site, including editor assets and the Anki importer's SQL WebAssembly file. If these fail to load, check the site's `/vendor/` responses and the visible editor/import error. Serving these libraries locally does not make lessons, external media, AI, speech services, or sign-in available without a network connection.

The commands below are for operators with access to the deployment. Source development uses the managed watcher at `http://localhost:3200`; container deployment uses its configured URL and port. Begin from the repository's `deploy/` directory and use the same private environment file as the running stack.

## Step 0: Pick Your Deployment Branch

- **Production (prebuilt image):** you deploy the qualified immutable image digest through the release procedure.
- **Local dev:** you run locally for development/debugging.
- **Build from source:** you build your own image artifacts.

If you are in production/prebuilt, do not start with source-build commands.

## Step 1: Baseline Checks

```bash
docker compose --env-file .env.self-hosted -f docker-compose.yml ps
docker compose --env-file .env.self-hosted -f docker-compose.yml logs --tail 100 mofacts mongodb redis
```

Reachability:
- local source watcher: `http://localhost:3200`; use `deploy/hotfix-local.ps1 -Action status` and `-Action logs`
- self-hosted containers: configured `ROOT_URL` and `MOFACTS_HTTP_BIND`
- production: your HTTPS domain

## Decision Tree

### Symptom: Container will not start

- Likely cause: port conflict, invalid `settings.json`, low memory.
- Fix:
  - Check logs: `docker logs mofacts --tail 200`
  - Verify app port binding and host availability.
  - Validate `settings.json` JSON syntax and required keys.
  - Ensure minimum memory for your deployment size.

Branch-specific follow-up:
- Production (prebuilt): verify the qualified digest, observed running image, pull result and mounted config paths.
- Build from source: verify Dockerfile/build context and dependency cache.

### Symptom: `502 Bad Gateway` in production

- Likely cause: app container down, reverse proxy down/misconfigured, wrong proxy target.
- Fix:
  - Confirm MoFaCTS container is healthy.
  - Confirm reverse proxy is healthy.
  - Verify upstream target points to app port (`127.0.0.1:3000` or configured equivalent).
  - Verify firewall/security group rules.

### Symptom: `Cannot find module ...`

- Likely cause: image/dependency mismatch.
- Fix:
  - Production (prebuilt): compare the running image and embedded source with the qualified digest, then follow the authorized recovery/release procedure. Do not patch the container or substitute a newer unqualified image.
  - Build from source: rebuild using your documented build flow and verify lockfile/dependency integrity.
  - Recheck branch/tag/image alignment.

### Symptom: Container keeps restarting

- Likely cause: bad runtime config, memory pressure, DB connectivity failure.
- Fix:
  - Inspect logs: `docker logs mofacts --tail 200`
  - Check container memory allocation.
  - Validate the private settings file named by `METEOR_SETTINGS_HOST_PATH`; Compose mounts it at `/run/mofacts/settings.json`.
  - Validate Mongo container health and credentials.

### Symptom: Cannot connect to database

- Likely cause: Mongo not healthy, wrong credentials/connection string.
- Fix:
  - Inspect MongoDB readiness and the replica-set initializer before considering a restart:
    ```bash
    docker compose --env-file .env.self-hosted -f docker-compose.yml logs --tail 200 mongodb mongodb-replica-init
    ```
  - Verify Mongo URI and credentials in deployment config.

### Symptom: TDF package upload fails

Use the upload warning to locate the affected file or field. Follow [package upload and validation](Quick-Start-Content-Creation#step-4-upload-the-package) for the required files, JSON, and filename checks.

### Symptom: Lesson does not appear for students

Check where the learner expects to find the lesson. For assigned work, follow [assignment access checks](Class-Setup-and-Assignment-Workflow#when-an-assignment-is-missing). For an independent lesson, check that upload succeeded and follow [lesson visibility and sharing](Quick-Start-Content-Creation#package-identity-copies-and-updates).

### Symptom: Questions render incorrectly

Use [Stimulus Files](Stimulus-files-(content)) for the prompt and response structure. If media is missing, start with the [media reference rules](Stimulus-files-(content)#media-reference-rules).

### Symptom: Speech recognition does not work

If the microphone control is unavailable, check whether the lesson permits speech input and the session has an authorized key. If the control is available but cannot listen, check the browser's microphone permission and use HTTPS on a hosted site. [Voice input setup](Audio-and-Speech-Settings#speech-recognition-microphone-input)

### Symptom: Text-to-speech does not work

Check whether you expected the question or the feedback to be read. Verify that the effective mode includes it and that the session has an authorized key and suitable voice. [Text-to-speech configuration](Audio-and-Speech-Settings#text-to-speech--audio-prompts)

### Symptom: Students cannot log in

- Likely cause: account mismatch, bad URL, auth service issue.
- Fix:
  - Verify account exists.
  - Verify correct deployment URL.
  - Verify auth-related server logs.

### Symptom: Progress not updating

- Likely cause: connectivity/session/write failure.
- Fix:
  - Verify network connectivity.
  - Record the visible error and verify whether the latest response reached history before retrying. Investigate the failed connection or write; repeated refreshes do not repair a persistence problem.
  - Check server logs for write errors.

### Old Mechanical Turk settings appear in a package

Use the [experiment compatibility reference](Researcher-Guide#compatibility-with-older-experiment-packages) to identify retained fields and supported routes.

## Diagnostic details for operators

- For a prebuilt deployment, identify the immutable image and source identities, Compose revision and relevant proxy setting.
- For local development, include the branch, startup command, and browser and runtime versions.
- For a source build, include the commit, build command, and relevant build error.

## Related Guides

- [Deployment Guide](Deployment-Guide.md)
- [Remote Install](Remote-Install)
- [Settings.json Reference](Settings-json-Reference)
- [Admin Reference](Admin-Reference)
- [Quick Start: Content Creation](Quick-Start-Content-Creation)
- [Audio and Speech Settings](Audio-and-Speech-Settings)

## When to Open an Issue

For account, class, and participant problems, contact the site support listed under **Help**, your teacher, or the study researcher as appropriate. Keep your study link and learner records private.

For a reproducible software defect, open a public issue with the steps, timestamp and time zone, application version, and a redacted excerpt of the error. Remove account identifiers, participant links, credentials, connection strings, and learner records from diagnostic material before posting. [GitHub Issues](https://github.com/memphis-iis/mofacts/issues)
