# Settings.json Reference

**Last Updated:** 2026-02-15 | **For:** Administrators and developers

This page describes runtime `settings.json` used by Meteor/MoFaCTS.

Primary source files:

- `svelte-app/mofacts/example.settings.json`
- `svelte-app/mofacts/server/methods.js`
- `svelte-app/mofacts/server/siteConfig.js`

## Where `settings.json` Is Used

In Docker deployments, `settings.json` is mounted into the app container and loaded by environment configuration.

Relevant deployment files:

- `svelte-app/mofacts/.deploy/docker-compose.yml`
- `svelte-app/mofacts/.deploy/.env.example`

## Quick Start

1. Copy example file:

```bash
cd mofacts/svelte-app/mofacts
cp example.settings.json settings.json
```

2. Fill required values.
3. Keep `settings.json` private (never commit it).
4. For Docker deploys, place server copy at `/mofactsAssets/settings.json` (or your configured `METEOR_SETTINGS_PATH`).
5. In Compose, `METEOR_SETTINGS_PATH` is operator-facing and is forwarded into the app as `METEOR_SETTINGS_WORKAROUND` (`METEOR_SETTINGS_WORKAROUND: '${METEOR_SETTINGS_PATH:-/mofactsAssets/settings.json}'`).

## Top-Level Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `owner` | string | Yes | Primary admin identity used during startup role logic and mail contexts. |
| `ROOT_URL` | string (URL) | Yes | Public base URL for deployment. |
| `encryptionKey` | string | Yes | Server-side encryption key for sensitive stored values. |
| `prod` | boolean | Yes | Production mode flag for runtime behavior/logging. |
| `initRoles` | object | Yes | Startup role assignment lists. |
| `MAIL_URL` | string | Yes (for password reset mail) | SMTP URL for email sending. |
| `public` | object | Yes | Client-visible settings (`Meteor.settings.public`). |
| `google` | object | Optional | Google OAuth credentials. |
| `microsoft` | object | Optional | Microsoft OAuth credentials. |

## `initRoles` Object

| Field | Type | Required | Description |
|---|---|---|---|
| `initRoles.admins` | string[] | Yes | Emails/usernames granted admin role. |
| `initRoles.teachers` | string[] | Yes | Emails/usernames granted teacher role. |

## `public` Object (Client-Visible)

Everything in `public` is readable by clients.

| Field | Type | Required | Description |
|---|---|---|---|
| `public.forceSSL` | boolean | Recommended | Redirect HTTP to HTTPS on client startup. |
| `public.admin` | string | Recommended | Contact/admin email shown in UI. |
| `public.enableDeleteAllButton` | boolean | Optional | Enables destructive admin UI deletion button. |
| `public.testLogin` | boolean | Optional | Development-only login behavior. |

## OAuth Objects

### `google`

- `google.clientId` (required if enabled)
- `google.secret` (required if enabled)

### `microsoft`

- `microsoft.clientId` (required if enabled)
- `microsoft.secret` (required if enabled)

## Minimal Production Template

```json
{
  "owner": "admin@yourdomain.edu",
  "ROOT_URL": "https://mofacts.yourdomain.edu",
  "encryptionKey": "REPLACE_WITH_RANDOM_BASE64",
  "prod": true,
  "initRoles": {
    "admins": ["admin@yourdomain.edu"],
    "teachers": []
  },
  "MAIL_URL": "smtp://user:password@mailhost:587",
  "public": {
    "forceSSL": true,
    "admin": "admin@yourdomain.edu",
    "enableDeleteAllButton": false,
    "testLogin": false
  }
}
```

## Validation Checklist

1. `ROOT_URL` exactly matches deployed HTTPS domain.
2. `public.forceSSL` is `true` in production.
3. `owner` and `initRoles.admins` refer to real accounts/emails.
4. `encryptionKey` is high entropy and documented for disaster recovery.
5. `MAIL_URL` tested (password reset email succeeds).
6. `settings.json` is excluded from git and restricted by filesystem permissions.

## Common Mistakes

- Mismatch between `ROOT_URL` in `.env` and `settings.json`.
- Invalid SMTP URL encoding (special characters in password not URL-encoded).
- Changing `encryptionKey` after data has already been encrypted.
- Putting secrets under `public` (client-visible).

## See Also

- [Getting Started: Installation](Getting-Started-Installation)
- [Local Install](Local-Install)
- [Remote Install](Remote-Install)
- [Developer Data Model](Developer-Data-Model)
- [Troubleshooting](Troubleshooting)
