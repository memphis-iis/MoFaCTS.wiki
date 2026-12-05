# Settings.json Reference


Use this reference to prepare the private runtime settings for your MoFaCTS deployment and interpret its configuration checks.

The application checks required Meteor settings on startup. The administrator's [deployment readiness check](Admin-Reference#deployment-readiness) also checks formats, placeholder values, and deployment dependencies.

## Where settings are used

Compose mounts the private host file named by `METEOR_SETTINGS_HOST_PATH` read-only at `/run/mofacts/settings.json`. The container entrypoint reads `METEOR_SETTINGS_FILE` and supplies its JSON to Meteor. Settings and credentials are not baked into the image. The local Compose watcher uses the private path configured in `.env.local`; see [Local Install](Local-Install#private-local-configuration).

Update older env files that use `METEOR_SETTINGS_PATH` to the current `METEOR_SETTINGS_HOST_PATH` setting.

## Quick Start

1. Work from the repository's root `deploy/` directory.
2. Copy the appropriate `settings.local.example.json` or `settings.self-hosted.example.json` to a private file and replace placeholders.
3. Set `METEOR_SETTINGS_HOST_PATH` in the matching private env file. Keep the file and its encryption key available for recovery.
4. Match settings `ROOT_URL` to the env file and deployed endpoint. Required authentication settings must be explicit booleans.
5. Use the deployment readiness checks before opening the site to users. Template JSON is authoring material, not a verified working configuration.

## Top-Level Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `owner` | email string | Yes | Primary administrator email. Include it in `initRoles.admins`. |
| `ROOT_URL` | string | Yes | HTTP or HTTPS base URL. The readiness check compares it with the environment's `ROOT_URL` after removing a trailing slash. Use the public HTTPS URL in production. |
| `encryptionKey` | string | Yes | Server encryption key. Use a high-entropy value of at least 32 characters to satisfy deployment readiness. Preserve it for recovery of stored credentials. |
| `prod` | boolean | Optional | Application production-mode setting. It supplies the default for application mail when `enableEmail` is omitted. |
| `enableEmail` | boolean | Optional | Enables application mail, including password reset and assignment notices. See [Email and account recovery](#email-and-account-recovery) for verification mail. |
| `mturkSandbox` | unused | No | Retired setting accepted in old settings files; has no runtime effect. |
| `auth` | object | Yes | Auth policy. See the required fields below. |
| `initRoles` | object | Yes | Startup role assignment lists. |
| `MAIL_URL` | string | When email is enabled | SMTP connection URL. The readiness check requires `smtp:` or `smtps:` and a host. Supply working mail configuration when requiring account verification. |
| `emailFrom` | string | When email is enabled | Sender address. A display name with an address in angle brackets is accepted. |
| `emailReplyTo` | email string | Optional | Reply address when outgoing mail is enabled. |
| `public` | object | Yes | Client-visible settings (`Meteor.settings.public`), including the required account storage choice. |
| `google` | object | Optional | Google OAuth credentials. |
| `microsoft` | object | Optional | Microsoft OAuth credentials. |

## `initRoles` Object

| Field | Type | Required | Description |
|---|---|---|---|
| `initRoles.admins` | email string[] | Yes | Startup requires at least one entry. Deployment readiness checks each email and requires the configured `owner` among them. |
| `initRoles.teachers` | string[] | Optional | Account identities used to grant the teacher role. These configured grants are enforced independently of interactive role changes. |

Use [User Admin](Admin-Reference#user-admin) to review an account and remove a role after changing its deployment grant.

## `auth` Object

| Field | Type | Required | Description |
|---|---|---|---|
| `auth.allowPublicSignup` | boolean | Yes | Controls visibility/availability of public native signup. No implicit default is used; missing value is a startup/runtime config error. |
| `auth.requireEmailVerification` | boolean | Yes | Requires verified email for ordinary password sign-in. Signup and verification resend use the [verification mail path](#email-and-account-recovery). |
| `auth.argon2Enabled` | boolean | Yes | Selects the [native password hash](#password-hashing). |

Existing templates may include `auth.enableBreachedPasswordScreening`. The current signup and reset paths do not use that setting.

## `public` Object (Client-Visible)

Everything in `public` is readable by clients.

The interface locale is selected in this order.

1. A current tab preference or the learner's saved `profile.uiLocale`.
2. The learner's `profile.institutionLocale` or `public.institutionLocale`.
3. The deployment's `public.uiLocale`.
4. The first supported browser preference when `public.allowBrowserUiLocale` is `true`.
5. English when no preference applies.

An unsupported value at the selected explicit scope causes an error. An enabled, nonempty browser language list with no supported value also causes an error. This setting controls platform labels. Use the authored lesson and [speech language settings](Audio-and-Speech-Settings) for content and responses. The locale catalog and review status live in `mofacts/common/lib/interfaceLocales.ts`.

| Field | Type | Required | Description |
|---|---|---|---|
| `public.systemName` | string | Recommended | Initial product/system name used to create the deployment Brand Profile on first startup. After initialization, the published Brand Profile owns runtime identity. |
| `public.forceSSL` | boolean | Recommended | Redirects to HTTPS on client startup. The reverse proxy still owns HTTPS configuration. |
| `public.admin` | string | Optional | Help contact shown when configured. |
| `public.packages.accounts.clientStorage` | string | Yes | Must be `"session"`; authentication is per browser tab. |

## OAuth Objects

Set the credentials in private settings. The readiness check requires both credentials if the provider object has `enabled: true` or contains either credential field. The OAuth startup configuration uses the credentials directly. The ordinary sign-in page shows Google and Microsoft controls independently of that configuration, so confirm the intended sign-in path as part of deployment readiness. [Account sign-in](Student-Overview#sign-in)

### `google`

- `google.clientId` (required if enabled)
- `google.secret` (required if enabled)

### `microsoft`

- `microsoft.clientId` (required if enabled)
- `microsoft.secret` (required if enabled)

### University of Memphis SAML

Set `saml.memphis.enabled` to `true` only for a deployment configured with the university's identity provider. Readiness expects HTTPS values for `metadataUrl`, `issuer`, and `callbackUrl`, plus an application signing certificate and private key. Supply those as `publicCert` and `privateKey` or as their respective `publicCertPath` and `privateKeyPath` files inside the container. The runtime can also resolve identity-provider settings from an explicit `entryPoint` and `idpCert` or `idpCertPath`.

## Service settings

The [deployment runtime contract](Deployment-Guide#runtime-contract) specifies the database name and replica set and explains the required container services. The Mongo connection uses environment settings. When either `openCore.requireRedis` or `MOFACTS_REQUIRE_REDIS` enables Redis, readiness requires an authenticated Redis URL. `REDIS_URL` takes precedence over `openCore.redisUrl`.

For asset paths, see [deployment configuration](Deployment-Guide#prepare-configuration).

### Backup settings

The following fields are under `openCore.backups`. The application backup service writes to local filesystem storage. The deployment mounts `MOFACTS_BACKUP_HOST_PATH` from the host at `/backups` in the container. [Create, verify, and restore backup archives](Admin-Reference#backup-archives)

| Field | Type and default | Effect |
| --- | --- | --- |
| `enabled` | Boolean, `true` | Enables in-app backup creation and restore. |
| `backend` | String, `"local"` | Use `"local"`. Readiness and archive operations reject `"s3"`. |
| `localBackupPath` | String, empty | Directory inside the container. If empty, use `MOFACTS_BACKUP_LOCAL_PATH`, then `/backups`. |
| `includeSettings` | Boolean, `true` | Include the settings file identified by `METEOR_SETTINGS_FILE` when readable. |
| `includeEnvironmentFile` | Boolean, `true` | Include the environment file identified by `MOFACTS_ENV_FILE_PATH`, or `/run/mofacts/env.self-hosted` by default, when readable. |
| `includeKeyMaterial` | Boolean, `true` | Include files found in `/mofactsAssets_override`. |
| `includeLocalAssetFiles` | Boolean, `false` | Include dynamic assets when the application uses local asset storage. Check the archive manifest for the result. |
| `requirePreRestoreBackup` | Boolean, `true` | Create a fresh application archive before restore. |
| `maxRetainedBackups` | Positive integer, `10` | Exposed in configuration status. Current archive operations do not prune backups based on this value. |

### Video catalog credentials

Set `private.sparcVideoCatalog.youtubeApiKey` and `private.sparcVideoCatalog.supadataApiKey` to nonblank credentials in private Meteor settings to use the administrator's [video catalog builder](Admin-Reference#preparing-a-video-catalog). The builder also uses the applicable OpenRouter configuration for selecting passages and making embeddings. Viewing prepared passages uses the saved video reference and the lesson's normal player.

## Production Template

Replace all sample identities, URLs, mail credentials, and the encryption-key placeholder. Use deployment readiness to validate the completed settings and functional checks to verify the services.

```json
{
  "owner": "admin@yourdomain.edu",
  "ROOT_URL": "https://mofacts.yourdomain.edu",
  "encryptionKey": "REPLACE_WITH_A_RANDOM_SECRET_AT_LEAST_32_CHARACTERS",
  "prod": true,
  "enableEmail": true,
  "auth": {
    "allowPublicSignup": false,
    "requireEmailVerification": true,
    "argon2Enabled": false
  },
  "initRoles": {
    "admins": ["admin@yourdomain.edu"],
    "teachers": []
  },
  "MAIL_URL": "smtp://user:password@mailhost:587",
  "emailFrom": "MoFaCTS <no-reply@yourdomain.edu>",
  "public": {
    "systemName": "Research Learning Lab",
    "forceSSL": true,
    "admin": "admin@yourdomain.edu",
    "packages": { "accounts": { "clientStorage": "session" } }
  }
}
```

## Validation Checklist

1. `ROOT_URL` exactly matches deployed HTTPS domain.
2. `public.forceSSL` is `true` in production.
3. `owner` and `initRoles.admins` refer to real accounts/emails.
4. `encryptionKey` is high entropy and documented for disaster recovery.
5. `MAIL_URL` tested (password reset email succeeds).
6. If signup and verification are enabled, verification email delivery succeeds for a test signup. If signup is disabled, verify the intended account provisioning and verification flow.
7. `auth.argon2Enabled` matches the deployment's capacity plan.
8. The private settings file selected by `METEOR_SETTINGS_HOST_PATH` is excluded from git and restricted by filesystem permissions.
9. The administrator has completed and published **Theme → Branding and Landing Page** before the deployment URL is shared.

## Auth Notes

### Email and account recovery

For password reset mail, configure application mail and test delivery to a disposable account. Account verification uses Meteor's verification mail path. If `auth.requireEmailVerification` is enabled, configure working SMTP and verify that a native signup can receive the verification message and sign in. An account created while mail is unavailable may require a new verification message after mail service is restored.

### Password Hashing

MoFaCTS uses Meteor `accounts-password`. Set `auth.argon2Enabled` to `false` for bcrypt or to `true` for Argon2id on newly created and refreshed password hashes. The runtime still verifies compatible existing hashes. Native password signup and reset require at least eight characters.

Before changing the hash setting, check login and reset latency and memory use on a nonproduction deployment. Under Argon2id, successful password logins and password resets can upgrade existing passwords using Meteor's runtime. Verify this against `packages/accounts-password/password_server.js` in the official Meteor release selected by `mofacts/.meteor/release`; an older release's line numbers are not the current runtime contract.

### Abuse Protection

- MoFaCTS enforces layered auth throttles:
  - Meteor DDP connection-level limits
  - server-side IP + identifier throttles for signup, password reset, verification resend, and password login
  - soft lockouts for repeated password-login failures

### Session metadata

Ordinary user records can carry `authState` and persist the session description in `loginParams.authSessionState`. The current session builder records single-factor assurance.

## Common Mistakes

- Mismatch between `ROOT_URL` in the active private env file and its mounted settings file.
- Invalid SMTP URL encoding (special characters in password not URL-encoded).
- Changing `encryptionKey` after data has already been encrypted.
- Putting secrets under `public` (client-visible).

## See Also

- [Deployment Guide](Deployment-Guide.md)
- [Local Install](Local-Install)
- [Remote Install](Remote-Install)
- [Developer Reference Guide](Developer-Reference-Guide)
- [Troubleshooting](Troubleshooting)
