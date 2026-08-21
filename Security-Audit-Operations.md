# Security Audit Operations

**Last Updated:** 2026-08-19 | **For:** Production administrators and security reviewers | **Level:** Advanced

MoFaCTS runs a periodic, observation-only confidentiality and account-compromise audit of `https://mofacts.optimallearning.org`. A red report is evidence for remediation. It does not stop services, change the reverse proxy or UFW, block traffic, deploy code, or affect real accounts.

The scanners are separate from application deployment, but their sanitized reports are delivered to MoFaCTS through one authenticated ingestion endpoint. Administrators review them at `/admin/security-audits`. The audit still has no authority to deploy, reconfigure, block, or remediate production.

## What runs

- Daily at 06:00 UTC: external network and internal host exposure controls.
- Monday at 06:00 UTC: all four sections, adding authentication and repository/image controls.
- Manual Actions runs: `exposure` or `full`.

The external runner resolves every A/AAAA address, scans public TCP and selected UDP ports, validates redirects, certificates, TLS protocols/ciphers, WebSockets, and security headers. An exact UDP `open` result fails, only complete `closed` results pass, and `open|filtered` or incomplete evidence is an `ERROR`. TLS review evaluates enumerated cipher entries rather than matching normal `compressors: NULL` output. The forced host command checks sockets, Docker publications, UFW, the active Apache HTTPS virtual host and upstreams, MongoDB, Redis, the running image digest, and Sidecar bindings. Full runs add deterministic Playwright/DDP tests with synthetic accounts and source/dependency/image checks. Authorization failures use stable semantic probe IDs, and passwordless containment reports each sealed-target boundary separately; anonymous resume-token issuance is expected to pass.

The report's source revision identifies the audit workflow checkout. It does not claim that production was deployed from a clean working tree.

The Sidecar is not part of scheduled execution. It remains available only for manual investigation with synthetic credentials, with ports 8931 and 8932 bound to `127.0.0.1`.

## Reports

Every run creates a bounded, sanitized canonical JSON report. The runner stores it in MoFaCTS and also encrypts it with RSA-OAEP-SHA256 and AES-256-GCM as a 90-day recovery artifact. Plaintext and raw scanner output are deleted from the runner.

- A `FAIL` is a security finding. It does not make production unavailable and does not fail the workflow.
- An `ERROR` means authoritative evidence could not be obtained. The report is stored and the encrypted copy is uploaded, then the workflow fails so the execution problem is visible.
- Failure to store the report makes the workflow fail.
- Workflow logs contain only generic messages and encrypted-artifact metadata.

The admin page receives only report summaries. Full findings are available through five-minute, single-use JSON and escaped HTML downloads. Reports expire automatically after 90 days. Exposure reports show a stale warning after 36 hours; full reports show one after eight days.

Download the artifact from its Actions run. From `C:\dev\MoFaCTS\mofacts`, decrypt it into a new file with the operator-held private key:

```powershell
node scripts/security-audit/decrypt-report.mjs C:\path\report.encrypted.json C:\path\report.json C:\secure\mofacts-security-audit-private.pem
```

The decryptor authenticates the ciphertext and verifies the report's canonical SHA-256. Delete plaintext copies after review.

## Protected setup

The protected GitHub environment `production-security-audit` contains the dedicated audit SSH host/user/key and known-hosts line, synthetic-account fixture JSON, dedicated IMAPS password, and `AUDIT_REPORT_INGEST_SECRET`. The production application receives the same value as `MOFACTS_SECURITY_AUDIT_INGEST_SECRET`. `AUDIT_REPORT_ENCRYPTION_PUBLIC_KEY` is a protected environment variable containing the RSA public key; it is not secret.

The matching private key stays only with authorized operators. It must not be stored in GitHub, MoFaCTS settings, the production host, or source control. Generate a 3072-bit pair with:

```powershell
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:3072 -out mofacts-security-audit-private.pem
openssl pkey -in mofacts-security-audit-private.pem -pubout -out mofacts-security-audit-public.pem
openssl rand -base64 48
```

On the host, install `deploy/security-audit/host-exposure-audit.sh` as a root-owned forced command and `security-audit.conf.example` as `/etc/mofacts/security-audit.conf` with `root:root` ownership and mode `0600`. Configure exact management CIDRs and current service/container identities. The SSH key must permit no shell, PTY, forwarding, agent forwarding, X11 forwarding, or arguments.

The complete setup and configuration inventory are in the repository's [periodic audit deployment guide](https://github.com/memphis-iis/mofacts/blob/main/docs/deployment/security-audit.md).

## Synthetic fixtures

Use a dedicated empty tenant containing two learners, two teachers, a synthetic audit administrator, reset, expiry, and lockout identities plus an existing incomplete passwordless-study participant. Provide only minimum synthetic course, history, dashboard, experiment, settings, route, and export state. Add recognizable canaries to synthetic records so cross-user leakage can be detected without retaining raw payloads.

Use a dedicated IMAPS mailbox for reset links. Retain the prior run's message long enough to test token expiry. Failed authorization probes appear under deterministic non-secret category-and-position IDs; reset-token and throttle failures use fixed subprobe IDs. Evidence is bounded and never includes fixture arguments, identities, tokens, or response bodies. Brute-force probes run last and may affect only the lockout canary and unique synthetic throttle identifiers.

## First run

Run the first manual `full` audit only after the forced host command, UFW management CIDRs, encryption public key, matching ingestion key, mailbox, and fixtures are installed. Passwordless experiment sessions are expected to receive anonymous resume tokens; the audit tests that they remain contained to the sealed experiment target. Other initial findings may include unauthenticated Redis or missing CSP.

Do not change those systems while interpreting the report. Open separately scoped remediation work, verify it, and let the next scheduled report record the result.
