# Troubleshooting

**Last Updated:** 2026-05-27 | **Scope:** Students, teachers, researchers, administrators, developers

Canonical triage page using: **symptom -> likely cause -> fix**.

## Pick Your Lane

- Students: start with login, assignment visibility, browser, microphone, and progress symptoms. Do not use deployment commands.
- Teachers and content authors: start with package upload, lesson visibility, class setup, media, speech, and export symptoms. Escalate deployment symptoms to an administrator.
- Experimenters and researchers: start with experiment launch, assignment context, route, data export, and privacy/compliance symptoms.
- Administrators and developers: use the deployment and local development branches below.

## Step 0: Pick Your Deployment Branch

- **Production (prebuilt image):** you pull published image tags and run containers.
- **Local dev:** you run locally for development/debugging.
- **Build from source:** you build your own image artifacts.

If you are in production/prebuilt, do not start with source-build commands.

## Step 1: Baseline Checks

```bash
docker ps
docker logs mofacts --tail 100
docker logs mongodb --tail 100
```

Reachability:
- local: `http://localhost:3000`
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
- Production (prebuilt): verify expected image tag, pull result, and mounted config paths.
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
  - Production (prebuilt): repull the expected tag and redeploy from runbook.
  - Build from source: rebuild using your documented build flow and verify lockfile/dependency integrity.
  - Recheck branch/tag/image alignment.

### Symptom: Container keeps restarting

- Likely cause: bad runtime config, memory pressure, DB connectivity failure.
- Fix:
  - Inspect logs: `docker logs mofacts --tail 200`
  - Check container memory allocation.
  - Validate runtime settings file (`/app/settings.json` by default, or your `METEOR_SETTINGS_PATH` override).
  - Validate Mongo container health and credentials.

### Symptom: Cannot connect to database

- Likely cause: Mongo not healthy, wrong credentials/connection string.
- Fix:
  - Restart and inspect Mongo:
    ```bash
    docker restart mongodb
    docker logs mongodb --tail 200
    ```
  - Verify Mongo URI and credentials in deployment config.

### Symptom: TDF package upload fails

- Likely cause: bad package shape, invalid JSON, filename mismatches.
- Fix:
  - Ensure package contains required files.
  - Ensure `stimulusfile` in TDF matches actual uploaded stimulus filename exactly.
  - Validate JSON syntax and expected layout.

### Symptom: Lesson does not appear for students

- Likely cause: assignment/config mismatch.
- Fix:
  - Confirm `setspec.userselect` is `"true"`.
  - Confirm package upload succeeded.
  - Confirm class/section assignment context if the lesson is meant to be class-assigned.
  - Confirm the lesson is owned by, public to, or explicitly shared with the affected user.

### Symptom: Questions render incorrectly

- Likely cause: malformed stimuli or missing media assets.
- Fix:
  - Validate stimulus JSON.
  - Verify required response fields and canonical names.
  - Verify media filenames match uploaded assets exactly.

### Symptom: Speech recognition does not work

- Likely cause: keys/permissions/protocol/browser mismatch.
- Fix:
  - Verify `speechAPIKey` and `audioInputEnabled`.
  - Verify mic permission granted in browser.
  - Verify HTTPS in production.
  - Prefer Chrome/Edge.

### Symptom: Text-to-speech does not work

- Likely cause: TTS config disabled or invalid key/voice.
- Fix:
  - Verify `enableAudioPromptAndFeedback` is `"true"`.
  - Verify `audioPromptMode` is not `"silent"`.
  - Verify `textToSpeechAPIKey` and voice IDs.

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
  - Refresh session and retry.
  - Check server logs for write errors.

### Symptom: MTurk actions fail with ownership/authorization errors

- Likely cause: acting user is not admin and not owner of target TDF.
- Fix:
  - Verify target TDF owner.
  - Use the authorized owner account.
  - For lockout reminders, confirm the learner is in experiment login mode and matches the target experiment.
  - Re-run status check before retrying sends.

### Symptom: MTurk scheduled messages fail repeatedly

- Likely cause: missing/invalid owner AWS credentials, wrong endpoint mode, or invalid worker targeting.
- Fix:
  - Verify owner profile AWS credential flags are present.
  - Verify sandbox vs production mode (`mturkSandbox` plus user `use_sandbox`).
  - Validate request target IDs before scheduling large batches.
  - Treat repeated terminal failures as incident-level and escalate.

## Environment-Specific Escalation

- **Production (prebuilt):** include deployed image tag, compose file version, and reverse proxy config snippet.
- **Local dev:** include local branch, startup command, and browser/runtime details.
- **Build from source:** include commit SHA, Dockerfile/build command, and build logs.

## Related Guides

- [Deployment Guide](Deployment-Guide.md)
- [Remote Install](Remote-Install)
- [Settings.json Reference](Settings-json-Reference)
- [Admin Reference](Admin-Reference)
- [Quick Start: Content Creation](Quick-Start-Content-Creation)
- [Audio and Speech Settings](Audio-and-Speech-Settings)

## When to Open an Issue

If unresolved, open a GitHub issue with:
1. exact error text
2. timestamp
3. environment branch (production/local/build-from-source)
4. relevant logs (`mofacts`, `mongodb`)
5. reproducible steps

- [GitHub Issues](https://github.com/memphis-iis/mofacts/issues)
