# Local Install (Development)

**Last Updated:** 2026-03-20 | **For:** Developers and local testing | **Version:** Current

Use this workflow when you are writing or testing code locally.

## What You Will Be Able to Do

1. Run MoFaCTS locally.
2. Confirm your environment is working.
3. Make a small code change safely.
4. Run baseline quality checks before opening a PR.

## Mental Model

MoFaCTS has three main app areas:

- `client/`: browser UI
- `server/`: methods/publications and backend logic
- `common/`: shared collections/constants

For first contributions, keep changes narrow and validate quickly.

## Prerequisites

- Git
- Docker Desktop

Optional:

- Node.js `22.x`
- npm `10.x`
- Meteor `3.4`

## Recommended Local Path: Docker on `localhost`

Use this when you want the simplest local setup on one machine and do not need LAN microphone testing from phones or tablets.

1. Clone repository:

```bash
git clone https://github.com/memphis-iis/mofacts.git
cd mofacts/svelte-app/mofacts/.deploy
```

2. Use the shared local Docker files:

- `.env.local`
- `settings.local.json`
- `docker-compose.local.yml`

These are the local-only config files for the Docker development path.

3. Start local Docker:

```bash
docker compose --env-file .env.local -f docker-compose.yml -f docker-compose.local.yml up --build -d
```

4. Open:

- `http://localhost:3000`

5. Stop when finished:

```bash
docker compose --env-file .env.local -f docker-compose.yml -f docker-compose.local.yml down
```

This path is the best default for:

- desktop browser testing on the same machine,
- local data/content verification,
- stable parity with the bundled deploy runtime.

## Advanced Local Path: Windows LAN HTTPS for Phones / Speech Recognition

Use this only when another device on your LAN must open MoFaCTS directly and you need browser microphone access there. Browser speech recognition requires a secure context, so plain `http://<LAN-IP>:3000` is not enough for phone SR.

Current advanced setup:

- external phone URL: `https://<your-windows-ip>:3000`
- Caddy terminates HTTPS on port `3000`
- Docker app stays behind it on local port `3100`

### When to use this

- iPhone or Android testing
- speech-recognition lessons from another device
- HTTPS-only browser feature testing

### Files used by the LAN HTTPS path

From `mofacts/svelte-app/mofacts/.deploy`:

- `.env.local`
- `settings.local.json`
- `docker-compose.local.yml`
- `Caddyfile.local`
- `start-lan-https.ps1`
- `stop-lan-https.ps1`

### Start the LAN HTTPS path

```powershell
powershell -ExecutionPolicy Bypass -File .\start-lan-https.ps1
```

Open from another device:

- `https://<your-windows-ip>:3000`

### Stop the LAN HTTPS path

```powershell
powershell -ExecutionPolicy Bypass -File .\stop-lan-https.ps1
```

### Certificate trust requirement

To make phones trust the HTTPS endpoint, install and trust Caddy's local root certificate:

- `C:\Users\<your-user>\AppData\Roaming\Caddy\pki\authorities\local\root.crt`

For iPhone:

1. Copy `root.crt` to the phone.
2. Install the profile.
3. Go to `Settings > General > About > Certificate Trust Settings`.
4. Enable full trust for that certificate.

Without this trust step:

- the phone may show certificate warnings,
- secure microphone access may still fail,
- speech recognition may appear unavailable even though the app loads.

## Native Meteor Path (Optional / Advanced)

Keep this for code-level experimentation only. If you use it, start from `mofacts/svelte-app/mofacts`:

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
cp example.settings.json settings.json
```

Do not commit `settings.json`.

4. Start app:

```bash
meteor run --settings settings.json
```

5. Open:

- `http://localhost:3000`

## Baseline Checks

From `mofacts/svelte-app/mofacts`:

```bash
npm run lint
npm run test:ci
```

The lint command may report pre-existing issues; focus on new issues from your change.

## First Safe Change Workflow

```bash
git checkout -b docs/first-change
# edit files
git add -A
git commit -m "docs: improve contributor setup wording"
```

Pre-commit hooks run staged linting and secret checks.

## Common Local Issues

### Meteor command not found

Meteor is not installed or not on PATH.

### Wrong Node version

Use Node 22 before install/run.

### App starts but behavior is odd

```bash
rm -rf .meteor/local
meteor run --settings settings.json
```

### Docker vs native confusion

For most local testing, prefer the Docker local path above. Use the native Meteor path only when you specifically need to debug the Meteor development workflow itself.

## See Also

- [Developer Documentation Map](Developer-Documentation-Map)
- [Developer Architecture](Developer-Architecture)
- [Settings.json Reference](Settings-json-Reference)
- [Remote Install](Remote-Install)
- [Troubleshooting](Troubleshooting)

