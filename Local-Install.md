# Local Install (Development)

**Last Updated:** 2026-03-04 | **For:** Developers and local testing | **Version:** Current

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

- Node.js `22.x`
- npm `10.x`
- Meteor `3.4`
- Git

Optional:

- Docker Desktop

## Setup Steps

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

The lint command may report pre-existing legacy issues; focus on new issues from your change.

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

For coding, prefer native `meteor run`. Use Docker only for deployment-parity checks.

## Optional: Local Docker Run

```bash
cd .deploy
cp .env.example .env
docker compose up -d
```

If you use Docker locally, validate:
- app responds on local URL,
- Mongo is healthy,
- `/health` endpoint returns success.

## See Also

- [Developer Documentation Map](Developer-Documentation-Map)
- [Developer Architecture](Developer-Architecture)
- [Settings.json Reference](Settings-json-Reference)
- [Remote Install](Remote-Install)
- [Troubleshooting](Troubleshooting)

