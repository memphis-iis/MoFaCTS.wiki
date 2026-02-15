# Troubleshooting

**Last Updated:** 2026-02-15 | **Scope:** Students, teachers, administrators, and developers

This is the canonical troubleshooting page for the wiki.  
Other guides link here instead of duplicating error lists.

---

## Quick Triage (Always Start Here)

1. Check running containers:
   ```bash
   docker ps
   ```
2. Check MoFaCTS logs:
   ```bash
   docker logs mofacts --tail 100
   ```
3. Check MongoDB logs:
   ```bash
   docker logs mongodb --tail 100
   ```
4. Confirm app URL is reachable:
   - local: `http://localhost:3000`
   - production: your HTTPS domain

---

## Installation and Deployment

### Container will not start

Common causes:

- port conflict (`3000` already in use)
- invalid or missing `settings.json`
- not enough RAM

Checks:

```bash
docker logs mofacts --tail 200
```

If modules look stale or missing:

```bash
docker compose build --no-cache
docker compose up -d
```

### Cannot connect to database

```bash
docker restart mongodb
docker logs mongodb --tail 200
```

Then verify your Mongo credentials and connection string in deploy config.

### `502 Bad Gateway` on production

Check:

1. MoFaCTS container is running
2. reverse proxy (Apache/Nginx/Caddy) is running
3. proxy target is `127.0.0.1:3000` (or your configured app port)
4. firewall/security group allows expected traffic

Deployment runbook:

- [Getting Started: Installation](Getting-Started-Installation)
- [Remote Install](Remote-Install)
- [Build from Source](Building-Mofacts-using-Docker-Compose)

---

## Runtime and Module Errors

### `"Cannot find module ..."`

Usually an image/dependency mismatch.

```bash
docker compose build --no-cache
docker compose up -d
```

Also confirm you are using the expected branch/tag/image.

### Container keeps restarting

1. Inspect logs:
   ```bash
   docker logs mofacts --tail 200
   ```
2. Check memory allocation (minimum 3GB for Mini).
3. Validate `settings.json` syntax and required keys.
4. Confirm Mongo is healthy and reachable.

---

## Content Upload and Lesson Configuration

### TDF package upload fails

Common causes:

- ZIP missing required files
- `stimulusfile` name in TDF does not match actual stimulus file
- invalid JSON syntax
- invalid filenames or unsupported file layout

### Lesson does not appear for students

Check:

- `userselect` is `"true"` in TDF `setspec`
- upload actually succeeded
- students are in the correct class/section context

### Questions render incorrectly

Check:

- valid JSON in stimulus file
- correct response fields are present and spelled correctly
- media filenames in stimulus entries match uploaded assets

Content docs:

- [Quick Start: Content Creation](Quick-Start-Content-Creation)
- [Content Creation and Posting](Content-Creation-and-Posting)
- [Stimulus Files](Stimulus-files-(content))

---

## Audio and Speech

### Speech recognition does not work

Check:

1. `speechAPIKey` configured
2. `audioInputEnabled` is `"true"`
3. browser microphone permission granted
4. HTTPS in production (required for microphone APIs)
5. compatible browser (Chrome/Edge preferred)

### Text-to-speech does not work

Check:

1. `enableAudioPromptAndFeedback` is `"true"`
2. `audioPromptMode` is not `"silent"`
3. `textToSpeechAPIKey` is valid (or browser fallback available)
4. configured voice IDs are valid

Audio reference:

- [Audio and Speech Settings](Audio-and-Speech-Settings)

---

## Login, Accounts, and Access

### Students cannot log in

Check:

1. account exists
2. correct URL
3. server is running
4. authentication-related errors in server logs

### Progress not updating

Check:

- internet connectivity
- refresh browser session
- verify server logs for write errors

---

## When to Escalate

If the issue persists, file a GitHub issue with:

1. exact error message
2. timestamp
3. environment (local/prod, OS, browser)
4. relevant log excerpt (`mofacts` and `mongodb`)
5. steps to reproduce

Issue tracker:

- [GitHub Issues](https://github.com/memphis-iis/mofacts/issues)
