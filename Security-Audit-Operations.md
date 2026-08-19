# Security Audit Operations

**Last Updated:** 2026-08-19 | **For:** Production administrators and security reviewers | **Level:** Advanced

MoFaCTS runs a periodic, observation-only confidentiality and account-compromise audit of `https://mofacts.optimallearning.org`. A red report is evidence for remediation. It does not stop services, change Caddy or UFW, block traffic, deploy code, or affect real accounts.

The audit is deliberately separate from the application and its deployment process. MoFaCTS has no report-ingestion endpoint, audit database collection, audit administrator page, ingestion secret, or required source-revision build setting.

## What runs

- Daily at 06:00 UTC: external network and internal host exposure controls.
- Monday at 06:00 UTC: all four sections, adding authentication and repository/image controls.
- Manual Actions runs: `exposure` or `full`.

The external runner resolves every A/AAAA address, scans public TCP and selected UDP ports, validates redirects, certificates, TLS protocols/ciphers, WebSockets, and security headers. The forced host command checks sockets, Docker publications, UFW, Caddy routes, MongoDB, Redis, the running image digest, and Sidecar bindings. Full runs add deterministic Playwright/DDP tests with synthetic accounts and source/dependency/image checks.

The report's source revision identifies the audit workflow checkout. It does not claim that production was deployed from a clean working tree.

The Sidecar is not part of scheduled execution. It remains available only for manual investigation with synthetic credentials, with ports 8931 and 8932 bound to `127.0.0.1`.

## Reports

Every run creates a bounded, sanitized canonical JSON report. The runner encrypts it with RSA-OAEP-SHA256 and AES-256-GCM, uploads only the encrypted envelope as a 90-day Actions artifact, and deletes the plaintext and raw scanner output.

- A `FAIL` is a security finding. It does not make production unavailable and does not fail the workflow.
- An `ERROR` means authoritative evidence could not be obtained. The encrypted report is uploaded, then the workflow fails so the execution problem is visible.
- Workflow logs contain only generic messages and encrypted-artifact metadata.

Download the artifact from its Actions run. From `C:\dev\MoFaCTS\mofacts`, decrypt it into a new file with the operator-held private key:

```powershell
node scripts/security-audit/decrypt-report.mjs C:\path\report.encrypted.json C:\path\report.json C:\secure\mofacts-security-audit-private.pem
```

The decryptor authenticates the ciphertext and verifies the report's canonical SHA-256. Delete plaintext copies after review.

## Protected setup

The protected GitHub environment `production-security-audit` contains only the dedicated audit SSH host/user/key and known-hosts line, synthetic-account fixture JSON, and dedicated IMAPS password. `AUDIT_REPORT_ENCRYPTION_PUBLIC_KEY` is a protected environment variable containing the RSA public key; it is not secret.

The matching private key stays only with authorized operators. It must not be stored in GitHub, MoFaCTS settings, the production host, or source control. Generate a 3072-bit pair with:

```powershell
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:3072 -out mofacts-security-audit-private.pem
openssl pkey -in mofacts-security-audit-private.pem -pubout -out mofacts-security-audit-public.pem
```

On the host, install `deploy/security-audit/host-exposure-audit.sh` as a root-owned forced command and `security-audit.conf.example` as `/etc/mofacts/security-audit.conf` with `root:root` ownership and mode `0600`. Configure exact management CIDRs and current service/container identities. The SSH key must permit no shell, PTY, forwarding, agent forwarding, X11 forwarding, or arguments.

The complete setup and configuration inventory are in the repository's [periodic audit deployment guide](https://github.com/memphis-iis/mofacts/blob/main/docs/deployment/security-audit.md).

## Synthetic fixtures

Use a dedicated empty tenant containing two learners, two teachers, a synthetic audit administrator, reset, expiry, and lockout identities plus an existing incomplete passwordless-study participant. Provide only minimum synthetic course, history, dashboard, experiment, settings, route, and export state. Add recognizable canaries to synthetic records so cross-user leakage can be detected without retaining raw payloads.

Use a dedicated IMAPS mailbox for reset links. Retain the prior run's message long enough to test token expiry. Brute-force probes run last and may affect only the lockout canary and unique synthetic throttle identifiers.

## First run

Run the first manual `full` audit only after the forced host command, UFW management CIDRs, encryption public key, mailbox, and fixtures are installed. Expected initial findings may include anonymous login-token issuance for an existing passwordless participant, unauthenticated Redis, missing HSTS or CSP, session lifetime above 30 days, and authentication paths logging personal identifiers.

Do not change those systems while interpreting the report. Open separately scoped remediation work, verify it, and let the next scheduled report record the result.
