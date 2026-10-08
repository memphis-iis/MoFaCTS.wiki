# Settings.json Reference

**Last Updated:** 2026-09-04 | **For:** Administrators and developers

This page describes runtime `settings.json` used by Meteor/MoFaCTS.

Primary implementation files:

- `mofacts/server/startup/meteorSettingsWorkaround.ts`

## Where `settings.json` Is Used

In Docker deployments, `settings.json` is baked into the app image and loaded by environment configuration.

Relevant deployment files:

- `deploy/docker-compose.yml`
- `deploy/docker/entrypoint.sh`

## Quick Start

1. Create the private deployment settings file:

```bash
cd mofacts/deploy
# Create settings.json with the required fields below.
# Do not commit this file.
```

2. Fill required values.
3. Keep `deploy/settings.json` private (never commit secrets).
4. Default runtime settings path is `/app/settings.json`.
5. To override runtime settings file, set `METEOR_SETTINGS_PATH`; app reads it via `METEOR_SETTINGS_WORKAROUND`.

## Top-Level Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `owner` | string | Yes | Primary admin identity used during startup role logic and mail contexts. |
| `ROOT_URL` | string (URL) | Yes | Public base URL for deployment. |
| `encryptionKey` | string | Yes | Server-side encryption key for sensitive stored values. |
| `prod` | boolean | Yes | Production mode flag for runtime behavior/logging. |
| `enableEmail` | boolean | Yes | Enables outbound email behavior. |
| `mturkSandbox` | unused | No | Retired setting accepted in old settings files; has no runtime effect. |
| `auth` | object | Yes | Auth policy object. Must include `auth.allowPublicSignup`, `auth.requireEmailVerification`, `auth.enableBreachedPasswordScreening`, and `auth.argon2Enabled` booleans. |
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

## `auth` Object

| Field | Type | Required | Description |
|---|---|---|---|
| `auth.allowPublicSignup` | boolean | Yes | Controls visibility/availability of public native signup. No implicit default is used; missing value is a startup/runtime config error. |
| `auth.requireEmailVerification` | boolean | Yes | If `true`, normal password accounts receive verification email links and cannot sign in until their email is verified. |
| `auth.enableBreachedPasswordScreening` | boolean | Yes | If `true`, password signup and reset flows screen passwords against the HIBP Pwned Passwords range API and fail closed if screening cannot complete. |
| `auth.argon2Enabled` | boolean | Yes | Explicitly selects the Meteor Accounts password-hash runtime. `false` keeps the legacy bcrypt runtime; `true` enables Meteor's Argon2 path for new/refreshed password hashes. Roll out only after checking runtime memory/CPU budget. |

## `public` Object (Client-Visible)

Everything in `public` is readable by clients.

| Field | Type | Required | Description |
|---|---|---|---|
| `public.systemName` | string | Recommended | Initial product/system name used to create the deployment Brand Profile on first startup. After initialization, the published Brand Profile owns runtime identity. |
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
  "enableEmail": true,
  "mturkSandbox": false,
  "auth": {
    "allowPublicSignup": false,
    "requireEmailVerification": true,
    "enableBreachedPasswordScreening": true,
    "argon2Enabled": false
  },
  "initRoles": {
    "admins": ["admin@yourdomain.edu"],
    "teachers": []
  },
  "MAIL_URL": "smtp://user:password@mailhost:587",
  "public": {
    "systemName": "Research Learning Lab",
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
6. Verification email delivery succeeds for a test signup.
7. Breached-password screening can reach the HIBP range API from the deployment network.
8. `auth.argon2Enabled` is an intentional choice for this deployment and matches capacity planning.
9. `deploy/settings.json` is excluded from git and restricted by filesystem permissions.
10. The administrator has completed and published **Theme → Branding and Landing Page** before the deployment URL is shared.

## Auth Notes

### Password Hashing

- MoFaCTS uses Meteor `accounts-password` for password hashing.
- Native password signup and reset currently require a minimum length of 8 characters.
- The runtime is explicitly configured with `auth.argon2Enabled`.
- `false` means bcrypt compatibility mode.
- `true` means Meteor's Argon2 path for newly created/refreshed password hashes.
- Safe rollout plan:
  1. enable Argon2 first in staging
  2. validate login/reset latency and memory usage
  3. deploy with `auth.argon2Enabled: true`
  4. allow successful password logins/resets to migrate active users forward over time

### Abuse Protection

- MoFaCTS enforces layered auth throttles:
  - Meteor DDP connection-level limits
  - server-side IP + identifier throttles for signup, password reset, verification resend, and password login
  - soft lockouts for repeated password-login failures

### MFA-Ready State

- The app remains password-only today.
- User records now carry `authState` metadata and sessions carry `loginParams.authSessionState`.
- These fields are intentionally shaped to support later MFA/step-up flows without changing current user behavior.

## Common Mistakes

- Mismatch between `ROOT_URL` in `.env` and `deploy/settings.json`.
- Invalid SMTP URL encoding (special characters in password not URL-encoded).
- Changing `encryptionKey` after data has already been encrypted.
- Putting secrets under `public` (client-visible).

## See Also

- [Deployment Guide](Deployment-Guide.md)
- [Local Install](Local-Install)
- [Remote Install](Remote-Install)
- [Developer Reference Guide](Developer-Reference-Guide)
- [Troubleshooting](Troubleshooting)
