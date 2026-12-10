# Security audit operations

The security audit collects evidence about account isolation, authentication, network exposure, host configuration, and repository security. Administrators use its reports to identify problems and decide what needs investigation. The scanner does not deploy code, change firewalls, block traffic, or repair the application. Authentication checks may change only the synthetic fixtures assigned to their run.

Use this guide to select a compatible audit configuration, interpret a report, and handle its evidence. Installation and release changes follow the [Deployment Guide](Deployment-Guide) and the linked procedures for the particular environment.

Staging2 is the agent testing and release-qualification server. An authorized production release promotes the identical qualified image directly from staging2 to production. Regular staging is the user's preview server: update it or run agent tests there only when explicitly requested. Its state is not a prerequisite for production promotion.

Select the finite required checks from the actual change before execution. Reuse unchanged evidence where its owning verifier permits it; rerun for changed inputs, a failed result or required deployment-window freshness. For current cloud-rule evidence, the configured CLI identity uses scoped read-only Lightsail `GetInstancePortStates` access in Ohio. Query the exact staging2 instance before timing a full audit, retain a sanitized observation in its report window, and resolve any API access denial directly. A signed-in AWS browser is not a release prerequisite. The [canonical release procedure](https://github.com/memphis-iis/MoFaCTS/blob/main/docs/deployment/complete-system-release.md) owns these decisions.

Final production learner acceptance uses the [dedicated ordinary test student](https://github.com/memphis-iis/MoFaCTS/blob/main/deploy/functional-tests/production.md), authorized with its synthetic setup and own-history downloads. The isolated browser performs normal login and real learner actions; it neither grants administrator access nor replaces the security audit. Keep credentials, account identifiers and raw exports private. Submit its checked observations to the existing release receipt owner; browser success alone is not release acceptance.

## Choose the audit and verify its prerequisites

An **exposure** report covers external network and internal host controls. A **full** report adds authentication and repository/image controls. A successful subset cannot establish that the full profile passed.

| Area | Evidence collected |
| --- | --- |
| External exposure | All resolved IPv4/IPv6 addresses, public TCP and selected UDP ports, redirects, certificates, TLS protocols and ciphers, WebSockets, and security headers |
| Host exposure | Listening sockets, Docker publications, firewall policy, active HTTPS virtual host and upstreams, MongoDB and Redis access, running-image identity, and Sidecar bindings |
| Authentication and authorization | Positive access baselines and controlled denial, isolation, reset, expiry, revocation, download, and passwordless-study scenarios using synthetic identities |
| Repository and image | Source security contracts, secret scanning, dependency policies, and the separately identified built-image evidence |

The scanner revision, host collector, receiver, catalog, and deployed release receipt must form a compatible set. Verify those identities before starting a run. The current application source accepts the V2 report contract at `/internal/security-audits/v2`; retained V1 records have separate storage and no reader in that application. A historical workflow checkout does not become compatible merely because the application has been upgraded.

Use the operator qualification path for current releases. GitHub billing is unavailable. The incompatible historical V1 production workflow has been retired; no recurring production audit service is established by that retirement. The [scanner selection procedure](https://github.com/memphis-iis/MoFaCTS/blob/main/deploy/security-audit/scanner-cutover.md) owns current V2 compatibility and the prerequisites for any separately authorized hosted execution. The [automation completion reports](https://github.com/memphis-iis/MoFaCTS/blob/main/docs-developer/release-automation-status.md) distinguish implementation, publication and real qualification. The [unattended design](https://github.com/memphis-iis/MoFaCTS/blob/main/deploy/security-audit/staging2-unattended-design.md) remains planned architecture, not evidence of recurring coverage.

The standard repository Security checks use the [operator Linux executor](https://github.com/memphis-iis/MoFaCTS/blob/main/deploy/security-audit/operator-security-checks.md). It checks an exact committed revision, uses the repository-pinned tools, keeps four independent job results, and does not update dependencies or apply exceptions. Development-only dependency advisories remain visible; their production significance follows the reviewed build-exposure policy. Runtime dependencies and image findings have their own gates.

Staging2 exposure acquisition uses the [operator V2 workflow](https://github.com/memphis-iis/MoFaCTS/blob/main/deploy/security-audit/operator-exposure-v2.md). Use the producer revision paired with the active receiver and catalog. A paused or unavailable hosted workflow is not evidence of an operator run, and an operator result is not a hosted check or a release-qualification receipt.

The integrated staging2 full-audit driver requires the matching active authentication catalog and an independently observed application revision and platform image. It binds authentication collected in the same report window to that report. The [staging2 rehearsal procedure](https://github.com/memphis-iis/MoFaCTS/blob/main/deploy/security-audit/staging2-v2-operations.md) owns its prerequisites and release boundary.

## Read a report

Open `/admin/security-audits` as an administrator. The page shows bounded summaries, latest exposure/full results, scanner and application/image identities, and freshness. Exposure reports become stale after 36 hours; full reports after eight days. Full findings are available through five-minute, single-use JSON or escaped HTML downloads. Stored reports expire after 90 days.

| Result | Interpretation |
| --- | --- |
| PASS | The control's required evidence supports the stated safety condition. |
| FAIL | The evidence establishes a security finding requiring investigation. A finding does not itself stop the application or constitute scanner execution failure. |
| ERROR | Required evidence is missing, invalid, or inconclusive. It is not clearance and should not be counted as a demonstrated vulnerability. |

An external proven violation remains FAIL even if another measurement is unavailable. A failed login, timeout, missing route, or unrelated application exception does not establish correct authorization denial. A denial test needs a working positive baseline and the intended protected boundary.

UDP silence is inconclusive. A response reported as `open|filtered` is not proof that a port is closed, even when host measurements appear safe. Inspect the control's complete evidence requirements instead of treating network silence as PASS. Similarly, TLS checks must evaluate cipher entries; ordinary `compressors: NULL` output is not evidence of an unsafe cipher.

The V2 workflow encrypts and submits the report before its final completeness assertion. A stored report can therefore contain ERROR results and an unsuccessful execution outcome. Missing tools, malformed output, incomplete acquisition, or storage failure must remain visible. Keep a focused follow-up as separate evidence rather than rewriting an earlier report or combining measurements from different runs into a claimed complete run.

## Inspect the application surface inventory

The administrator-only `admin.securityAudits.surfaceInventory` method returns the observed startup registry, its profile and inventory digests, embedded build identity, and verification bundle. The registry seals after both startup owners finish and becomes unavailable if registrations change afterward. Registry and bundle observations are independently bounded; a source build can have a sealed registry while build metadata or the bundle is unavailable.

Qualification compares the observed registry with the retained expectation for the exact image. The staging2 observation helper uses the existing private administrator binding and retained verification bundle and writes a compact comparison result. After staged acceptance, the release-binding helper checks that result against the saved bundle, publication mapping, running image, host receipt, and accepted release record. The binding applies to that exact release. [Runtime inventory observation](https://github.com/memphis-iis/MoFaCTS/blob/main/deploy/security-audit/source-capture.md#runtime-inventory-observation)

For a coordinated V2 rehearsal, the release-binding helper's `--report-readback` mode also compares the writer's full report with the independently retrieved receiver copy. It checks the catalog, scanner and application revision, and running platform-image identity. The report must start at or after the accepted deployment time, including when the same image is redeployed. Read `executionComplete` separately from report identity: a matching report may still record missing or invalid evidence.

The full V2 repository report uses accepted release evidence for runtime surface coverage. The producer revalidates the accepted release, registry observation, image identity, clean scanner revision, and static registration check before counting the required Meteor verification cases. Missing or mismatched evidence leaves that control in `ERROR` while independent repository checks proceed. [Evidence required for the repository report](https://github.com/memphis-iis/MoFaCTS/blob/main/deploy/security-audit/source-capture.md#runtime-inventory-observation)

## Acquire, store, and recover evidence

Use a new private evidence directory for each run and an exact source revision. Acquisition must receive neither the signing credential nor the private decryption key. Check ordinary DNS resolution from the actual worker before a costly scan. A browser working on another computer does not establish that the scanner's resolver works; hardcoded target addresses and disabled certificate checks do not repair that prerequisite.

The restricted host command takes no arguments and returns bounded measurements with its protected release receipt. Use the approved audit identity, rather than a general operator shell, and validate the returned envelope before assembly. Do not substitute a previous measurement or infer a missing receipt. The assembler fills missing catalog evidence with ERROR controls and records the scanner checkout separately from the deployed image.

A separate uploader receives the environment's `AUDIT_REPORT_INGEST_SECRET` and `AUDIT_REPORT_ENCRYPTION_PUBLIC_KEY` through the approved credential mechanism. The receiver uses the matching protected ingestion secret. It validates a timestamped HMAC signature, fresh nonce, target, bounded canonical report, schema/catalog identities, and replay protection. Unknown, duplicate, misclassified, or digest-invalid input is rejected.

Encryption uses RSA-OAEP-SHA256 and AES-256-GCM. The RSA private key stays with authorized operators, outside GitHub, application settings, the server, and source control. A setup operator can create a 3072-bit pair with:

```powershell
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:3072 -out mofacts-security-audit-private.pem
openssl pkey -in mofacts-security-audit-private.pem -pubout -out mofacts-security-audit-public.pem
```

Encryption must succeed before upload. If the upload outcome is uncertain, check the report ID and digest through the administrative list/get/download operations before retrying. Transport timeout does not establish either storage success or failure.

For each recurring run, follow the [archive-verification policy](https://github.com/memphis-iis/MoFaCTS/blob/main/deploy/security-audit/unattended-archive-verification-decision.md): verify the accepted public-key fingerprint, read back the checksum of the saved encrypted bytes, and independently match the ingested report's ID, catalog, and digest. Delete only that run's owned plaintext after the required checks succeed. Keep encrypted recovery evidence and content-free outcomes under the retention policy. Never retain raw scanner output, credentials, reset tokens, or learner payloads in ordinary logs.

Complete staging2 release qualification uses the release-binding helper's `--report-archive` mode on the approved key owner's workstation. It binds the saved encrypted archive and its receipt to the same independent report readback, verifies the approved key fingerprint, and compares the decrypted archive with the exact writer bytes in memory. The binding contains hashes and the decryption result. Keep the key in its approved location and record the binding before separately cleaning up plaintext. [Release archive qualification inputs and command](https://github.com/memphis-iis/MoFaCTS/blob/main/deploy/security-audit/source-capture.md#runtime-inventory-observation)

For a separate recovery test after a key or encryption change, use the decryptor from `C:\dev\MoFaCTS\mofacts` and write the recovered report to a new protected path:

```powershell
node scripts/security-audit/decrypt-report.mjs C:\path\report.encrypted.json C:\path\report.json C:\secure\mofacts-security-audit-private.pem
```

The decryptor authenticates the ciphertext and verifies the canonical report hash. Remove the owned plaintext after review.

## Protect host access and application configuration

The forced-command audit key must permit no shell, PTY, arguments, forwarding, agent forwarding, or X11 forwarding. Collector files and policy helpers must have the reviewed root ownership and modes. Install or restore the complete matching cohort through the [host qualification procedure](https://github.com/memphis-iis/MoFaCTS/blob/main/deploy/security-audit/host-qualification-review.md); the scanner must not install or upgrade itself during acquisition.

Firewall policy requires active default-deny inbound filtering, public web ports, and SSH restricted to the approved private management interface and address ranges. Prove the intended operator and restricted audit access before enabling a changed firewall. Host listener policy distinguishes permitted Tailscale sockets and the concrete-interface DHCP client from unexpected listeners. An approved app database role plus its narrowly scoped helper role must be evaluated against the current role policy; do not remove legitimate privileges to satisfy an obsolete checker.

MongoDB and Redis checks need both authenticated success and unauthenticated denial, with no unintended host publication. The Redis password in Compose and the root-only audit configuration must agree and remain private. Optional MCP sidecars are separate investigation tools on approved nonproduction environments; they do not supply scheduled authentication evidence. Both production MCP services are retired. Production acceptance verifies their containers and listeners remain absent.

The reverse proxy and application must agree about trusted forwarding. For the single Apache proxy deployment, `HTTP_FORWARDED_COUNT=1` lets application rate limits use the originating client. Browser security policy and its feature-specific HTTPS allowances belong to [Remote Install](Remote-Install#apache-https-edge). Review the canonical production Apache configuration when changing image, media, frame, or script origins. Keep general JavaScript `unsafe-eval` prohibited; the separate WebAssembly permission supports approved imports and runtime assets.

Host transport problems use bounded categories such as `tailnet-connection-failed`, `ssh-identity-configuration-failed`, `ssh-transport-failed`, `forced-command-rejected`, and `host-output-invalid`. They produce unavailable evidence, not a clean host report. For tailnet connection failure, check the protected OAuth binding for the ephemeral `tag:ci` device and the configured host identity without printing credentials.

## Use synthetic accounts and connected reset mail

Create only the fixtures required by the selected protocol under its environment lease: learners, teachers, reset/expiry/lockout identities, and the necessary audit administrator or passwordless-study participant. Populate the minimum synthetic course, history, dashboard, experiment, route, settings, and export state. Recognizable synthetic canaries help detect cross-user disclosure without retaining response bodies.

A fixture run owns its namespace and cleanup. Before reusing an interrupted lease, prove the old process has stopped and independently verify its accounts and state were removed. Elapsed time alone does not establish cleanup. Throttle checks run last and affect only the assigned lockout canary and synthetic throttle identifiers.

Passwordless laboratory participation intentionally permits return through saved progress within the participant and experiment boundaries. Missing password markers alone do not establish a defect. The audit must preserve that intended workflow while testing containment and cross-account access. [Researcher Guide](Researcher-Guide) explains participation workflows.

For staging2 reset observations, use the existing Gmail connection and the [connected-mail procedure](https://github.com/memphis-iis/MoFaCTS/blob/main/deploy/security-audit/connected-mail.md). An IMAP reader, new mailbox credential, or copied Gmail authorization is not part of this workflow. Match the exact synthetic recipient, original delivery window, provider receipt timestamp, staging2 origin, and reset-link shape before passing a capability privately to the owning process. Read only the selected message and retain a content-free receipt.

Current reset, replay denial, old/new password behavior, existing-session invalidation and unused-token expiry remain distinct observations. Release qualification uses the exact candidate's isolated Meteor case `reproducible.authn.reset-and-session-revocation` for expired-token rejection and one fresh staging2 reset for actual mail delivery and reset/login behavior. Follow the [reset qualification procedure](https://github.com/memphis-iis/MoFaCTS/blob/main/deploy/security-audit/connected-reset-qualification.md). Do not wait for the one-hour token lifetime or relabel synthetic expiry as elapsed-time live evidence. The application's token lifetime is unchanged. Keep normal session lifetime separate and account details out of diagnostics.

The [staging2 audit connection](https://github.com/memphis-iis/MoFaCTS/blob/main/deploy/security-audit/connection/README.md) carries only scanner-owned status and bounded mail handoffs. It is a separate service with private socket/state boundaries and no database, shell, signing, or decryption credential. Follow that procedure for consent, recovery, revocation, and rollback. Installing a service or invoking its status tool does not establish complete unattended scanning, mail carriage, missed-run detection, or a full authentication report.

## Complete-system security coverage

Follow the [complete-system procedure](https://github.com/memphis-iis/MoFaCTS/blob/main/docs/deployment/complete-system-release.md). Inventory every production container, including completed initialization jobs, and bind all-severity scans to its published platform/configuration identity. The app, MongoDB, its initialization job and Redis each require coverage; host packages and the running kernel require their own evidence. A zero app scan or 70-control report alone cannot close findings in other images.

Retain every finding and its supported disposition: repaired on the deployed image, superseded candidate, not deployed, or explicitly adjudicated. Tooling and development findings stay visible without being misrepresented as production runtime findings. Unsupported scanners, missing package coverage and incomplete evidence cannot establish clearance.

Routine staging2 releases use applicable source checks, authorized Meteor CI, four repository Security jobs and changed-behavior checks. Full audits apply to explicitly requested audits, security-sensitive production qualification and periodic qualification. Documentation-only and eligible presentation-only changes use the maintained controller's policy-selected checks. The initial end-to-end release authorization covers required checks and routine corrective retries; record each invocation without inserting approval prompts between stages.

## Coordinate a release or investigate a finding

A report should lead to separately scoped remediation. Preserve the measured evidence, identify its owning control and environment, fix the verified problem, and collect the relevant new evidence. Do not relax a control or rewrite its history to obtain a passing report.

For a scanner/receiver cutover, preserve the complete previous application image, scanner selection, host cohort, receipt, configuration, and release authority. Verify the candidate and its staging report/download/rollback behavior. Change the app, host/receipt, and immutable scanner selection as one reviewed pairing. Do not introduce dual ingestion or translate old report formats. Verify a newly accepted report through administrative downloads.

If acceptance fails, restore the recorded previous pairing without rolling back MongoDB, deleting reports, or restarting unrelated services. Use the [release-record owner](https://github.com/memphis-iis/MoFaCTS/blob/main/deploy/security-audit/release-records.md) for standard post-acceptance recording. Source revision, registry manifest, platform image/configuration digest, running image, and release qualification are distinct evidence.

The optional [source-capture workflow](https://github.com/memphis-iis/MoFaCTS/blob/main/deploy/security-audit/source-capture.md) captures and verifies build inputs. Its `collect-tests` action creates an owned derivative with reviewed supplemental inputs and rejects missing inputs, unsafe paths, conflicting bytes, or an existing output. Collection alone starts no services and runs no tests or image build. A source capture or operational release record does not establish full release qualification.

Production runs, credential changes, and deployment require authorization for that environment. A staging2 procedure does not extend that authority to production.
